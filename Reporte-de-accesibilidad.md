# Reporte Consolidado de Accesibilidad - Proyecto Vinilos

## Tabla de Contenidos
1. [HU001: Consultar catálogo de álbumes](#hu001-consultar-catálogo-de-álbumes)
2. [HU002: Consultar información detallada de un álbum](#hu002-consultar-información-detallada-de-un-álbum)
3. [HU003: Consultar el listado de artistas](#hu003-consultar-el-listado-de-artistas)
4. [HU004: Consultar información detallada de un artista](#hu004-consultar-información-detallada-de-un-artista)
5. [Recomendaciones Generales](#recomendaciones-generales)

---

## HU001: Consultar catálogo de álbumes

**Resumen**: Como usuario visitante, quiero navegar por el catálogo de álbumes para seleccionar los que más me interesan.

### 📸 Evidencia visual

*Descripción: Bajo contraste en imagen de álbum (1.19:1)*



![HU001 - Incidencia 1](https://github.com/user-attachments/assets/714a7268-b645-4bdf-8d59-8277893877f5)
![HU001 - Incidencia 2](https://github.com/user-attachments/assets/88298cf7-011a-4a27-b9de-4f4b65245d3f)
![HU001 - Incidencia 3](https://github.com/user-attachments/assets/72813c53-0422-477b-aed6-a388fe12790a)
![HU001 - Incidencia 4](https://github.com/user-attachments/assets/917b0436-ca99-480b-aa42-881a629ab8b0)

### 🔍 Incidencias detectadas
| Elemento | Problema | Contraste Actual | Contraste Sugerido | Colores Afectados |
|----------|----------|------------------|--------------------|-------------------|
| `album_image` | Contraste muy bajo | 1.19:1 | 3.00:1 | Primer plano: `#C5C7B9`, Fondo: `#D6D8CB` |
| `album_image` | Contraste insuficiente | 2.23:1 | 3.00:1 | Primer plano: `#454746`, Fondo: `#000100` |
| `album_image` | Color inválido y bajo contraste | 1.62:1 | 3.00:1 | Primer plano: `#1ASE12` (inválido), Fondo: `#070D0D` |
| `album_image` | Contraste inferior al recomendado | 2.43:1 | 3.00:1 | Primer plano: `#2D5261`, Fondo: `#010504` |

### 💡 Sugerencias
1. **Corrección prioritaria** del elemento con contraste 1.19:1
   - Reemplazar combinación actual por:
     - `#FFFFFF` sobre `#2D5261` (contraste 6.8:1)
     - `#000000` sobre `#F5F5F5` (contraste 16.8:1)

---

## HU002: Consultar información detallada de un álbum

**Resumen**: Como usuario visitante, quiero ver detalles completos de un álbum (título, canciones, género, sello).

### 📸 Evidencia visual
![HU002 - Incidencia 1](https://github.com/user-attachments/assets/808920ab-bcd5-4df1-ac25-36e570b2b83c) 
*Descripción: Texto con contraste insuficiente (3.24:1)*

![HU002 - Incidencia 2](https://github.com/user-attachments/assets/b6460ab6-d426-42f0-8126-e7390d16a90f)
*Descripción: Texto truncado en área fija*

![HU002 - Incidencia 3](https://github.com/user-attachments/assets/dbdc6614-b576-499c-b711-d84492b46ba1)

### 🔍 Incidencias detectadas
| Elemento | Problema | Contraste Actual | Contraste Sugerido | Colores Afectados |
|----------|----------|------------------|--------------------|-------------------|
| `album_detail_relea...` | Contraste insuficiente en texto | 3.24:1 | 4.50:1 | Texto: `#666666`, Fondo: `#141218` |
| ViewGroup (coords) | Texto truncado | - | - | Área: `[136,1480][474,1818]` |
| ViewGroup (coords) | Texto no adaptable | - | - | Área: `[520,1480][858,1818]` |

### 💡 Sugerencias
1. **Mejoras de contraste**:
   - Cambiar texto a `#868686` (4.6:1)
   - Alternativa óptima: `#FFFFFF` (15.9:1)

---

## HU003: Consultar el listado de artistas

**Resumen**: Como usuario visitante, quiero ver un listado completo de artistas disponibles.

### 📸 Evidencia visual
![HU003](https://github.com/user-attachments/assets/65d68bf7-ea66-47d5-8c75-60f23bfa2529)
*Descripción: Bajo contraste en imágenes de artistas (2.38:1)*

### 🔍 Incidencias detectadas
| Elemento | Problema | Contraste Actual | Contraste Sugerido | Colores Afectados |
|----------|----------|------------------|--------------------|-------------------|
| `musician_image` | Bajo contraste en imágenes | 2.38:1 | 3.00:1 | Primer plano: `#7F6554`, Fondo: `#29333C` |

### 💡 Sugerencias
1. **Ajustes visuales**:
   - Opción 1: Fondo `#1A1F24` (3.2:1)
   - Opción 2: Primer plano `#9E7D68` (3.1:1)

---

## HU004: Consultar información detallada de un artista

**Resumen**: Como usuario visitante, quiero ver información detallada de un artista (biografía, datos relevantes).

### 📸 Evidencia visual 
![HU004 - Incidencia 1](https://github.com/user-attachments/assets/8a6f749d-6a78-4ded-a575-1b632ec262a2)
*Descripción: Texto de biografía truncado*

### 🔍 Incidencias detectadas
| Elemento | Problema | Ubicación | Impacto |
|----------|----------|-----------|---------|
| ViewGroup | Texto truncado | `[136,1389][474,1727]` | Información incompleta |

### 💡 Sugerencias
1. **Mejoras de diseño**:
   - Contenedores expansibles
   - Botón "Mostrar más/menos" para biografías largas

---

## Recomendación General

### Establecer una estrategia de Diseño Accesible
**Guía de estilo unificada**:
- Establecer una paleta de colores con contraste mínimo de 4.5:1 para texto y 3:1 para elementos gráficos
- Definir tipografía accesible: tamaño mínimo de 16px para contenido principal, con peso de fuente de 400 mínimo
- Crear componentes reutilizables con:
  - Áreas táctiles mínimas de 48x48dp
  - Espaciado adecuado entre elementos (mínimo 8dp)
  - Estados visuales claros para elementos interactivos

**Sistema de diseño**:
- Implementar un modo de alto contraste como opción configurable
- Garantizar que todos los iconos tengan alternativa textual
- Establecer un orden lógico de lectura para tecnología asistiva