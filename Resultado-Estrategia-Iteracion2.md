# 📋 Informe de Resultados de Pruebas  
**Aplicación Bajo Pruebas (ABP): Vinilos**  
**Versión evaluada:** Release V1.0.1  
**Fecha del informe:** 06/06/2025  
**Elaborado por:** Gerardo Orozco  
**Ambiente de pruebas:**  
- Sistema Operativo: Android Lollipop 5.0  
- Dispositivo: Emulador Pixel 5  
- API: 34

---

## 🔍 1. Introducción

Este documento presenta los resultados del proceso de pruebas funcionales ejecutado sobre la aplicación **Vinilos**, versión **V1.0.1**, desarrollada para dispositivos Android. Esta app permite consultar información sobre álbumes musicales y artistas.

---

## 📌 2. Alcance del informe

Este informe cubre pruebas funcionales enfocadas en:

- Consulta del catálogo de álbumes
- Consulta del listado de artistas
- Consulta del detalle de álbum

Las pruebas se realizaron en un entorno emulado. No se incluyen pruebas de rendimiento, seguridad ni usabilidad en esta etapa.

---

## 🎯 3. Objetivos de las pruebas

- Verificar que las funcionalidades cumplan con los requerimientos definidos.
- Validar el comportamiento esperado ante entradas válidas e inválidas.
- Detectar posibles errores o desviaciones.
- Proveer evidencia para la toma de decisiones respecto a la liberación de la versión.

---

## 🧪 4. Metodología de pruebas

Se emplearon **pruebas funcionales de caja negra**, clasificadas en:

- **Escenarios Positivos:** Entrada válida y comportamiento esperado.
- **Escenarios Negativos:** Entrada inválida y manejo adecuado de errores.

Las pruebas fueron ejecutadas manualmente y documentadas con sus respectivos resultados.

---

## ✅ 5. Resultados de pruebas

### 📊 Resumen general:

| Total de pruebas ejecutadas | Pruebas con incidencias | Pruebas exitosas |
|-----------------------------|--------------------------|------------------|
| 5                           | 0                        | 5 (100%)         |

### 🗂️ Detalle por prueba:

| ID Prueba | Fecha       | Tester          | Funcionalidad                | Requerimiento | Tipo Escenario | Escenario        | Resultado         |
|-----------|-------------|------------------|-------------------------------|----------------|----------------|------------------|-------------------|
| P00101    | 22/04/2025  | Gerardo Orozco  | Consultar catálogo de álbumes | Funcional      | Positivo       | E00101           | Sin incidencias   |
| P00102    | 22/04/2025  | Gerardo Orozco  | Consultar catálogo de álbumes | Funcional      | Negativo       | E00102           | Sin incidencias   |
| P00301    | 22/04/2025  | Gerardo Orozco  | Consultar listado de artistas | Funcional      | Positivo       | E00301           | Sin incidencias   |
| P00302    | 22/04/2025  | Gerardo Orozco  | Consultar listado de artistas | Funcional      | Negativo       | E00302           | Sin incidencias   |
| P00201    | 06/06/2025  | Gerardo Orozco  | Consultar detalle de álbum    | Funcional      | Positivo       | E00201           | Sin incidencias   |

---

## 🔎 6. Análisis por funcionalidad

### 🎵 6.1 Catálogo de álbumes
- Se validó la correcta carga y presentación del catálogo.
- Se probaron respuestas vacías y errores de servidor sin incidencias.

**Resultado:** ✅ Estable y funcional.

### 🎤 6.2 Listado de artistas
- Correcta carga de artistas desde el servidor.
- Comportamiento adecuado ante ausencia de datos.

**Resultado:** ✅ Cumple requisitos.

### 💿 6.3 Detalle de álbum
- Visualización completa y correcta del detalle de un álbum.
- Sin fallos al navegar entre pantallas.

**Resultado:** ✅ Funcionalidad sólida.

---

## 📝 7. Observaciones

- No se identificaron fallos ni cierres inesperados.
- La experiencia fue estable en el entorno emulado.
- Se recomienda realizar pruebas en dispositivos reales.

---

## 💡 8. Recomendaciones

1. **Pruebas no funcionales:**  
   - Rendimiento con conexiones lentas  
   - Compatibilidad con versiones recientes de Android  
   - Accesibilidad y usabilidad

2. **Ampliar cobertura:**  
   - Funcionalidades no evaluadas (creación de álbumes, comentarios, etc.)

3. **Automatización:**  
   - Implementar pruebas automáticas para flujos críticos.

---

## ✅ 9. Conclusión

La aplicación **Vinilos V1.0.1** ha superado con éxito las pruebas funcionales realizadas. No se han identificado errores o comportamientos inesperados. Se recomienda continuar con otras etapas del aseguramiento de calidad para su futura liberación en producción.

---
