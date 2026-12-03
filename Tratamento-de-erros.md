# Tratamento de erros

Todas as exceções derivam de `IbgeException` (não checada).

| Exceção | Quando ocorre |
|---|---|
| `IbgeClientException` | Erro de cliente (HTTP 4xx), como um recorte pai→filho inválido. |
| `IbgeRateLimitException` | Excesso de requisições (HTTP 429); expõe `tempoEsperaSugerido()` (do `Retry-After`). |
| `IbgeServerException` | Erro de servidor (HTTP 5xx) após esgotar as tentativas — inclui o 500 do SIDRA para consulta inválida que a validação local não pega. |
| `IbgeSerializationException` | Falha ao desserializar a resposta (ou resposta não-JSON). |
| `IbgeException` | Falha de comunicação/rede ou erro genérico. |

`IbgeApiException` (base dos erros HTTP) expõe `codigoStatus()`, `corpoResposta()` e `erro()` (`Optional<ErroIbge>`) para inspeção.

```java
try {
    ibge.agregados().listarObservacoes(consulta);
} catch (IbgeRateLimitException e) {
    e.tempoEsperaSugerido().ifPresent(d -> System.out.println("Aguardar " + d));
} catch (IbgeException e) {
    System.err.println("Falha: " + e.getMessage());
}
```

> Erros de **programação** (agregado não positivo, `localidades` ausente, década inválida, nome com caracteres fora de letras) são `IllegalArgumentException`, lançada **antes** da chamada — a validação local evita o 500 opaco do IBGE.