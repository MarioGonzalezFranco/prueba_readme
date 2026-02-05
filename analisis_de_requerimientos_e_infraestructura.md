# Práctica 2  
## Análisis de requerimientos y an lisis de infraestructura

---

## 1. Integrantes del grupo
- Nombre completo - Carnet'
- Nombre completo - Carnet'
- Nombre completo - Carnet'
- Nombre completo - Carnet'
- Nombre completo - Carnet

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
**Descripción:**  alta disponibilidad
**Origen (necesidad):**  

### Requerimiento 2
**Descripción:**  
**Origen (necesidad):**  

### Requerimiento 3
**Descripción:**  
**Origen (necesidad):**  

---

## 4. Validaci¢n de requerimientos

### 4.1 Instrumento de recopilación utilizado

- **Tipo de instrumento:** (cuestionario)  
- **Justificación de la elección:**  datos inmediatos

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
| Req. 3 | S¡ / No | S¡ / No | S¡ / No | |

---

## 5. Priorizaci¢n de requerimientos

### 5.1 Matriz de priorización

| Requerimiento | Impacto Operativo (Alto/Medio/Bajo) | Criticidad Técnica (Alta/Media/Baja) | Prioridad Final |
|--------------|-------------------------------------|--------------------------------------|----------------|
| Req. 1 - alta disponibilidad | alto | alta | alta |
| Req. 2 | | | |
| Req. 3 | | | |

### 5.2 Justificación de prioridades

- **Requerimiento 1:**  (alta disponibilidad)  las caidas del sistema detienen completamente el trabajo del personal. Desde el punto de vista técnico, comprometen la estabilidad general del sistema.
- **Requerimiento 2:**  
- **Requerimiento 3:**  

---

## 6. Análisis básico de infraestructura

### 6.1 Requerimientos analizados (alta prioridad)

- Requerimiento seleccionado 1  
- Requerimiento seleccionado 2  

---

### 6.2 Recursos de infraestructura involucrados

#### Requerimiento 1
- Procesamiento:  
- Memoria:  
- Almacenamiento:  
- Red:  

#### Requerimiento 2
- Procesamiento:  
- Memoria:  
- Almacenamiento:  
- Red:  

---

### 6.3 Riesgos técnicos y puntos únicos de falla (SPOF)

| Requerimiento | Riesgo identificado | Posible SPOF | Justificación |
|--------------|--------------------|--------------|---------------|
| Req. 1 | | | |
| Req. 2 | | | |
