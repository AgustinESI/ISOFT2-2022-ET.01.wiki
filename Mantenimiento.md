# Mantenimiento
# Informe de diagnóstico
Tras la ejecución del comando `mvn site:site` obtenemos la siguiente [información](https://daniel-machuca.github.io/), partiendo de aqui generamos un informe de diagnóstico con los respectivos cambios.

## Mantenimiento correctivo.
**Objetivo**: Localizar y eliminar defectos que potencialmente pueden causar fallos.

| **ID** | **Plugin** | **Clase**                          | **Error**                                                                                                                                    | **Impacto** | **Prioridad** | **Asignación**           | **Fecha inicio** | **Fecha fin** | **Issue**                                                      |
|--------|------------|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|-------------|---------------|--------------------------|------------------|---------------|----------------------------------------------------------------|
| 1      | FindBugs   | ISOFT2_2022_ET.ISOFT2_2022_ET.Principal | Found reliance on default encoding in Principal.<static initializer for Principal>(): new java.util.Scanner(InputStream) | Alto        | 2             | Daniel Machuca         | 18-12-2022       | 18-12-2022    | [#2](https://github.com/AgustinESI/ISOFT2-2022-ET.01/issues/2) |
| 2      | FindBugs   | ISOFT2_2022_ET.ISOFT2_2022_ET.Principal | Possible null pointer dereference of value in ISOFT2_2022_ET.ISOFT2_2022_ET.Main.leerEnteros() on exception path                             | Media       | 3             | Eduardo Yergas|   19/12/22     |    19/12/22 | [#3](https://github.com/AgustinESI/ISOFT2-2022-ET.01/issues/3) |




## Mantenimiento perfectivo.
**Objetivo**: Mejorar o añadir funcionalidad debido a cambios en los requisitos de un producto software.

| **ID** | **Plugin** | **Clase**                                               | **Error**                                                                                       | **Impacto** | **Prioridad** | **Asignación** | **Fecha inicio** | **Fecha fin** | **Issue**                                                    |
| ---------- | -------------- | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------- | ----------------- | ------------------ | -------------------- | ----------------- | ---------------------------------------------------------------- |
| 1          | \-             | ISOFT2\_2022\_ET.ISOFT2\_2022\_ET.model.DateController | Remplazar la funcionalidad y añadirla a la clase Date para mejorar la eficiencia y compresión. | Medio           | 4                 | Daniel Machuca    | 18-12-2022           | 18-12-2022        | [#1](https://github.com/AgustinESI/ISOFT2-2022-ET.01/issues/4) |




## Mantenimiento preventivo.
**Objetivo**: Modificar el software para mejorar sus propiedades sin alterar sus especificaciones funcionales.
| **ID** | **Plugin** | **Clase** | **Error**                                                                                                                                                      | **Impacto** | **Prioridad** | **Asignación**       | **Fecha inicio** | **Fecha fin** | **Issue**                                                    |
| ---------- | -------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- | ----------------- | ------------------------ | -------------------- | ----------------- | ---------------------------------------------------------------- |
| 1          | Javadoc        | \-            | Ampliar la documentación de las clases como se indica en el plugin [JavaDoc](https://daniel-machuca.github.io/apidocs/index.html)                                    | Bajo            | 1                 | Daniel-Machuca          | 18/12/2022           | 18/12/2022        | [#1](https://github.com/AgustinESI/ISOFT2-2022-ET.01/issues/5) |
| 2          | Checkstyle     | \-            | Solucionar los problemas de codificación existentes en la aplicación acorde a los indicados en  la [documentación](https://daniel-machuca.github.io/checkstyle.html) | Alto            | 4                 | Eduardo Yergas |     19/12/22      | 19/12/22        | [#2](https://github.com/AgustinESI/ISOFT2-2022-ET.01/issues/6) |


## Mantenimiento adaptativo.
**Objetivo**: Adaptarse a cambios en el entorno de trabajo


# Informe de ejecución

Tras la realización de los cambios propuestos se hace una ejecución del programa y se vuelve a introducir el comando `mvn site:site` para obtener el enlace que dejamos en la tabla de abajo. El primer enlace es antes del mantenimiento, y el de la derecha como bien indicamos es del post mantenimiento
| **Pre-Mantenimiento**                     | **Post-Mantenimiento**                    |
|-------------------------------------------|-------------------------------------------|
| [Enlace 1](https://daniel-machuca.github.io/) | [Enlace 2](https://eduyer.github.io/) |