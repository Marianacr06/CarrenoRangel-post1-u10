# CarrenoRangel-post1-u10

Suite de pruebas con JUnit 5, Mockito, @WebMvcTest, @DataJpaTest y JaCoCo.

## Requisitos
- Java 17
- Maven 3.9+

## Ejecutar pruebas
mvn clean test

## Clases de prueba
- TareaServiceTest: pruebas unitarias con Mockito.
- TareaControllerTest: pruebas web con MockMvc.
- TareaRepositoryTest: pruebas JPA con H2 en memoria.

## Cobertura
El reporte se genera en target/site/jacoco/index.html (umbral 70% de lineas).

## Evidencias
- CAPTURA1 (tests en verde)

![CAPTURA1](img/CAPTURA1.png)

- CAPTURA2 (integracion o repositorio)

![CAPTURA2](img/CAPTURA2.png)
