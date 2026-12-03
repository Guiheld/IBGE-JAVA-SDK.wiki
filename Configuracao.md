# Configuração

O IBGE é um único host, então há **um** `urlBase` e **um** limitador de vazão para toda a SDK.

```java
IbgeClientConfig config = IbgeClientConfig.builder()
        .maxTentativas(5)
        .timeoutResposta(Duration.ofSeconds(45))
        .vazaoPorSegundo(2.0)
        .build();

IbgeClient ibge = IbgeClient.comConfig(config);
```

## Parâmetros
| Parâmetro | Padrão | Papel |
|---|---|---|
| `urlBase` | `https://servicodados.ibge.gov.br` | Base de todas as chamadas (cada sub-API compõe seu prefixo). |
| `timeoutConexao` | 10 s | Timeout de conexão. |
| `timeoutResposta` | 30 s | Timeout de resposta. |
| `maxTentativas` | 3 | Tentativas totais (a 1ª conta). |
| `backoffInicial` | 500 ms | Base do backoff exponencial. |
| `backoffMaximo` | 10 s | Teto do backoff. |
| `multiplicadorBackoff` | 2.0 | Fator do backoff. |
| `vazaoPorSegundo` | 3.0 | Limite client-side de requisições/s (0 ou negativo desliga). |
| `userAgent` | `IBGE-JAVA-SDK/<versão>` | User-Agent enviado. |
| `objectMapper` | Jackson pré-configurado | Permite injetar um `ObjectMapper` próprio. |
| `httpClient` | cliente do JDK | Permite injetar um `HttpClient` próprio (proxy, executor). |

## Com Spring Boot
O starter configura tudo isso por propriedades `ibge.*` (`application.yml`):

```yaml
ibge:
  timeout-resposta: 45s
  max-tentativas: 5
  vazao-por-segundo: 2.0
```

Injete o `IbgeClient` direto. O que não cabe em propriedade (`HttpClient`/`ObjectMapper`) vai por um `IbgeClientConfigCustomizer`. Detalhes no [README do starter](https://github.com/Guiheld/IBGE-JAVA-SDK/tree/master/ibge-java-sdk-spring-boot-starter).