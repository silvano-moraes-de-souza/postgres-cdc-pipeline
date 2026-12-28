<p align="center">
  <img src="docs/assets/banner.svg" alt="Postgres CDC Pipeline" width="100%">
</p>

<p align="center">
  <a href="https://github.com/silvano-moraes-de-souza/postgres-cdc-pipeline/actions/workflows/ci.yml"><img src="https://github.com/silvano-moraes-de-souza/postgres-cdc-pipeline/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-2a78d6" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white" alt="PostgreSQL 16">
  <img src="https://img.shields.io/badge/CDC-pgoutput-38bdf8" alt="pgoutput">
  <img src="https://img.shields.io/badge/license-MIT-52514e" alt="MIT">
  <a href="https://github.com/silvano-moraes-de-souza/30-days-data-eng"><img src="https://img.shields.io/badge/30%20dias-dia%2003-0b0b0b" alt="30 Dias de Dados e Engenharia de Software"></a>
</p>

> Quatro formas de copiar só o que mudou num banco PostgreSQL: um watermark por timestamp, duas leituras de um log de trigger e decodificação lógica do write-ahead log. As quatro rodam contra o mesmo stream de inserts, updates, deletes e commits lentos, e cada uma é avaliada linha a linha contra a origem.

<table>
<tr>
<td align="center"><b>0 linhas erradas</b><br/>WAL e fila de trigger depois de 24 ciclos<br/>de deletes e commits lentos</td>
<td align="center"><b>11.684 fantasmas</b><br/>linhas apagadas que o watermark<br/>manteve na cópia</td>
<td align="center"><b>5x mais rápido</b><br/>sincronização WAL de 2,4 s contra recarga<br/>completa de 11,8 s em 2M linhas</td>
<td align="center"><b>2,2x</b><br/>leituras de WAL mais rápidas depois de deixar<br/>o slot liberar WAL antigo</td>
</tr>
</table>

<sub>Todos os números vêm de <a href="bench/run.py">bench/run.py</a> e de <a href="results/">results/</a>.</sub>

