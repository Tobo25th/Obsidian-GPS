
# Estimación del esfuerzo por Casos de Uso


- Tamaño
- Esfuerzo
- Costos
> [!A TENER EN CUENTA ANTES DEL PROYECTO]

- Esfuerzo se define como la cantidad de trabajo necesario para completar una actividad. Se mide en horas-hombre
- Hora-Hombre
	- 1 hora-hombre es el esfuerzo realizado por una persona en una actividad durante 1 hora
	- 1 hora hombre = 1* 1persona = h*p
	- Ejemplo 5 h-h:
		- 5 personas durante 1h
		- 1 persona durante 5h
- El esfuerzo es el "área" hxp

### Necesitamos predecir
- Cuanto tiempo lleva el desarrollo
- Cuántas personas se requieren para hacerlo
- Reflexión
	- Cuánto tiempo llevará al ingeniero de software cumplir una tarea dada depende principalmente de:
		- a- La complejidad del problema
		- b- La habilidad del ingeniero.
-

### Necesitamos cuantificar
- Complejidad del sistema
- Funcionalidad
- Complejidad técnica
- Nivel de experiencia que integran el proyecto.
- Tiempo necesario para producir una unidad de complejidad


>[!Se pretende obtener un número único que caracterice completamente al sistema y que se correlacione con la productividad observada del ingeniero]

### Puntos por Caso de uso

- Creado por Gustav Karner
- **Caracteriza la complejidad del sistema mediante puntos de casos de uso (PCU)**
- Para obtener una aproximación del número de horas-hombre para un proyecto
- Derivado empíricamente y aplicable satisfactoriamente en aplicaciones de negocio, como los sistemas de información --> Esto es....

### Calcular UUPC

- Pesar los actores
- Considerar la complejidad de los actores determinando si cada actor es una persona u otro sistema y la forma en la que interactúa con el sistema a desarrollar

Actor | Descripción
Simple: Otro sistema con una API definida
Promedio: Otro sistema interactuando a través de un protocolo o una persona interactuando a a través de una interfaz modo texto







- Contar cuantos tipos de actores existen ene el sistema
- Multiplicar cada tipo de actor por su factor de peso
- Sumar estos productos para obtener el total UAW


Ejemplo

| Actor   | Tipo     |
| ------- | -------- |
| Cliente | Complejo |
|         | Simple   |
### Pesar los Casos de Uso

- Análogamente se trata de determinar si cada caso de uso es simple, promedio o complejo
- Asignar una puntuación al sistema total considerando la complejidad de cada CU
- Alternativas para:
	- Contar transacciones
	- Contar pasos de CU que esté especificado a nivel de Meta de usuario
-

- Por cada CU determinar si es simple, promedio o complejo
- Contar cuántas CU hay en el sistema
- Multiplicar la cantidad de cada tipo por el factor de peso de ese tipo
- Sumar estos productos para obtener el total UUCW
- Necesario Saber como contrar transacciones

### Como conta transacciones:

- Determinar el número de transacciones en cada caso de uso, incluyendo flujo principal y caminos alternativos
- Transacción es el conjunto de actividades atómicas, donde se ejecutan todas ellas o no se ejecuta ninguna.
- Transacción debe incluir explicita o tácitamente las frases
- El actor principal envía una solicitud de datos al sistema
- El sistema valida los datos proporcionados
- El sistema realiza operaciones que cambian su estado interno
- El sistema responde al actor con el resultado de la operación

### Estimación del esfuerzo por proyecto

	