# Práctica 2  
## Análisis de requerimientos y an lisis de infraestructura

---

## 1. Integrantes del grupo
- Carlos Ernesto Castillo Aguirre – CA100922'
- Wendy Cristabel Hernández Urías – HU10022'
- Mario Enrique Gonzalez Franco – GF100822'
- Francisco Isaac Gálvez Acevedo - GA100422'
- Bryan Gerardo Rodriguez Rodriguez - RR101221

---

## 2. Introducción del caso

Una **empresa comercial pequeña**, con **20 empleados**, utiliza un sistema interno para:
-  Almacenar documentos administrativos
-  Compartir archivos entre áreas
-  Registrar información básica de clientes
    

Actualmente la empresa presenta los siguientes problemas:
-  El sistema se vuelve lento cuando varios usuarios trabajan al mismo tiempo
-  Algunos documentos desaparecen o se sobrescriben
-  El sistema deja de funcionar de forma inesperada durante la jornada laboral
    
La empresa:
-  No cuenta con documentación técnica
-  No tiene personal especializado en TI
-  Describe los problemas £nicamente desde su experiencia diaria

---

## 3. Requerimientos seleccionados

A continuación se listan los requerimientos iniciales utilizados para esta práctica.

### Requerimiento 1
**Descripción:** El sistema debe mantenerse disponible durante la jornada laboral para permitir la continuidad de las operaciones
**Origen (necesidad):** Las caidas del sistema interrumpen el trabajo del personal y afectan directamente la productividad diaria.

### Requerimiento 2
**Descripción:** El sistema debe garantizar la integridad de los documentos y evitar la perdida o sobreescritura de información
**Origen (necesidad):** Se han reportado pérdidas de archivos y versiones incorrectas, lo que compromete la confiabilidad de la información.

### Requerimiento 3
**Descripción:** El sistema debe responder de manera aceptable cuando múltiples usuarios acceden de manera simultánea
**Origen (necesidad):** Durante horas pico el sistema se vuelve lento, afectando el desempeño de los usuarios.

---

## 4. Validaci¢n de requerimientos

### 4.1 Instrumento de recopilación utilizado

- **Tipo de instrumento:** Encuesta
- **Justificación de la elección:** La encuesta permite recopilar de forma rápida y directa la percepción de los usuarios sobre el funcionamiento del sistema y los problemas que enfrentan durante su uso diario.

### 4.2 Preguntas utilizadas

1. ¿Con qué frecuencia el sistema deja de funcionar durante su jornada laboral?
2. ¿Ha perdido documentos o ha notado que archivos se sobrescriben sin intención?
3. ¿El sistema se vuelve lento cuando varios empleados lo utilizan al mismo tiempo?
4. ¿Estos problemas afectan directamente su trabajo diario?
5. ¿Considera que el sistema es confiable para almacenar información importante?

### 4.3 Resultado de la validación

| Requerimiento | ¨Es correcto? | ¨Es necesario? | ¨Es comprensible? | Observaciones |
|--------------|---------------|----------------|-------------------|---------------|
| Req. 1 - alta disponibilidad |si| si | si | Las caidas impredecibles afectan la operación diaria y fueron confirmada por los usuarios  |
| Req. 2 - integridad de archivos | si | si | si | La perdida y sobreescritura de informacion es un problema critico reportado directamente. |
| Req. 3 - rendimiento multiusuario | si | si | si | La lentitud horas pico fue identificada cuando varios empleados usan el sistema |

---

## 5. Priorizaci¢n de requerimientos

### 5.1 Matriz de priorización

| Requerimiento | Impacto Operativo (Alto/Medio/Bajo) | Criticidad Técnica (Alta/Media/Baja) | Prioridad Final |
|--------------|-------------------------------------|--------------------------------------|----------------|
| Req. 1 - alta disponibilidad | alto | alta | alta |
| Req. 2 - integridad de archivos | alto | alta | alta |
| Req. 3 - rendimiento multiusuario| medio | media | media |

### 5.2 Justificación de prioridades

- **Requerimiento 1:**  (alta disponibilidad)  las caidas del sistema detienen completamente el trabajo del personal. Desde el punto de vista técnico, comprometen la estabilidad general del sistema.
- **Requerimiento 2:**  (alta prioridad) La pérdida de información afecta directamente la confiabilidad del sistema. Técnicamente es crítico porque los datos son el activo principal de la organización.
- **Requerimiento 3:**  (media prioridad) La lentitud reduce la productividad, pero no detiene totalmente la operación. Puede abordarse después de asegurar la estabilidad y protección de datos.

---

## 6. Análisis básico de infraestructura

### 6.1 Requerimientos analizados (alta prioridad)

- Alta disponibilidad del sistema
- Integridad y persistencia de archivos

---

### 6.2 Recursos de infraestructura involucrados

#### Requerimiento 1 - Alta disponibilidad del sistema 
- Procesamiento: Afectado. Una sobrecarga de procesamiento puede provocar caídas del sistema durante la jornada laboral.
- Memoria: Afectada. El uso excesivo de memoria puede generar bloqueos o interrupciones del sistema. 
- Almacenamiento:  No afectado directamente. El problema principal no está relacionado con el acceso o capacidad de almacenamiento
- Red: Afectada. Fallas o saturación de la red pueden impedir el acceso al sistema y causar indisponibilidad.

#### Requerimiento 2 - Integridad y persistencia de archivos
- Procesamiento:  Afectado. Errores durante el procesamiento pueden interrumpir el guardado correcto de los archivos.
- Memoria:  Afectada. Fallos de memoria pueden causar pérdida de datos temporales no guardados.
- Almacenamiento:  Afectado. Es el recurso principal involucrado en la pérdida o sobrescritura de información
- Red:  No afectada directamente. La integridad de los archivos no depende directamente de la red en este escenario.

---

### 6.3 Riesgos técnicos y puntos únicos de falla (SPOF)

| Requerimiento | Riesgo identificado | Posible SPOF | Justificación |
|--------------|--------------------|--------------|---------------|
| Req. 1 - Alta disponibilidad del sistema | Sobrecarga de recursos de procesamiento y memoria durante horas de alta demanda. | Dependencia de un único entorno de ejecución para el sistema.| La falta de capacidad para manejar picos de uso puede provocar interrupciones frecuentes del servicio. |
| Req. 2 - Integridad y persistencia de archivos | Corrupción o pérdida de datos durante operaciones de guardado.| Uso de un único repositorio de almacenamiento sin mecanismos de respaldo.| La ausencia de protección ante fallos puede ocasionar pérdida irreversible de información crítica.|