**Conteúdo:** [Problema](#problema) · [Arquitetura](#arquitetura) · [Quickstart](#quickstart) · [Resultados](#resultados) · [Como funciona](#como-funciona) · [Decisões de engenharia](#decisoes-de-engenharia) · [Testes](#testes) · [Limitações](#limitacoes)

## Problema

Copiar uma tabela inteira toda noite deixa de funcionar quando a tabela cresce ou o negócio quer dados mais frescos. O próximo passo usual é uma carga incremental: `WHERE updated_at > last_run`. É simples e roda, mas erra de três formas que nenhuma mensagem de erro reporta:

1. Uma linha apagada não é retornada por nenhuma consulta, então fica na cópia para sempre.
2. Se um pedido passa de pending para shipped para delivered entre duas execuções, a cópia só vê delivered. Qualquer métrica de "tempo em cada status" sai errada.
3. `updated_at DEFAULT now()` grava quando a transação *começou*. Uma transação que faz commit depois de o leitor mover seu watermark fica para trás dele e nunca é lida.

Change data capture (CDC) existe para corrigir isso. Este projeto mede quanto cada abordagem perde.

## Arquitetura

```mermaid
flowchart LR
    SIM[Simulator<br/>seeded, counts the truth] -->|inserts, updates,<br/>deletes, late commits| SRC[(cdc_source<br/>shop.orders<br/>shop.payments)]
    SRC -->|updated_at &gt; mark| WM[watermark]
    SRC -->|triggers| LOG[(cdc.change_log)]
    LOG -->|seq &gt; position| TS[trigger_seq]
    LOG -->|DELETE ... RETURNING| TQ[trigger_queue]
    SRC -->|logical slot, pgoutput| WAL[wal]
    WM & TS & TQ & WAL --> AP[apply<br/>versioned upsert,<br/>SCD2 history,<br/>position in same tx]
    AP --> TGT[(cdc_target<br/>rep.orders<br/>rep.payments<br/>rep.order_status_history)]
    TGT --> V{verify<br/>vs source<br/>and truth}
```

Origem e destino são bancos separados, então cada método só recebe o que consegue ler por uma conexão, como seria contra um sistema em produção.

## Quickstart

```bash
git clone https://github.com/silvano-moraes-de-souza/postgres-cdc-pipeline
cd postgres-cdc-pipeline
docker compose up --build    # Postgres com wal_level=logical, depois os quatro métodos
```

Sem Docker (Python 3.11 ou 3.12, um PostgreSQL 16 embutido é iniciado para os testes):

```bash
uv sync
uv run pytest                                        # 27 testes contra um Postgres real
uv run cdc-pipeline generate --scale 0.1 --out data/sf0.1
export SOURCE_URL=postgresql://user:pass@localhost:5432/cdc_source
export TARGET_URL=postgresql://user:pass@localhost:5432/cdc_target
uv run cdc-pipeline compare --data data/sf0.1 --cycles 24
uv run python -m bench.run                           # reconstrói results/ e os gráficos
```

## Resultados

Medido em um laptop (Intel Tiger Lake de 11ª geração, 6 núcleos, 24 GB de RAM, Windows 11) contra um PostgreSQL 16 embutido com `wal_level=logical`. Origem e destino são dois bancos nesse servidor. Cada JSON em [`results/`](results/) registra a máquina e o commit em que rodou.

### Acurácia: quem mantém uma cópia exata

Origem na escala 1 (100.000 pedidos e 100.000 pagamentos), 24 ciclos, seed 42, 2% dos pedidos de cada ciclo numa transação atrasada. Ao longo da execução o simulador inseriu 4.709 pedidos, fez 12.682 mudanças de status, apagou fisicamente 5.842 pedidos cancelados e escreveu 266 pedidos em transações lentas.

| Método | Linhas erradas | Desatualizadas | Fantasmas | Períodos de status registrados | Períodos perdidos |
|---|---:|---:|---:|---:|---:|
| `watermark` | 11.893 | 209 | 11.684 | 112.554 de 117.391 | 4.837 |
| `trigger_seq` | 417 | 209 | 208 | 117.217 de 117.391 | 174 |
| `trigger_queue` | **0** | 0 | 0 | 117.391 de 117.391 | 0 |
| `wal` | **0** | 0 | 0 | 117.391 de 117.391 | 0 |

![Linhas que diferem da origem](docs/assets/accuracy_rows_wrong.png)

Os 11.684 fantasmas do watermark são exatamente dois por pedido apagado (o pedido e seu pagamento): ele nunca fica sabendo de um delete. Seus 4.837 períodos perdidos são as mudanças que aconteceram duas vezes entre duas leituras. As 209 linhas desatualizadas são os commits lentos.

O `trigger_seq` é o caso interessante. Ele tem um log de cada mudança e ainda termina com 417 linhas erradas, todas de commits lentos: essas linhas foram escritas com um `seq` menor do que linhas que o leitor já tinha ultrapassado. Ler o mesmo log como fila corrige isso sem mais nenhuma mudança.

### Custo: um ciclo de sincronização contra uma recarga completa

Tempo mediano de um ciclo sobre 12 ciclos (bigodes: mínimo e máximo). Cada ciclo muda cerca de 1% das linhas, o que é uma origem movimentada.

| Escala (pedidos + pagamentos) | `watermark` | `trigger_queue` | `wal` | `wal`, sem registro de snapshot | Recarga completa |
|---|---:|---:|---:|---:|---:|
| 0.1 (20 mil linhas) | 9 ms | 14 ms | 50 ms | 52 ms | 107 ms |
| 1 (200 mil linhas) | 63 ms | 109 ms | 131 ms | 291 ms | 863 ms |
| 10 (2M linhas) | 989 ms | 1.995 ms | 2.381 ms | 3.093 ms | 11.803 ms |

![Incremental vs recarga completa](docs/assets/incremental_vs_full_median_s.png)

O watermark é o mais rápido porque aplica cerca de metade das mudanças: ele só vê o último estado de cada linha. Com 2M linhas o leitor de WAL mantém uma cópia exata em um quinto do tempo de uma recarga.

A coluna "sem registro de snapshot" é o mesmo leitor de WAL sem `pg_log_standby_snapshot()`. Na escala 1 o slot reteve 50 a 64 MB de WAL (medido com `pg_wal_lsn_diff(confirmed_flush_lsn, restart_lsn)`), tudo decodificado a cada leitura. Com o registro o acúmulo ficou em torno de 2 MB e o ciclo caiu de 291 para 131 ms. Na escala 10 o ganho é menor em termos relativos porque aplicar 18.770 mudanças por ciclo domina.

### Custo na origem

Tempo de 24 ciclos das escritas simuladas na origem na escala 1, sem mais nada rodando, 5 execuções cada.

| Captura instalada | Execuções (s) | Mediana |
|---|---|---:|
| nenhuma | 1,41 a 1,66 | 1,56 s |
| log de trigger | 2,10 a 2,33 | 2,24 s (+44%) |
| slot WAL e publicação | 1,07 a 1,58 | 1,13 s |

![Sobrecarga de escrita na origem](docs/assets/source_write_overhead_median_s.png)

O log de trigger custa 44% mais tempo de escrita: cada mudança grava uma segunda linha. O caso WAL não saiu mais lento do que sem captura nenhuma; suas execuções estão mais espalhadas, então este benchmark não mostra custo mensurável. O próprio `wal_level=logical` fica ligado nos três casos, já que é uma configuração do servidor.

## Como funciona

### A origem continua mudando

[`simulate.py`](src/postgres_cdc_pipeline/simulate.py) carrega um dataset [ShopFlow](https://github.com/silvano-moraes-de-souza/shopflow-datagen) (pedidos e pagamentos) e depois roda ciclos. Cada ciclo adiciona novos pedidos, move pedidos por pending, shipped, delivered, canceled e returned (um pedido pode dar dois passos num ciclo), e apaga fisicamente pedidos cancelados antigos com seus pagamentos. Tudo tem seed, então uma execução é repetível.

### Commits lentos são reais

Uma parte dos pedidos de cada ciclo é escrita por uma segunda conexão que abre sua transação primeiro e faz commit só depois de a etapa de captura ter rodado. `now()` dá a essas linhas um `updated_at` mais antigo e o log de trigger dá a elas números de sequência menores, igual a uma requisição lenta em produção.

### A verdade é contada enquanto é criada

O simulador registra cada período de status que realmente existiu e cada linha que apagou. Depois do último ciclo, [`verify.py`](src/postgres_cdc_pipeline/verify.py) compara um md5 de cada linha em origem e destino, e a contagem de linhas do histórico SCD2 com o número verdadeiro de períodos.

### Quatro métodos de captura, um apply

Cada método em [`capture.py`](src/postgres_cdc_pipeline/capture.py) devolve os mesmos registros `Change`, então o código do destino é compartilhado e a comparação é só sobre captura:

| Método | Lê | Posição mantida | O que não consegue ver |
|---|---|---|---|
| `watermark` | `WHERE updated_at > mark` | último `updated_at` | deletes, estados intermediários, commits lentos |
| `trigger_seq` | log de trigger `WHERE seq > position` | maior `seq` lido | commits lentos: seu `seq` foi tomado antes de a posição do leitor avançar |
| `trigger_queue` | `DELETE FROM cdc.change_log RETURNING *` | nenhuma necessária | nada medido; entradas de uma transação aberta ficam invisíveis e são tomadas na próxima |
| `wal` | `pg_logical_slot_peek_binary_changes` com `pgoutput` | LSN de commit | nada medido; transações chegam em ordem de commit |

### Decodificando o WAL

[`pgoutput.py`](src/postgres_cdc_pipeline/pgoutput.py) é um decodificador do protocolo de replicação lógica do próprio PostgreSQL (Begin, Relation, Insert, Update, Delete, Commit), escrito contra a [documentação do protocolo](https://www.postgresql.org/docs/16/protocol-logicalrep-message-formats.html) e testado com mensagens montadas à mão. Nada precisa ser instalado no servidor: `pgoutput` vem com o PostgreSQL, o mesmo que Debezium e a replicação nativa usam.

### Aplicando com segurança

[`apply.py`](src/postgres_cdc_pipeline/apply.py) faz upsert com verificação de versão (`WHERE target.updated_at <= incoming.updated_at`), então reexecutar um lote ou receber uma versão antiga é inofensivo. A posição do consumidor é escrita na mesma transação dos dados. Para `wal`, o slot só avança depois de o destino fazer commit; para `trigger_queue`, o `DELETE` no log só faz commit depois de o destino fazer. Uma queda no meio significa que o lote é lido de novo, nunca perdido.

### Deixando o slot liberar WAL

Um replication slot lembra `restart_lsn`, o ponto a partir do qual a decodificação precisa começar. Ele só avança quando o decodificador passa por um registro de transações em andamento, que o PostgreSQL escreve a cada 15 segundos ou num checkpoint. Uma sincronização que roda com mais frequência do que isso nunca passa por um, então cada leitura decodificava todo o WAL escrito desde a criação do slot, incluindo a carga inicial, e jogava quase tudo fora. Chamar `pg_log_standby_snapshot()` depois de cada avanço escreve esse registro sob demanda. O efeito está medido nos resultados.

### Histórico

Eventos de pedido de um lote viram períodos SCD2 (`valid_from`, `valid_to`) em ordem de evento, computados em Python e escritos com duas chamadas `executemany`, então uma mudança de pending para shipped para delivered num mesmo lote ainda produz três períodos.

## Decisões de engenharia

| Decisão | Alternativa | Motivo |
|---|---|---|
| Ler o WAL pelas funções SQL (`pg_logical_slot_peek_binary_changes` + `pg_replication_slot_advance`) | Protocolo de streaming de replicação | psycopg 3 não fala o protocolo de replicação. Peek + advance dá entrega at-least-once com SQL puro: o slot só avança depois de o destino fazer commit. |
| `pgoutput` e um decodificador escrito aqui | `wal2json` ou `test_decoding` | `pgoutput` vem com todo servidor PostgreSQL 10+, então nada precisa ser instalado. `wal2json` precisa de uma extensão instalada; `test_decoding` é um plugin de depuração com formato de texto feito para humanos. |
| `pg_log_standby_snapshot()` depois de cada avanço | Esperar o registro do próprio servidor a cada 15 s | Sem isso, `restart_lsn` nunca se movia durante uma execução e cada leitura decodificava todo o WAL desde a criação do slot (cerca de 50 MB na escala 1, crescendo). Veja os resultados. |
| Log de trigger lido como fila (`DELETE ... RETURNING`) | Manter o log, lembrar o maior `seq` | Um valor de sequência é tomado quando uma linha é escrita, não quando ela faz commit. A leitura como fila mediu 0 linhas erradas; a posição por `seq` mediu as perdas. |
| Verificação de versão no upsert (`updated_at <=`) | `ON CONFLICT DO UPDATE` cego | Torna reentregas e replays inofensivos, o que a entrega at-least-once exige. |
| Origem e destino como bancos separados | Dois esquemas num mesmo banco | Cada método só recebe o que consegue ler por uma conexão. Também significa que o WAL do destino compartilha o servidor; o benchmark diz isso em suas notas. |
| md5 de cada linha para comparar | Contagens de linhas | Contagens escondem linhas desatualizadas e fantasmas que se cancelam. |

## Testes

27 testes, rodados no CI em Python 3.11, 3.12 e 3.13 contra PostgreSQL 16 iniciado com `wal_level=logical`. Localmente um PostgreSQL embutido (pgserver) é mudado para WAL lógico, então Docker não é necessário.

| Arquivo | O que prova |
|---|---|
| `test_methods.py` | `trigger_queue` e `wal` terminam com 0 linhas erradas e um histórico exato sob commits lentos; `watermark` mantém exatamente um fantasma por linha apagada; `trigger_seq` é exato sem commits lentos e errado com eles; replays e versões antigas não mudam nada; duas mudanças num lote dão períodos SCD2 corretos; com o registro de snapshot o slot retém menos WAL, e a correção não depende dele |
| `test_pgoutput.py` | decodificação de cada tipo de mensagem usada, reaproveitamento de relação entre transações, parsing de LSN |
| `test_cli.py` | `compare`, `generate` e erros de argumento |

Um job `compose-e2e` constrói a imagem e roda a comparação completa contra um container `postgres:16-alpine` real.

## Limitações

- Origem e destino rodam no mesmo servidor durante os benchmarks, então o WAL que o destino escreve também é decodificado (e ignorado) pelo slot. Servidores separados deixariam os números de `wal` um pouco menores.
- `pg_log_standby_snapshot()` existe a partir do PostgreSQL 16 e precisa de superusuário ou de um grant. Sem ele o código cai para o intervalo de 15 s do servidor, que serve para sincronizações menos frequentes do que isso.
- Um replication slot retém WAL até ser avançado. Se o consumidor parar, o disco da origem enche. Produção precisa de `max_slot_wal_keep_size` e de um alerta de lag no slot; nenhum dos dois está configurado aqui.
- O log de trigger adiciona uma escrita a cada mudança na origem (medido acima) e cresce se ninguém o ler.
- Mudanças de esquema na origem não são tratadas: uma coluna nova chega ao decodificador mas não à tabela de destino.
- Um delete seguido de um replay de um upsert mais antigo traria a linha de volta. Isso só acontece se um lote for reentregue depois de o destino aplicar um delete posterior; tombstones resolveriam.
- Um consumidor por método. Vários consumidores precisam de um slot (ou um leitor de log) cada.

## Estrutura do projeto

```
src/postgres_cdc_pipeline/
  simulate.py    stream de mudanças com seed e verdade de referência
  capture.py     watermark, trigger_seq, trigger_queue, wal
  pgoutput.py    decodificador do protocolo de replicação lógica
  apply.py       upsert versionado, histórico SCD2, recarga completa
  verify.py      comparação linha a linha com a origem
  runner.py      um método, N ciclos, avaliado
  cli.py         cdc-pipeline generate | run | compare
  sql/           esquema da origem, log de trigger, esquema do destino
bench/           benchmarks, gráficos, helper de Postgres embutido
results/         saída do benchmark (JSON, com máquina e commit)
tests/
```

## Parte da série

Dia 03 de [30 Dias de Dados e Engenharia de Software](https://github.com/silvano-moraes-de-souza/30-days-data-eng). Dados de [shopflow-datagen](https://github.com/silvano-moraes-de-souza/shopflow-datagen) (dia 00); o esquema estrela de [ecommerce-data-pipeline](https://github.com/silvano-moraes-de-souza/ecommerce-data-pipeline) (dia 01) é o tipo de destino que isso alimenta.

## Autor

**Silvano Moraes de Souza** · [LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/)
