### ¿Qué es un Sprint?
Unidad Básica para un equipo sCRUM.
es una iteración entre 1 y 4 semanas fijas
Se inicia con el compromiso del trabajo
Que se va a hacer (ENTREGABLE)
Como se va a hacer (Tasking)
Durante el desarrollo hay ciertos eventos_
- Daily meeting
- Se auto asigna tareas
- Solución a los bloqueos.
- Finaliza con la demo del entregable

#### Historia de usuario:
Descripción breve de funcionalidad software tal como la percibe el usuario.
Contiene:
- ID
- Titulo
- Descripción: Como [rol] quiero [objetivo] para poder [beneficio]
- Valor: Valor numérico que aporta la historia al cliente. Sirve para priorizar.
- Estimación: Tiempo en PH. Sirve para priorizar
- Pruebas de aceptación: El software debe superarlas frente al cliente para ser aceptado.
### Puntos de Historia de Usuario

- Puntos de historia:
- Fusión de cantidad de esfuerzo para desarrollar la historia de usuario.
- Complejidad del desarrollo
- El riesgo inherente
- Lo importante: Valor relativo de una historia de usuario frente a otra.
- Permite definir la capacidad del equipo de desarrollo.
#### Estimación del esfuerzo de HU
CARACTERISTICAS DESEADAS --> ESTIMAR TAMAÑO --> ESTIMAR DURACIÓN --> CRONOGRAMA
- Dedicar sólo una fracción de ese esfuerzo para obtener resultados adecuados.
- No importa cuánto esfuerzo pongas en una estimación, una estimación sigue siendo una estimación.
- Los equipos ágiles, sin embargo, eligen estar más cerca de la izquierda.

- Tamaño de HU:
	- Días ideales: Es la cantidad de tiempo que toma algo cuando se le despoja de todas las actividades periféricas.
- T-Shirt: XS,S,M,L,XL,etc.
- Puntos de Historias de Usuarios (PH):
	- Es el valor relativo de una HU.

#### QUe hay que suponer a la hora de estimar

- Estimar tamaño por PH o T-SHIRT:
	- Seleccionar una HU pequeña
	- Seleccionar una HU de tamaño medio
- Estimar por días ideales:
	- Es lo único que se realiza
	- Todos los recursos disponibles
	- No hay interrupciones

#### Como deducimos la estimación
- Opinion de expertos: El experto se basa en su intuición o en su instinto y porporciona una estimación.
	- Funciones valoradas por los usuarios. Por lo que no es tan útil en Ágil.
	- Una variedad de habilidades que normalmente realiza más de una persona.
	- No lleva mucho tiempo
- Desegregación: Dividir una historia en parte más pequeñas y faciles de estimar
	- Hay que tener cuidado de no ir demasiado lejos con este enfoque.
	- La probabilidad de olvidar una tarea no solo aumenta.
- Planning poker
	- Combina la opinión de expertos, la analogía y la desagregación en un enfoque divertido para realizar estimaciones que da como resultado estimaciones rápidas pero confiables.
	- Incluyen a todos los desarrolladores del equipo.
	- El PO puede participar en el póker pero no realiza estimaciones.
	- El PO responde cualquier pregunta que tengan los estimadores.
	- Cuando jugar?
		- En planning sprint
		- Cerca del final de cada sprint
- Porque jugar scrum poker
	- Reúne multiples opiniones de expertos para realizar la estimación
	- Se produce un animado diálogo y los participantes son llamados a justificar sus estimaciones.
	- Promediar estimaciones individuales.

#### Velocidad
- Cantidad de PHU quemadas en un sprint
- Se autocorrige a medida que avanza el proyecto
- La estimación en PHU separa completamente la estimación del esfuerzo de la estimación de la duración
#### Ejemplo: Calculo de velocidad basado en capacidad

Supongamos los siguientes datos:
- N° de devs = 4
- Factor de foco inicial (FF) = 0,7 (conveccion)
- Días de duración del sprint = 15
- Velocidad ideal = n° de devs ** días de trabajo = 4x15 = 60

#### Sprint 1
Velocidad = (4x15)x70% = 42HU/sprint
El equipo podrá comprometer historias del Product Backlog que entre todas sumen un máximo de 42 puntos. Toman 42, pero no terminan todo. Solo entregan por 35.
Factor de foco = Vr/Vi => 35/60 = 0,58
Nueva velocidad = (4x15)x0,58 = 34ph/sprint

#### Sprint 2

El equipo se compromete a realizar 34HP y además de cumplirlo toman 10 más
Vr = 34+10 = 44.
FF = Vr/Vi -> 44/60 0,73
Nueva velocidad = (4x15)x0.28 = 39ph

#### Sprint 3
El equipo se encuentra un impedimento y solo puede entregar 20
FF = VR/VI -> 20/60 = 0,33
V = (4x15)x0,49 = 29,4 PH/Sprint

Calculo de velocidad basado en capacidad

Tener en cuenta:
- La estimación del tamaño de las HU se hace por experiencias previas
- Usar prototipos exploratorios de una funcionalidad pequeña del sistema para evaluar la tecnología
- Tener en cuenta que es una estimacion pero las entregas se realizan en tiempo.
- Se puede tomar los primeros sprint para estudio del dominio y la tecnología.

### Estimación del Proyecto


### Velocidad del trabajo
