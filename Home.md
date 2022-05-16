#  Resemble.js vs Backstop.js

## Resemble.js


### Ventajas
* Resemble mantiene una imagen base que compara contra diferentes pantallazos que se toman durante el ejercicio de las pruebas.
* En caso de encontrar alguna diferencia mayor al nivel de tolerancia permitido, el test fallará.

### Desventajas
* Dado que realiza una comparación pixel por pixel, requiere un mayor esfuerzo del programador para organizar el código.
***

## Backstop.js


### Ventajas
* Soporta varios puertos de ejecución de pruebas.
* Es fácil de configurar y correr los casos de prueba.
* Es útil para reportar errores de UI.

### Desventajas
* Es necesario que el entorno de pruebas comparta los mismos fixures que la referencia, ya que al comparar los pantallazos se requiere que el resultado de la prueba sea predecible. 
***


#  Kraken vs Cypress

## Cypress

### Ventajas
* GUI de ejecución de pruebas y paso a paso de cada escenario
* Permite el uso de selectores CSS
* Trazabilidad sencilla al momento de detectar errores en los tests
* Permite definición de variables globales del proyecto para evitar duplicación de entrada

### Desventajas
* No soporta de forma nativa el patrón GWD
* Ejecución limitada en ciertos navegadore
***

## Kraken
### Ventajas
* Soporta el patrón GWD de forma nativa
* Toma screenshots de cada paso ejecutado
* Permite el uso de selectores CSS
* Da facilidades para hacer pruebas de interacción entre usuarios
* Permite definición de variables globales del proyecto para evitar duplicación de entradas
* Permite hacer pruebas en aplicaciones Web y Móviles de forma simultánea

### Desventajas
* Ocasionalmente los errores no brindan información suficiente, nos gustaría que la ventana permaneciera luego de que ocurre un error, actualmente se cierra
* Curva de aprendizaje de la herramienta debido a faltas en la documentación
* Se debe instalar adb para instalarlo
* La ventana no brinda trazabilidad del proceso ejecutado
***