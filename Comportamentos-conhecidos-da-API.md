# Comportamentos conhecidos da API

Particularidades reais das APIs do IBGE que a SDK já trata para você :^)

- **Localidades — "não encontrado" é `200 []`:** identificadores inexistentes devolvem `HTTP 200` com array vazio, não `404`. A SDK traduz para `Optional` vazio.
- **Localidades — país só por M49:** `buscarPais` aceita só o código M49 numérico; um ISO no caminho (`/paises/BR`) faz a API devolver a lista inteira, então não é oferecido.
- **Localidades — id String em RM/aglomeração:** regiões metropolitanas e aglomerações têm id textual com zeros à esquerda (`"00101"`) e `/{id}` devolve um array de 1 elemento; a SDK normaliza.
- **Agregados — 500 para consulta inválida:** um agregado inexistente responde `HTTP 500` (não vazio) em `/metadados` e `/periodos`; o endpoint de dados também responde 500 para combinações inválidas (ex.: um nível que o agregado não publica). A SDK valida localmente o que dá e propaga o resto como `IbgeServerException`.
- **Agregados — código textual vs numérico:** o id do agregado vem como texto no catálogo (`"1419"`) e como número nos metadados; a SDK coage para `int`.
- **Agregados — sentinelas:** na série de dados, `-` é **zero absoluto** (valor zero, não ausência); `..` (não aplicável), `...` (indisponível) e `X` (sigiloso) são ausências. Somar `-` como vazio estaria errado.
- **Nomes — nome normalizado:** a API devolve o nome em maiúsculas e sem acento (`josé` → `JOSE`); é essa forma que volta no resultado.
- **Nomes — ordem de vários nomes:** ao consultar vários nomes de uma vez, a ordem da resposta **não** acompanha a da consulta — case os resultados por nome.
- **Nomes — década restrita e sexo do eco:** décadas fora de 1930–2010 podem dar vazio ou `HTTP 500`, por isso são um enum (`Decada`); um sexo inválido é ignorado em silêncio e o eco de `sexo` às vezes volta nulo mesmo com o filtro ativo — o sexo de uma consulta é o que você pede (`Sexo`), nunca o que a resposta ecoa.
- **Erro em HTML / não-JSON:** se o IBGE devolver uma página de bloqueio ou erro de proxy, o transporte valida o `Content-Type` e levanta `IbgeSerializationException` em vez de quebrar na desserialização.