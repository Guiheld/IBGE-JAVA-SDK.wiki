# Agregados / SIDRA

Agregados estatísticos do IBGE, pelo `ibge.agregados()` (`/api/v3/agregados`): a **estrutura** e a **série de dados**.

## Estrutura
| Método | Descrição |
|---|---|
| `listarAgregados()` | Catálogo de agregados, agrupados por pesquisa. |
| `buscarMetadados(int)` | Metadados: periodicidade, níveis territoriais, variáveis, classificações. |
| `listarPeriodos(int)` | Períodos de referência (ex.: `"201201"`). |
| `listarLocalidades(int, String nivel)` | Localidades do agregado por nível (`N1`, `N3`, `N6`…). |

## Dados
| Método | Descrição |
|---|---|
| `listarObservacoes(ConsultaDados)` | Retorno canônico: lista plana de `Observacao`, com `Valor` já interpretado. |
| `obterDadosFlat(ConsultaDados)` | Escape hatch tabular (visão `flat`), como `List<Map<String,Object>>`. |

A consulta é montada pela DSL `ConsultaDados` (imutável):

```java
import solutions.held.ibge.agregados.ConsultaDados;

var consulta = ConsultaDados.doAgregado(1419)       // IPCA
        .variavel(63)                                // vazio = todas
        .intervaloDePeriodos("201201", "201212")     // ou .periodos("201201","201202")
        .nivel("N1")                                 // ou .localidades("N6", 3550308)
        .classificacao(315, 7169);                   // opcional

ibge.agregados().listarObservacoes(consulta)
        .forEach(o -> System.out.println(o.periodo() + " = " + o.valor().comoBigDecimal().orElse(null)));
```

## Valor e sentinelas
Cada célula vem como texto; `Valor` interpreta uma vez e expõe `valor()` (`BigDecimal`/`null`), `estado()` e `bruto()`. **Atenção:** o sentinela `-` é **zero absoluto** (`presente()` verdadeiro, valor zero); só `..`/`...`/`X` são ausências.

```java
Valor v = o.valor();
if (v.presente()) usar(v.valor());          // inclui o zero absoluto do "-"
else tratarAusencia(v.estado());            // NAO_APLICAVEL / INDISPONIVEL / SIGILOSO
```

> `localidades` é obrigatório (o SIDRA responde 500 sem ele) — a SDK recusa antes da chamada. Uma consulta inválida (ex.: nível que o agregado não publica) propaga `IbgeServerException`. Veja [[Comportamentos conhecidos da API|Comportamentos-conhecidos-da-API]].