
### Fundamentos del Diseño Modular

#### Dos Aspectos Principales

- Código
	- Estilos
	- Eficiencia

[[Evolución y Crisis#La crisis del software|Crisis del Software]]

- Relación directa con la calidad
- Enfoque para el diseño de software

> [!Definicion]
> Dividir un sistema complejo en componentes o módulos independientes y reutilizables, cada uno con una función específica

#### Módulo
- Encapsula una funcionalidad específica
- Opera de manera independiente
- Desarrollo, mantenimiento y reutilización (Idealmente) sin afectar el resto del sistema.

#### Beneficios

- Mantenibilidad
	- Los cambios en un módulo tienen menos probabilidades de afectar a otros. Facilita la corrección de errores y la adición de nuevas funcionalidades.
- Reusabilidad
	- Los módulos bien diseñados pueden ser reutilizados en diferentes partes del mismo proyecto o en otros proyectos.
- Legibilidad
	- Un sistema modular es más fácil de entender y navegar, ya que se divide en partes lógicas
- Escalabilidad
	- Escalar aspectos específicos del sistema sin afectar a otros
- Desarrollo en paralelo
	- Diferentes equipos pueden trabajar en módulos separados simultáneamente, acelerando el proceso de desarrollo.
- Pruebas simplificadas
	- Los módulos individuales pueden ser probados de forma aislada, facilitando la identificación y corrección de errores.

#### Modelos
Perfomance, Control, Manto
			|
		    v
- Modelo físico: Organización de Modulos
- Modelo Lógico: Funcionalidad

#### Diseño Modular
- Diagrama de componentes (Físico)
- Diagrama de clases (Lógico)

#### Fundamentos
- Abstracción
- Refinamiento
- Modularidad
- Arquitectura de Software
- Jerarquía del control
- Estructura de Datos
- Procedimientos del Software
- Ocultamiento de la Información

> [!Importante]
> El Diseño Modular se realiza antes de la codificación


#### Diseño Modular Efectivo

- **Identificación de funcionalidades** : Analizar los requisitos del software y descomponerlos en módulos lógicos.
- Definición de Interfaces: Especificar claramente cómo interactúan los módulos entre sí.
- Consideración de dependencias: Minimizar las dependencias entre módulos.
- Usar Patrones de diseño: Algunos patrones pueden ayudar a lograr un diseño modular

- Alta cohesión
	- Cada módulo debe tener un propósito bien definido y sus elementos internos deben estar fuertemente relacionados
- Bajo Acoplamiento
	- Los módulos deben depender lo menos posible unos de otros. Las interacciones deben ser claras y limitadas.
- Encapsulamiento
	- Ocultar la complejidad interna de un módulo y exponer solo una interfaz bien definida
- Abstracción
	- Proporcionar una visión simplificada de la funcionalidad de un modulo.


### Estilos de Codificación

Conjunto de reglas y convenciones para escribir código fuente

- Definición: Diseño - Fácilmente aplicable
- Implementación: Codificación
- Objetivo:
	- Confiabilidad
	- Legibilidad
	- Mantenibilidad


#### Beneficios

- LEGIBLIDAD
	- Código fácil de entender por otros desarrolladores y uno mismo
- Mantenibilidad
	- Facilita la modificación, depuración y extensión del código
- Consistencia
	- Uniformidad en proyectos con múltiples colaboradores
- Reducción de errores
	- Un estilo claro puede prevenir errores sutiles
- Profesionalismo 
	- Un código bien formateado refleja cuidado y atención al detalle

#### Aspectos Claves

#### Formato
 - Identación: Uso consistente de espacios o tabulaciones al comienzo de la línea
 - Longitud de línea: Límites recomendados para mejorar la legibilidad en diferentes pantallas.
 - Espaciado: Uso adecuado de espacios alrededor de operadores, coma, paréntesis, etc.
#### Nomenclatura
- Variables: Nombres descriptivos y significativos
- Funciones: Nombres que indiquen la acción que realizan.
- Clases: Nombres sustantivos que representen la entidad
- Constantes: Nombres en mayúsculas con guiones bajos.
#### Comentarios
- Propósito: Explica el "por que" del código, no solo "el qué"
- Tipos de Comentarios: Comentarios de línea, de bloque, documentación.
- Cuándo comentar: Lógica compleja, decisiones importantes, interfaces públicas
- Evitar: Comentarios obvios o desactualizados.


#### Estructura del Código
- Organización de archivos
	- Separación lógica de módulos y funcionalidades.
- Imports
	- Orden y agrupamiento de las importaciones.
- Funciones Cortas
	- Funciones que realizan una tarea específica
- Evitar Código repetitivo
	- Crear variables, funciones o clases


#### Manejo de errores
- Uso de excepciones
	- Estructurar el código para manejar posibles errores de manera controlada.
- Bloques try-catch
- Mensajes de errores claros
	- Facilitar la depuración



#### Interfaz de E/S
- Validar todos los datos de entrada
- Formato de entrada simple
- Ayuda de ingreso / ayuda contextual
- Diseñar informes normalizados

#### Construcción de Sentencias
- Estructuras de control descendente
- Utilizar el mínimo número de sentencias
- Profundidad de control (Anidamiento)
- Uso correcto de bucles


#### Herramientas
- Cada lenguaje tiene sus estilo
- Hay herramientas de estilo disponibles
	- Automatización: Ahorro de tiempo y esfuerzo al no tener que formatear manualmente
	- Consistencia Automática: Asegura que todo el código sea del mismo estilo.
	- Integración en el flujo de trabajo: Se puede configurar para ejecutarse al guardar o en la integración continua.
#### Estilos En grupos de trabajo
- Importancia de acuerdos: Definir y documentar el estilo de codificación del equipo
- Guías de estilo: Crear o adoptar guías existentes
- Revisiones de Código: Verificar el cumplimiento del estilo durante las revisiones.


#### Estilos - Adopción de ESTILO
- Investigar y Elegir: Seleccionar un estilo existente o crear uno propio.
- Documentar: Escribir una guía clara y concisa.
- Comunicar: Informar al equipo sobre el estilo adoptado.
- Ser consistente: Aplicar el estilo de manera uniforme en todo el proyecto.
- Actualizar: El estilo puede evolucionar con el tiempo.
### Eficiencia de Código
#### Eficiencia
- Uso de recursos críticos en forma eficiente
	- Requisito de rendimiento
	- La eficiencia se incrementa con un buen diseño
	- Paralelo a la simplicidad

#### Eficiencia en Código - 1
- Simplificar expresiones
- Bucles Anidados
- Evitar arrays multidimensionales
- Evitar punteros y listas complejas
- No mezclar tipos de datos
- Aritmética entera y expresiones lógicas

#### Eficiencia en Código - 2 Uso de memoria
- Evitar arrays multidimensionales
- Simplicidad
- Memoria RAM muy barata VS grandes volúmenes de datos
- Generación de reportes

#### Eficiencia en Código - 3 E/S 
- A usuario:
	- Comprensible con mínimo esfuerzo intelectual
- A otro dispositivo
	- Minimizar peticiones de E/S
	- Tratamiento con buffer
	- Método aceptable más simple
	- Por bloques
	- Tener en cuenta el dispositivo