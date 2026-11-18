El presente proyecto describe la documentación de un Sistema de Gestión Inteligente de Flotas de Drones (Dronflow) para la materia de Diseño de Software, cuarto semestre.

El sistema permite registrar y controlar una flota de drones de distintos tipos, crear misiones, asignarles drones automáticamente, validar sus rutas, monitorear el vuelo con alertas, llevar el historial de vuelos y recomendar mantenimiento preventivo.

Toda la documentación está organizada en secciones, siguiendo un orden formal de especificación de requisitos.

| Capítulo | Contenido |
|---|---|
| 1. Introducción | Propósito del producto |
| 2. Descripción General | Descripción del producto |
| 3. Requerimientos de Interfaces | UI, hardware, software y comunicaciones |
| 4. Características del Sistema | Historias de Usuario divididas en módulos del sistema |
| 5. Requisitos No Funcionales | Restricciones de tecnología y requisitos significativos de arquitectura |
| 6. Mockups | Mockup de cada historia de usuario (draw.io) |

## Descripción general del proyecto
Dronflow tiene como finalidad centralizar la operación de una flota de drones. El sistema busca:

* Mantener un inventario confiable de drones y su estado operativo.
* Automatizar la asignación de drones a misiones según batería, cercanía y prioridad.
* Evitar que los vuelos atraviesen zonas restringidas.
* Alertar de forma inmediata sobre batería baja, desvíos e ingresos a zonas restringidas.
* Anticipar fallas mediante recomendaciones de mantenimiento preventivo.
* Dar visibilidad global de la flota y de las misiones pasadas.

El sistema permitirá, de manera general:

* Registrar drones de tipo entrega, inspección y monitoreo/fotografía.
* Crear misiones, asignarlas automáticamente y seguir su avance.
* Intervenir una misión en curso: pausar, reanudar, redirigir o abortar.
* Generar alertas clasificadas por severidad y notificarlas en tiempo real.
* Registrar el historial de vuelos y los resultados de mantenimiento.
* Gestionar usuarios con rol de administrador u operador.

## Objetivo general
Diseñar y documentar un sistema de información que gestione una flota de drones, garantizando seguridad en los datos, trazabilidad de los vuelos y facilidad de uso para el personal operativo y de administración.

## Objetivos específicos
* Analizar los requisitos funcionales y no funcionales del sistema.
* Elaborar los artefactos de modelado: historias de usuario con criterios INVEST y Gherkin, diagramas de clases y de componentes.
* Definir una arquitectura que responda a los atributos de calidad requeridos (mantenibilidad, seguridad, rendimiento).
* Documentar todo el proceso mediante herramientas metodológicas de ingeniería de requisitos.

## Características principales del sistema
* **Extensibilidad:** nuevos tipos de dron o de misión se agregan con 2 clases nuevas como máximo, sin modificar código existente.
* **Seguridad:** autenticación obligatoria y contraseñas almacenadas con hash y sal.
* **Rendimiento:** alertas críticas notificadas en 1 segundo o menos; soporte de 50 drones activos concurrentes.
* **Fiabilidad:** el historial de vuelos y misiones no se pierde ante un cierre inesperado.
* **Usabilidad:** interfaz clara y mensajes de error accionables.

## Contenido de la documentación
En esta wiki se presenta:

* Introducción, descripción general y restricciones del proyecto.
* Historias de usuario (HU-01 a HU-22), cada una con su issue en el repositorio.
* Requisitos no funcionales y restricciones de tecnología.
* Mockups de cada historia de usuario (HU-01 a HU-22).

## Autor
Juan Esteban Cuaran Santander
Estudiante de Ingeniería de Software
Universidad Cooperativa de Colombia
