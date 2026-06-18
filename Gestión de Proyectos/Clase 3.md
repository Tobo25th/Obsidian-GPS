2026-03-31
# MODELOS DE CICLO DE VIDA

### El Proceso
![[Pasted image 20260406104455.png]]
Problema --> Dominio de aplicación
			Modelos Conceptuales ---> Solución o Software
			Modelos Formales

### Procesos y ciclo d vida


""Necesidad --> !!Obtención de Requisitos --> ""SRS --> !!Diseño del sistema (Doc de diseño) --> !!Programar el código --> ""Código ejecutable --> !!Probar el sistema --> ""Sistema Software

!!PROCESO
""PRODUCTO

### Paradigmas
Status quo -> Definición de problemas --> Desarrollo técnico --> Integración de soluciones --> Status quo (Recursivo)

- Aplicable a todos los casos
- modelo del caos

- El desarrollo de objetos es lo más práctico, se espera cambie de paradigma
- Paradigmas cambian a medida q se genera conocimiento.

### Modelos de ciclo de vida
#### Problemas del usuario

- Grado de definición(usuario): alto o bajo
- Grado de comprensión (ingeniero): Alto o bajo
- Volatilidad (Software): Estable o volátil.

#### Equipo de Desarrollo

- Experiencia en el dominio: Alta o baja
- Experiencia en las técnicas: Alta o baja

### Crisis del Software

> [!IMPORTANTE]

[[Gestión de Proyectos/Evolución y Crisis|Evolución y Crisis]]

### Modelos de ciclo de vida

#### No hay uno adecuado

| SISTEMAS SOFTWARE                                 | CICLO DE VIDA (En base a las iteraciones) |
| ------------------------------------------------- | ----------------------------------------- |
| FACIL: BIEN DEFINIDO, BIEN COMPRENDIDO, ESTABLE   | CORTO                                     |
| DIFICIL: MAL DEFINIDO, MAL COMPRENDIDO, INESTABLE | LARGO                                     |

- Se evalúan los cambios y permiten acercarse de manera iterativa a lo que necesita el cliente


CORTO
   |
   |
  V
  LARGO
#### Secuencial:
- Cascada
- Mejora Iterativa
- Prototipado desechable
#### Incremental
#### Prototipo evolutivo


#### Dividir un proyecto en etapas para
- Planeamiento: Que hago después?
- Visibilidad del proceso: Estamos dentro de la agenda? / Que se completó y que no
- Administración intelectual: Darle a distintos grupos de desarrollo distintas actividades
- División de trabajos

#### Modelo de procesos
- Producción confiable y eficiente:  mejora del proceso por calidad.
- Producción predecible: capacidad para planificar, agendar, presupuestar.
- Estandarización: Ventaja económica de procesos y componentes estándares.
- Automatización

#### Motivaciones
- Modelos "Codificar y corregir" - Cambios
- Usuarios no técnicos: Necesidad de un cuidadosos análisis de requerimientos.
- Escala y complejidad: Necesidad de trabajo en equipo.  --> *Cuanto más complejo es el problema más lo es la solución*
	- Estructura y coordinación
	- Control de comunicación
	- Necesidad de etapas de diseño, testing de unidad e integración.
- Necesidad de predicción
- Requerimientos de calidad

- Proceso de  software intelectual, de diseño, en contraposición a la fabricación de productos físicos.
- El software es inestable: ventaja de ser flexible, pero los cambios en los requerimientos dificultan un proceso controlado.



### Definiciones

- Un ***proceso*** es el conjunto de actividades que se ejecutan al acometer una tarea
- Un ***modelo de ciclo de vida*** es una descripción de un proceso software de alto nivel que, típicamente se encofra hacia las fases del producto.
- Un ***método*** es, en general un procedimiento ordenado para acometer una tarea. En el desarrollo de software, es un proceso de tallado para conseguir alguno de sus objetivos.
- Una ***metodología*** es el conjunto de los materiales utilizados en un proyecto de software que típicamente incluye métodos y un ciclo de vida así como las herramientas, estándares , practicas y otros instrumentos

#### Ciclo de vida

- El ciclo de vida del software es el conjunto de fases por las que pasa un producto software desde su definición inicial hasta que deja de utilizarse.
- Implícita o explícitamente, todos los productos de software pasan al menos por las fases:
	- Requisitos: se determinan las necesidades del cliente y las restricciones del producto
	- Diseño: se determinan la estructura y organización del sistema de software.
	- Codificación: Se escribe el software
	- Prueba: Se ejercita el sistema para encontrar defectos
	- Mantenimiento: Se corrige y mejora el producto después de haberlo entregado al cliente.

#### Ciclo de vida - Modelos

- ### De procesos
	- Lineal secuencial
	- Construcción de prototipos
	- DRA
### De procesos evolutivos
	- Incremental
	- Espiral
	- Ensamblaje de componentes
	- Desarrollo concurrente
- ### Métodos formales
- ### Cuarta generación

### Riesgos

- Riesgo es la posibilidad de que ocurra algo con consecuencias negativas
- En el software pueden darse en:
	- Riesgos en desarrollo: Los proyectos pueden fallar o llegar tarde, los productos pueden no satisfacer a los clientes, las organizaciones pueden ser super o infra utilizadas.
	- Riesgos en mantenimiento: Este puede ser menos preciado, las mejoras pueden llegar tarde y mal, los productos pueden ser imposibles de mantener.
	- Riesgos en el uso: Los productos pueden fallar por no aportar ninguna ventaja competitiva, los productos pueden resultar demasiado caros, no fiables, inestables, difíciles o peligrosos de usar o pueden fallar porque no protegen la seguridad.

#### Gestión de riesgos - Modelo en espiral

- Gestión de riesgos es el proceso ordenado de identificar, analizar y tener controlados los riesgos
- Meta-modelo en espiral:
	- Incorpora la gestión de riesgos como parte integrante del ciclo de vida.
	- Antes de cada fase importante, se identifican y analizan los riesgos y se dan los pasos necesarios para acotarlos.
	- Si el proyecto no progresa adecuadamente puede ser abandonado
-  Fue desarrollado por Barry Bohem en 1988)*


## Diagrama en espiral


### Modelo de prototipos

> [!NOTE]
> #### ==Un prototipo es un modelo de trabajo de (O parte de) un sistema final==

- Hay 2 modos de usar los prototipos:
	- En las fases de requisitos o de diseño de un modelo en cascada o como herramienta para cualquier modelo de ciclo de vida: prototipado rápido o desechable.
	- En un modelo de prototipado evolutivo, también llamado desarrollo incremental con mejora iterativa o programación exploratoria.

### Reutilización

Ensamblaje de componentes:
- Componentes candidatos
- Buscar componentes en candidatos
- Extraer componentes disponibles
- Construir componentes no disponibles
- Poner nuevos componentes en biblioteca