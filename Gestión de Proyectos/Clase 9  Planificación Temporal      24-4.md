## Planificación Temporal 

>[!CAMARA ARG DE SOFTWARE]
>Fija precios

### Contenido
- Planificación Temporal
- Buenas prácticas PM
- Control
- Conclusiones


### DIAGRAMA GANTT

### Planificación Temporal
La planificación temporal es el proceso de organizar y secuenciar las actividades de un proyecto asignando tiempos de inicio, duración y fin a cada tarea para alcanzar los objetivos dentro del plazo establecido.

#### Que define
El orden lógico de las actividades, sus duraciones y las relaciones de dependencia entre ellas.

#### Que permite
Identificar cuando inicia y termina cada tarea, quien es el responsable y que recursos necesitan.

#### Que evitan
Retrasos, solapamientos, cuellos de botella y el incumplimiento de plazos comprometidos.

### Componentes

- Actividades/ responsables
	- Unidades de trabajo con nombre, duración est y recursos asignados. Son el bloque del cronograma
- Duración y esfuerzo
	- Duración: Tiempo Transc/ Esfuerzo: HH. No siempre coinciden
- Dependencias
	- Relaciones entre tareas: Fin-Inicio/ Inicio-Inicio/ fin-fin/ Determinan el orden de ejecución.
- Hitos
	- Eventos de duración cero que marcan la conclusión de fases o entregables importantes del proyecto

[[Evolución y Crisis#La crisis del software|Crisis del Software]]

#### Concepto

- Schedule: Horario
- Milestone: Hito
- Lag: Retardo
- Float(Tambien Slack): Holgura
	- Free float: Holgura Libre es la cantiddad de tiempo que una actividad se puede retrasar sin retrasar el inicio temprano de cualquier otra actividad subsiguiente
- Critical Path: Camino Crítico
	- Es el camino de tareas que tienen holgura = 0 -> Si se retrasa una actividad se retrasa todo el proyecto
- Critical Path Method:
	- Metodo de la ruta critica/ WIKI
- Program Evaluation and Review Technique
	- Teq de evaluación y revisión de programas/ Wiki

- Alcance
	- WBS (Work breakdown Structure)
	- Estructura de descomposición del trabajo
	- Herramienta de gestión de proyectos que permite organizar tareas en una estructura jerárquica.
	- Composición del WBS
		- Deliverables: Entregables del proyecto
		- Activities: Actividades



- **Modelo**
	- Diagrama de gantt
	- Tipos de dependencias entre tareas
		- FIN-INICIO(FIRST IN-FIRST OUT)
		- INICIO INICIO (PARALELO)
		- FIN-FIN (FINALIZAR ANTES O DESPUÉS DE LA ULTIMA TASK)


### Buenas Prácticas

- R1- LA METODOLOGÍA DE CALENDARIZACIÓN DEBERÍA ESTAR DOCUMENTADA Y APROBADA
- R2- EL CALENDARIO DEBERÍA TENER UN ALCANCE COMPLETO
- R3 - LAS ACTIVIDADES DE LEVEL OF EFFORT NO DEBERÍAN SER CRÍTICAS Y NO DEBERÍAN TENER NINGUNA VARIANZA.
- R4 - LAS ACTIVIDADES DEBERÍAN TENER NOMBRES ÚNICOS
- R5 - LAS ACTIVIDADES DEBERÍAN TENER UN VERBO
- R6 - CADA ACTIVIDAD DEBERÍA TENER AL MENOS UN PREDECESOR Y UN SUCESOR
- R7 - LAS ACTIVIDADES NO DEBERÍAN ESTAR SUELTAS
- R8 - LA MAYORÍA DE LAS RELACIONES DEBEN SER FIN-INICIO
- R9 - LAS RELACIONES INICIO-FIN DEBERÍAN EVITARSE TANTO COMO SEA POSIBLE.
- R10 - NO DEBERÍAN USAR RETARDOS LARGOS
- R11 - EL NUMERO DE RETARDOS DEBERÍA SER EL MENOR POSIBLE
- R12 - EL NUMERO DE LAGS DEBE REDUCIRSE
- R13 - NO DEBERÍA HABER HOLGURAS NEGATIVAS
- R14 - LAS ACTIVIDADES NO DEBERÍAN TENER HOLGURAS LARGAS
- R15 - LAS ACTIVIDADES NO SE DEBERÍAN DIVIDIR
- R16 - LAS RESTRICCIONES DE FECHAS DEBERÍAN SER LAS MENOS POSIBLES
- R17 -  ES MEJOR IMPLEMENTAR LAS RESTRICCIONES DE FECHAS MEDIANTE HITOS
- R18 - LAS ACTIVIDADES NO DEBERÍAN TENER DURACIONES LARGAS
- R19 - LAS UNIDADES DE DURACIÓN DEBERÍAN SER LAS MISMAS.
- R20 


#### Buenas prácticas PLANIFICACION TEMPORAL

- DESCOMPONER TAREAS PEQUEÑAS:
	- ninguna debe durar más de 2 semanas. Permite mejorar el control y deteccion temprana de problemas
- Guardad la línea base antes de comenzar
	- Sin línea base no se pede medir el desvío. Guarlarla es el primer acto de control del proyecto.
- Proteger la ruta crítica
	- Asignar recursos senior.