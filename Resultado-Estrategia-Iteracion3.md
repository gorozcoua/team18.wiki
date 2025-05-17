# 📋 Informe de Resultados de Estrategia de Pruebas

**Aplicación Bajo Pruebas (ABP):** Vinilos  
**Versión evaluada:** Release V1.0.5 (Semana 7)  
**Fecha del informe:** 16/05/2025  
**Ambiente de pruebas:**  
- Sistema Operativo: Android Lollipop 5.0  
- Dispositivo: Emulador Pixel 5  
- API: 34

---

## 🔍 1. Introducción

Este documento presenta los resultados del proceso de pruebas funcionales ejecutado sobre la aplicación **Vinilos**, versión **V1.0.5**, desarrollada para dispositivos Android. La aplicación permite consultar información sobre álbumes musicales, artistas y el detalle de cada uno.

Cabe resaltar que en esta **tercera iteración** se corrigieron satisfactoriamente las incidencias reportadas en el **issue #27** correspondiente a la **segunda iteración**.

---

## 📌 2. Alcance del informe

Este informe cubre pruebas funcionales enfocadas en:

- Consulta del catálogo de álbumes  
- Consulta del listado de artistas  
- Consulta del detalle de álbum  
- Consulta del detalle de un artista

Las pruebas manuales y e2e se realizaron en un entorno emulado. 
Se incluyen pruebas de rendimiento y accesibilidad utilizando firebase en esta etapa.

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

## ✅ 5. Resultados de pruebas manuales y e2e

### 📊 Resumen general:

| Total de pruebas ejecutadas | Pruebas con incidencias | Incidencias resueltas | Pruebas exitosas |
|-----------------------------|--------------------------|------------------------|------------------|
| 6                           | 0                        | 0                      | 6 (100%)         |

### 🗂️ Detalle por prueba:

| ID Prueba | Fecha      | Tester         | Funcionalidad                   | Requerimiento | Tipo Escenario | Escenario | Resultado         | Observaciones        |
|-----------|------------|----------------|----------------------------------|----------------|----------------|-----------|--------------------|-----------------------|
| P00101    | 16/05/2025 | Gerardo Orozco | Consultar catálogo de álbumes   | Funcional      | Positivo       | E00101    | Sin incidencias    | Ejecutar con red      |
| P00102    | 16/05/2025 | Gerardo Orozco | Consultar catálogo de álbumes   | Funcional      | Negativo       | E00102    | Sin incidencias    | Ejecutar sin red      |
| P00301    | 16/05/2025 | Gerardo Orozco | Consultar listado de artistas   | Funcional      | Positivo       | E00301    | Sin incidencias    | Ejecutar con red      |
| P00302    | 16/05/2025 | Gerardo Orozco | Consultar listado de artistas   | Funcional      | Negativo       | E00302    | Sin incidencias    | Ejecutar sin red      |
| P00201    | 16/05/2025 | Gerardo Orozco | Consultar detalle de álbum      | Funcional      | Positivo       | E00201    | Sin incidencias    | Ejecutar con red      |
| P00401    | 16/05/2025 | Gerardo Orozco | Consultar detalle de un artista | Funcional      | Positivo       | E00401    | Sin incidencias    | Ejecutar con red      |

---

## ✅ 6. Resultados de pruebas de reconocimiento firebase
### Resumen general:
Se evidencia una navegación correcta en la aplicación sin evidencia de errores durante la prueba de estrés.
![image](https://github.com/user-attachments/assets/7985d471-e1de-48b6-b19f-b58d67a08417)
### Registros:
Se evidencia una navegación correcta en la aplicación sin evidencia de errores durante la prueba de estrés.
![image](https://github.com/user-attachments/assets/7a7b8a35-2d88-4a72-a891-c55137cb65bf)
### Capturas de pantalla:
Se evidencia una navegación correcta en la aplicación sin evidencia de errores durante la prueba de estrés.
![image](https://github.com/user-attachments/assets/e01eb08a-e42c-4599-851a-7fc971d5b286)
### Rendimiento:
Se destaca el uso correcto de la estrategia de caché para ahorro de memoria en los llamados de red casi nulos.
![image](https://github.com/user-attachments/assets/6da3061c-a764-407a-9e85-4bb6ce1829f0)
### Accesibilidad:
Se tomarán en cuenta recomendaciones en el momento de mejorar accesibilidad.
![image](https://github.com/user-attachments/assets/b47df0dc-6271-4eac-ba99-9000fdba92c6)
![image](https://github.com/user-attachments/assets/cc8a5e05-9739-4c3f-94d0-d3d31016e716)
![image](https://github.com/user-attachments/assets/7afb117b-cdd4-4165-ad4b-3501fef33b1c)
![image](https://github.com/user-attachments/assets/fa12e38b-7dcf-4820-952d-fea476ecc4f5)
![image](https://github.com/user-attachments/assets/95ee71f1-16be-4022-b992-4abb143ca561)





## 🔎 7. Análisis por funcionalidad

### 🎵 7.1 Catálogo de álbumes
- Se validó la correcta carga y presentación del catálogo.
- La app maneja correctamente escenarios sin conexión.

**Resultado:** ✅ Funcional y estable.

### 🎤 7.2 Listado de artistas
- Presenta la información esperada desde el servidor.
- Flujo negativo controlado apropiadamente.

**Resultado:** ✅ Cumple con los requerimientos.

### 💿 7.3 Detalle de álbum
- Visualización de contenido sin errores.
- Navegación fluida.

**Resultado:** ✅ Funcional.

### 👤 7.4 Detalle de un artista
- Nueva funcionalidad integrada exitosamente.
- Se mostró toda la información relevante.

**Resultado:** ✅ Correctamente implementada.

---

## 📝 8. Observaciones

- La aplicación respondió de manera consistente en todos los escenarios.
- No se presentaron fallos ni cierres inesperados.
- Las pruebas realizadas indican una buena madurez del producto.
- Se validó la corrección del issue #27 reportado en la iteración anterior.

---

## 💡 9. Recomendaciones

1. Ejecutar pruebas en dispositivos físicos para validar experiencia real de usuario.  
2. Incluir pruebas automatizadas para cubrir regresiones futuras.  
3. Continuar monitoreando estabilidad en nuevos módulos que se agreguen.

---

## 📘 10. Conclusión

La versión **V1.0.5** de la aplicación **Vinilos** ha superado exitosamente todos los escenarios de prueba definidos para esta iteración. La funcionalidad recién incorporada para consultar el detalle de un artista se comportó correctamente.

Además, se confirmó la corrección de las incidencias reportadas en el issue #27 de la segunda iteración, lo que evidencia un adecuado proceso de mejora continua.

Se recomienda continuar con la siguiente etapa de pruebas o considerar su despliegue a producción según cronograma establecido.

---
