# Reporte de Accesibilidad - Proyecto Vinilos

## 📋 Información general del Reporte
| **Campo**               | **Detalle**                                                                 |
|-------------------------|-----------------------------------------------------------------------------|
| **Fecha de realización** | 17 de mayo de 2025                                                         |
| **Persona ejecutora**     | Juan Bermudez            |
| **Herramienta usada**   | Accessibility Scanner v2.4.1 (Google)                                      |
| **Dispositivo de prueba** | Modelo: Samsung Galaxy S22 Ultra, Sistema operativo: Android 13                           |
| **Versión app**         | Vinilos 1.0.5                                                   |

## 🎯 Objetivo del Análisis
Garantizar que la aplicación cumple con los estándares WCAG 2.1 nivel AA y las pautas de accesibilidad de Android, enfocándose en:
- Contraste adecuado para usuarios con baja visión
- Navegación coherente para tecnología asistiva
- Adaptabilidad a diferentes configuraciones de accesibilidad

## 🔍 Metodología
1. **Pruebas manuales**:
   - Revisión de todos los componentes visuales
   - Validación de flujos principales
2. **Herramientas automáticas**:
   - Accessibility Scanner para análisis de contraste y tamaño

## Tabla de Contenidos
1. [HU001: Consultar catálogo de álbumes](#hu001)
2. [HU002: Consultar información de álbum](#hu002)
3. [HU003: Consultar listado de artistas](#hu003)
4. [HU004: Consultar información de artista](#hu004)
5. [Recomendaciones generales](#recomendaciones)

---
Puede consultar la evidencia visual detallada de las incidencias presentadas en este reporte en la siguiente carpeta Drive: https://drive.google.com/drive/folders/1US8VpLdVFBwWUEklprHiuNHJVcoNubOC?usp=sharing
---

<a name="hu001"></a>
## HU001: Consultar catálogo de álbumes

**Descripción**: Navegación por el catálogo de álbumes para selección

### 📸 Evidencia visual
<div style="display: flex; flex-wrap: wrap; gap: 8px; margin: 10px 0;">
  <img src="https://github.com/user-attachments/assets/ced85c6c-8aff-481d-ac40-7268b5863109" width="150" style="border: 1px solid #ddd; border-radius: 4px;" alt="Incidencia contraste álbumes">
</div>

### 🔍 Incidencias detectadas
| Elemento | Problema | Contraste | Colores |
|----------|----------|-----------|---------|
| `album_image` | Contraste muy bajo | 1.19:1 | `#C5C7B9`/`#D6D8CB` |
| `album_image` | Contraste insuficiente | 2.23:1 | `#454746`/`#000100` |
| `album_image` | Color inválido | 1.62:1 | `#1ASE12`/`#070D0D` |
| `album_image` | Contraste bajo | 2.43:1 | `#2D5261`/`#010504` |

### 💡 Sugerencias
- Reemplazar combinaciones problemáticas
- Establecer mínimo 3:1 para elementos no textuales
- Corregir código de color inválido

---

<a name="hu002"></a>
## HU002: Consultar información de álbum

**Descripción**: Visualización de detalles completos de álbumes

### 📸 Evidencia visual
<div style="display: flex; flex-wrap: wrap; gap: 8px; margin: 10px 0;">
  <img src="https://github.com/user-attachments/assets/e134ada5-e92c-4248-bb39-9a95db1243f7" width="150" style="border: 1px solid #ddd; border-radius: 4px;" alt="Incidencia texto álbum">
</div>

### 🔍 Incidencias detectadas
| Elemento | Problema | Contraste | Área afectada |
|----------|----------|-----------|---------------|
| `album_detail` | Contraste texto | 3.24:1 | Texto: `#666666` |
| ViewGroup | Texto truncado | - | `[136,1480][474,1818]` |
| ViewGroup | Texto no adaptable | - | `[520,1480][858,1818]` |

### 💡 Sugerencias
- Aumentar contraste a mínimo 4.5:1
- Permitir expansión vertical del texto
- Implementar scroll para contenido extenso

---

<a name="hu003"></a>
## HU003: Consultar listado de artistas

**Descripción**: Visualización de artistas disponibles

### 📸 Evidencia visual
<div style="display: flex; flex-wrap: wrap; gap: 8px; margin: 10px 0;">
  <img src="https://github.com/user-attachments/assets/7670e754-6d21-412b-9296-43edf3530666" width="150" style="border: 1px solid #ddd; border-radius: 4px;" alt="Incidencia artistas">
</div>

### 🔍 Incidencias detectadas
| Elemento | Problema | Contraste | Colores |
|----------|----------|-----------|---------|
| `musician_image` | Bajo contraste | 2.38:1 | `#7F6554`/`#29333C` |

### 💡 Sugerencias
- Ajustar combinación de colores
- Crear componente estándar accesible

---

<a name="hu004"></a>
## HU004: Consultar información de artista

**Descripción**: Visualización de detalles de artistas

### 📸 Evidencia visual
<div style="display: flex; flex-wrap: wrap; gap: 8px; margin: 10px 0;">
  <img src="https://github.com/user-attachments/assets/82480890-1930-4bf4-aa04-fe5c47dc4bd7" width="150" style="border: 1px solid #ddd; border-radius: 4px;" alt="Incidencia artista">
</div>

### 🔍 Incidencias detectadas
| Elemento | Problema | Ubicación | Impacto |
|----------|----------|-----------|---------|
| ViewGroup | Texto truncado | `[136,1389][474,1727]` | Información incompleta |

### 💡 Sugerencias
- Implementar contenedores expansibles
- Añadir control "Mostrar más/menos"

---

<a name="recomendaciones"></a>
## 🔧 Recomendaciones generales

**Diseño Accesible**:
- Paleta con contraste mínimo 4.5:1 (texto) y 3:1 (gráficos)
- Tipografía accesible (16px mínimo, peso 400)
- Componentes con áreas táctiles de 48x48dp

**Validación**:
- Pruebas de contraste y zoom 200%
- Test con lectores de pantalla
- Checklist de accesibilidad

**Herramientas**:
- [WAVE Evaluation Tool](https://wave.webaim.org/)
- [Contrast Checker](https://webaim.org/resources/contrastchecker/)