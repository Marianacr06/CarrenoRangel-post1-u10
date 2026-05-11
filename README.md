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
Coloca las capturas en img/:
- img/checkpoint1-tests.png
- img/checkpoint2-integration.png
- img/checkpoint3-jacoco.png
