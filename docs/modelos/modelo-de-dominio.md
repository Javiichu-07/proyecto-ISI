# Modelo de dominio de Proyecto Simbiosis

| Versión | Fecha | Estado |
| --- | --- | --- |
| 0.1 | 02/12/2026 | Borrador |

Al crear el modelo a partir de esta plantilla, actualiza esta tabla con la versión, la fecha y el estado del documento de trabajo.

## 1 Propósito y alcance

Este documento recoge el modelo conceptual de dominio de **Proyecto Simbiosis** a partir del [acta de acuerdos sobre la información del dominio](../captura/acta-acuerdos-informacion-dominio.md).

**Vistas construidas:**

- **Gestión de usuarios** (apartado 3.1): cubre identidad y cuenta, perfiles y participación, relaciones de cuidado, acreditación profesional y aprobación/administración de cuentas, conforme a los apartados 2 y 9.1 del acta.
- **Gestión de recetas** (apartado 3.2): cubre recetas e ingredientes, autoría y validación, y comentarios y valoraciones, conforme a los apartados 3 y 9.2 del acta.

**Vistas pendientes:**

- **Foro** (apartado 3.3)
- **Gestión de datos de salud** (apartado 3.4)
- **Gestión de publicaciones de salud** (apartado 3.5)
- **Moderación de contenidos** (apartado 3.6)
- **Guía interactiva** (apartado 3.7)
- **Organización en paquetes** (apartado 3.8)

**Límites del análisis:** el alcance actual es parcial; conserva las áreas no modeladas como pendientes y mantiene aplazados los aspectos recogidos en los apartados 9.1 y 9.2 del acta (solicitudes pendientes y relaciones finalizadas, detalle de documentación profesional, plazos de conservación y condiciones detalladas de activación, suspensión, expulsión y eliminación; así como la eliminación de cuentas de cuidadores y nutricionistas en recetas, el historial de ediciones, categorías y etiquetas, estadísticas y calculadora nutricional).

## 2 Fuentes y convenciones

Consulta el [acta de información del dominio](../captura/acta-acuerdos-informacion-dominio.md), el [Documento de Visión](../vision/vision_y_alcance.md), la [SRS y su glosario](../requisitos/srs.md) y el [catálogo](../requisitos/catalogo-requisitos.md). Distingue los acuerdos confirmados de las propuestas provisionales y de los aspectos aplazados.

Representa clases conceptuales, atributos y relaciones. Cada clase pertenece a un paquete de origen y puede aparecer en varias vistas del mismo modelo. Los nombres de archivo no llevan versiones; Git conserva los estados registrados.

## 3 Vistas del modelo de dominio

Exporta cada vista trabajada a PNG en `docs/modelos/imagenes/` y añade aquí su imagen mediante un enlace relativo. Mientras una imagen no exista, conserva únicamente el texto de pendiente; no añadas enlaces rotos.

### 3.1 Gestión de usuarios

![Gestión de usuarios](imagenes/clases-dominio-gestion-usuarios.png)

Fuente principal: acta §2 y acuerdos del apartado 9.1.

### 3.2 Gestión de recetas

![Gestión de recetas](imagenes/clases-dominio-gestion-recetas.png)

Fuente principal: acta §3 y acuerdos del apartado 9.2.

### 3.3 Foro

Pendiente. Imagen prevista: `clases-dominio-foro.png`. Fuente principal: acta §4 y acuerdos del apartado 9.

### 3.4 Gestión de datos de salud

Pendiente. Imagen prevista: `clases-dominio-gestion-datos-salud.png`. Fuente principal: acta §5 y acuerdos del apartado 9.

### 3.5 Gestión de publicaciones de salud

Pendiente. Imagen prevista: `clases-dominio-gestion-publicaciones-salud.png`. Fuente principal: acta §6 y acuerdos del apartado 9.

### 3.6 Moderación de contenidos

Pendiente. Imagen prevista: `clases-dominio-moderacion-contenidos.png`. Fuente principal: acta §7 y acuerdos del apartado 9.

### 3.7 Guía interactiva

Pendiente. Imagen prevista: `clases-dominio-guia-interactiva.png`. Fuente principal: acta §8 y acuerdos del apartado 9.

### 3.8 Organización en paquetes

Pendiente. Imagen prevista: `paquetes-dominio.png`. Paquete raíz: `Dominio`. Paquetes funcionales: `01 Usuarios`, `02 Recetas`, `03 Foro`, `04 Datos de Salud`, `05 Publicaciones de Salud`, `06 Moderación de Contenidos`, `07 Guía Interactiva`.

Incluye las clases que ayuden a explicar la organización. Por cada dependencia, indica qué clase referenciada la justifica y cuál es su paquete de origen. Conserva el carácter parcial del trabajo si todavía faltan áreas.

## 4 Justificación de las decisiones

Anota solo las decisiones que necesitan explicación y su respaldo en el acta o los requisitos. No transcribas el catálogo ni describas en texto cada elemento ya visible en las figuras.

## 5 Fuentes de las vistas

Relaciona cada vista trabajada con el apartado del acta y las referencias que hayas utilizado. Basta una referencia breve por vista y las precisiones necesarias.

## 6 Cuestiones abiertas

Registra preguntas concretas y aspectos aplazados. Si utilizas una propuesta provisional del acta, conserva esa condición. No inventes reglas para completar el diagrama.

## 7 Revisión y evolución

Resume el estado del modelo y las decisiones revisadas. Guarda el documento y sus imágenes en el mismo commit para poder recuperar una versión completa.
