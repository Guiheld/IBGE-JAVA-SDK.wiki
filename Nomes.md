# Nomes

Frequência e ranking de prenomes do Censo, pelo `ibge.nomes()` (`/api/v2/censos/nomes`).

## Métodos
| Método | Descrição |
|---|---|
| `buscarFrequencia(String [, ConsultaNomes])` | Série histórica de frequência de um nome, por década. |
| `listarFrequencias(List<String> [, ConsultaNomes])` | Vários nomes de uma vez (case o resultado por nome). |
| `listarFrequenciasPorUf(String [, Sexo])` | Frequência agrupada por UF (proporção por 100 mil hab.). |
| `listarRanking([Decada] [, ConsultaNomes])` | Os 20 nomes mais frequentes. |

## Recortes (`ConsultaNomes`, `Decada`, `Sexo`)
```java
import solutions.held.ibge.nomes.ConsultaNomes;
import solutions.held.ibge.model.nomes.Decada;
import solutions.held.ibge.model.nomes.Sexo;

// Frequência de MARIA só no Rio de Janeiro, sexo feminino
ibge.nomes().buscarFrequencia("maria", ConsultaNomes.criar().naUf(Uf.RJ).comSexo(Sexo.FEMININO))
        .ifPresent(f -> f.periodos().forEach(p -> System.out.println(p.periodo() + " = " + p.frequencia())));

// Ranking feminino no RJ, década de 1990
ibge.nomes().listarRanking(Decada.DE_1990, ConsultaNomes.criar().naUf(Uf.RJ).comSexo(Sexo.FEMININO))
        .forEach(r -> System.out.println(r.ranking() + ". " + r.nome()));
```

> O nome é normalizado pela API (maiúsculas, sem acento: `josé` → `JOSE`), e a ordem da resposta de vários nomes **não** segue a da consulta — por isso cada resultado traz o nome. O sexo nunca é deduzido do eco. Veja [[Comportamentos conhecidos da API|Comportamentos-conhecidos-da-API]].