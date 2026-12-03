# IBGE-JAVA-SDK

SDK Java para as APIs de dados públicos do **IBGE**: divisão territorial (**Localidades**), agregados estatísticos do **SIDRA** (**Agregados**) e frequência de prenomes do Censo (**Nomes**). Imutável, resiliente e com **dependência de runtime única** (Jackson) — o HTTP é feito pelo `HttpClient` do próprio JDK.

- **Coordenadas:** `solutions.held:ibge-java-sdk:0.1.0`
- **Requisito:** Java 17+
- **Licença:** Apache-2.0
- **API oficial do IBGE:** https://servicodados.ibge.gov.br/api/docs

### Comece por aqui
- [[Instalação e começo rápido|Instalação-e-Começo-Rápido]]
- Sub-APIs: [[Localidades]] · [[Agregados / SIDRA|Agregados-SIDRA]] · [[Nomes]]
- [[Tratamento de erros|Tratamento-de-erros]] · [[Configuração|Configuracao]] · [[Comportamentos conhecidos da API|Comportamentos-conhecidos-da-API]]

### Em três linhas
```java
IbgeClient ibge = IbgeClient.criar();
ibge.localidades().buscarMunicipio(3550308L).ifPresent(System.out::println);  // São Paulo
ibge.nomes().listarRanking().forEach(System.out::println);                    // os 20 nomes mais frequentes
```

> Projeto independente, **sem afiliação** com o IBGE. "IBGE", "SIDRA" e "Censo" pertencem aos seus respectivos detentores.