# Creación de pruebas
![build](https://img.shields.io/badge/build-passing-green?style=flat-square&logo=Java&logoColor=white)
![coverage](https://img.shields.io/badge/coverage-91%25-green?style=flat-square) 
![execution](https://img.shields.io/badge/coverage-Tests%20run%3A%2012%2C%20Failures%3A%200%2C%20Errors%3A%200-blue?style=flat-square) 
![JUnit](https://img.shields.io/badge/JUnit-4.13.2-blue?style=flat-square) 
![JaCoCo](https://img.shields.io/badge/JaCoCo-0.8.7-blue?style=flat-square) 
![Surefire](https://img.shields.io/badge/Maven%20Surefire-3.0.0--M7-blue?style=flat-square&logo=Apache%20Maven)
![doxia-site-renderer](https://img.shields.io/badge/doxia--site--renderer-1.9.2-blue?style=flat-square)
![PMD](https://img.shields.io/badge/PMD-3.8-blue?style=flat-square)
![FindBugs](https://img.shields.io/badge/findbugs-latest-blue?style=flat-square)
![CheckStyle](https://img.shields.io/badge/checkstyle-latest-blue?style=flat-square)
![JXR](https://img.shields.io/badge/jxr-latest-blue?style=flat-square)
![JavaDoc](https://img.shields.io/badge/javadoc-latest-blue?style=flat-square)

## Código de casos de prueba 
Siguiendo la teoría de cobertura de código MC/DC hemos creado 15 casos de pruebas, todos ellos en la clase [LeapYearTest](https://github.com/AgustinESI/ISOFT2-2022-ET.01/blob/main/src/test/java/LeapYearTest.java)

Todos ellos siguen dos formatos:
* Test que controlan que se lanza una excepción

```java
	@Test(expected = NumerosValidosException.class)
	public void CdP1() {
		Date d = new Date();
		...
		dateController.isLeapYear(d);
}
```

* Test que comprueba que el funcionamiento es correcto
```java
@Test
	public void CdP5() {
		Date d = new Date();
		...
		assertFalse(dateController.isLeapYear(d));
	}
```
# Pruebas
Los resultados de los tests y cobertura alcanzada se pueden comprobar en los enlaces de la parte inferior. La cobertura ha sido del `91%` en la clase `DateController` que es donde se encuentra la lógica de negocio.

| **Pre-Mantenimiento**                     | **Post-Mantenimiento**                    |
|-------------------------------------------|-------------------------------------------|
| [Enlace 1](https://daniel-machuca.github.io/) | [Enlace 2](https://eduyer.github.io/) |

