# Localidades

Divisão territorial do Brasil, pelo `ibge.localidades()` (`/api/v1/localidades`). Buscas por identificador devolvem `Optional`; listagens, `List` imutável.

## Recursos
| Método | Descrição |
|---|---|
| `listarRegioes()` / `buscarRegiao(int \| GrandeRegiao)` | As 5 grandes regiões. |
| `listarEstados()` / `buscarEstado(int \| Uf)` / `buscarEstadoPorSigla(String)` | As 27 UFs. |
| `listarMesorregioes()` / `buscarMesorregiao(int)` | Mesorregiões. |
| `listarMicrorregioes()` / `buscarMicrorregiao(int)` | Microrregiões. |
| `listarMunicipios([Escopo])` / `buscarMunicipio(long)` | Municípios (lista toda ou por recorte). |
| `listarDistritos([Escopo])` / `buscarDistrito(long)` | Distritos. |
| `listarSubdistritos([Escopo])` / `buscarSubdistrito(long)` | Subdistritos. |
| `listarRegioesIntermediarias([Escopo])` / `buscarRegiaoIntermediaria(int)` | Divisão regional de 2017. |
| `listarRegioesImediatas([Escopo])` / `buscarRegiaoImediata(int)` | Divisão regional de 2017. |
| `listarRegioesMetropolitanas([Escopo])` / `buscarRegiaoMetropolitana(String)` | Unidades regionais metropolitanas (id String). |
| `listarAglomeracoesUrbanas()` / `buscarAglomeracaoUrbana(String)` | Aglomerações urbanas (id String). |
| `listarPaises()` / `buscarPais(int m49)` | Países (código M49). |
| `listarNivelado(RecursoNivelavel[, Escopo][, OrdenacaoLocalidade])` | Projeção `view=nivelado` (mapa plano). |

## Recorte territorial (`Escopo`)
As listagens pai→filho usam o tipo `Escopo`, em vez de um método por combinação:

```java
ibge.localidades().listarMunicipios(Escopo.uf(Uf.SP));          // municípios de SP
ibge.localidades().listarDistritos(Escopo.municipio(3550308L)); // distritos de São Paulo
ibge.localidades().listarRegioesImediatas(Escopo.regiaoIntermediaria(3301));
```

## Projeção nivelada
`view=nivelado` denormaliza a hierarquia em um mapa plano de chaves hifenizadas (`UF-sigla`, `regiao-nome`…), útil para exportação tabular. Volta como `LocalidadeNivelada`, com acessores tipados e seguros:

```java
ibge.localidades().listarNivelado(RecursoNivelavel.MUNICIPIOS, OrdenacaoLocalidade.POR_NOME)
        .forEach(m -> System.out.println(m.texto("UF-sigla").orElse("?") + " " + m.texto("municipio-nome").orElse("")));
```

> Identificadores inexistentes devolvem `Optional` vazio (o IBGE responde `200 []`, não `404`). Veja [[Comportamentos conhecidos da API|Comportamentos-conhecidos-da-API]].