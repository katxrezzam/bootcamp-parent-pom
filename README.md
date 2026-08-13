# bootcamp-parent-pom

Parent POM comun a todos los microservicios del sistema bancario de `proyecto-bootcamp`.

## Que resuelve

Cada microservicio (repo Git propio) declara este POM como `<parent>` para heredar sin repetir:

- Version de Java (21) y de Spring Boot (4.1.0, via `spring-boot-starter-parent`, sobre Spring
  Framework 7 — requiere Java 17 como minimo).
- BOM de Spring Cloud (2025.1.2, "Oakwood") para los starters de Config, Eureka y Gateway que se usan
  desde la Fase 2 (`spring-cloud-starter-config`, `spring-cloud-starter-netflix-eureka-client`,
  `spring-cloud-starter-gateway`, etc.), sin tener que fijarles version en cada hijo.
- Dependencias comunes: Lombok (`provided`), `reactor-test` (`test`).
- Configuracion de `maven-failsafe-plugin`, para separar tests unitarios (`mvn test`, corre
  `**/*Test.java` via Surefire) de tests de integracion (`mvn verify`, corre `**/*IT.java` via
  Failsafe). Asi los `*IT.java` que dependen de Testcontainers/Docker no bloquean un build local
  que solo corre `mvn test`.

## Como se usa en un microservicio

```xml
<parent>
    <groupId>com.bootcamp</groupId>
    <artifactId>bootcamp-parent-pom</artifactId>
    <version>2.0.0</version>
    <relativePath>../bootcamp-parent-pom/pom.xml</relativePath>
    <!-- o sin relativePath si ya esta instalado en el repositorio Maven local -->
</parent>
```

## Historial de versiones

- **2.0.0** (2026-08-13) — Spring Boot 3.3.4 &rarr; 4.1.0 (Spring Framework 7) y Spring Cloud
  2023.0.3 &rarr; 2025.1.2. Motivo: 3.3.x quedo EOL (sin parches desde ~mayo 2025); se salto directo
  a la ultima linea estable en vez de a 3.5.x porque en este punto del proyecto el costo de migrar
  era minimo (solo existian `bootcamp-parent-pom` y `config-server`).
- **1.0.0** (2026-08-13) — version inicial: Spring Boot 3.3.4, Spring Cloud 2023.0.3.

## Publicacion local

No hay Nexus/Artifactory compartido en este proyecto, asi que cada vez que cambie esta version
hay que reinstalarla en el repositorio Maven local antes de compilar los microservicios que
dependen de ella:

```bash
mvn install
```
