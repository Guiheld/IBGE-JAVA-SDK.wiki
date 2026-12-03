# Instalação e começo rápido

## Requisitos
- Java **17** ou superior.

## Instalação

**Maven**
```xml
<dependency>
    <groupId>solutions.held</groupId>
    <artifactId>ibge-java-sdk</artifactId>
    <version>0.1.0</version>
</dependency>
```

**Gradle (Kotlin DSL)**
```kotlin
implementation("solutions.held:ibge-java-sdk:0.1.0")
```

Com **Spring Boot**, use o starter (traz o core transitivamente) — ver [[Configuração|Configuracao]]:
```xml
<dependency>
    <groupId>solutions.held</groupId>
    <artifactId>ibge-java-sdk-spring-boot-starter</artifactId>
    <version>0.1.0</version>
</dependency>
```

## Criando o cliente
`IbgeClient` é imutável e seguro para uso concorrente — crie **um** e reutilize.

```java
IbgeClient ibge = IbgeClient.criar();           // configuração padrão
IbgeClient ibge = IbgeClient.comConfig(config);  // configuração customizada (ver Configuração)
```

## Começo rápido
```java
import java.util.List;
import solutions.held.ibge.IbgeClient;
import solutions.held.ibge.localidades.Escopo;
import solutions.held.ibge.model.localidades.Uf;

IbgeClient ibge = IbgeClient.criar();

// Localidades: municípios do Paraná
ibge.localidades().listarMunicipios(Escopo.uf(Uf.PR))
        .forEach(m -> System.out.println(m.nome()));

// Agregados (SIDRA): IPCA de janeiro/2012 no Brasil
ibge.agregados().listarObservacoes(
        solutions.held.ibge.agregados.ConsultaDados.doAgregado(1419)
                .variavel(63).periodos("201201").nivel("N1"))
        .forEach(o -> System.out.println(o.periodo() + " = " + o.valor().bruto()));

// Nomes: ranking nacional de prenomes
ibge.nomes().listarRanking()
        .forEach(r -> System.out.println(r.ranking() + ". " + r.nome()));
```