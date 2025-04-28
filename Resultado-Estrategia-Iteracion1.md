Resultados de Estrategia de Pruebas
Durante el proceso de desarrollo de la aplicación Vinilos, se llevaron a cabo pruebas exploratorias para validar la funcionalidad principal en diferentes escenarios y condiciones. A continuación, se resumen los resultados obtenidos:
Ambiente de Pruebas
Versión probada: Release V1.0.1
Entorno: Android Lollipop 5.0, emulador Pixel 5 con API 34
Escenarios de Prueba Ejecutados
Se diseñaron y ejecutaron varios casos de prueba enfocados en la consulta de catálogos de álbumes y artistas, cubriendo tanto escenarios positivos (funcionamiento esperado) como negativos (fallos de red o API). Todos los casos fueron ejecutados por el tester Gerardo Orozco el 22/04/2025.
| Identificador | Fecha | Autor/Tester | Funcionalidad | Requerimiento | Tipo de Escenario | Nombre del Escenario | Descripción Detallada | Errores Encontrados |
|---------------|-------------|------------------|-------------------------------|---------------|-------------------|---------------------|--------------------------------------------------------------------|---------------------|
| P00101 | 22/04/2025 | Gerardo Orozco | Consultar catálogo de álbumes | Funcional | Positivo | E00101 | Consultar catálogo de álbumes en condiciones normales | Sin incidencias |
| P00102 | 22/04/2025 | Gerardo Orozco | Consultar catálogo de álbumes | Funcional | Negativo | E00102 | Consultar catálogo de álbumes en ausencia de red o falla del API | Sin incidencias |
| P00301 | 22/04/2025 | Gerardo Orozco | Consultar listado de artistas | Funcional | Positivo | E00301 | Consultar el listado de artistas en condiciones normales | Sin incidencias |
| P00302 | 22/04/2025 | Gerardo Orozco | Consultar listado de artistas | Funcional | Negativo | E00302 | Consultar el listado de artistas en ausencia de red o falla del API| Sin incidencias |

Conclusiones
Cobertura: Las pruebas cubrieron tanto escenarios funcionales como de error, asegurando que la aplicación responde adecuadamente ante la ausencia de red o fallos del API.
Resultados: No se detectaron incidencias en ninguno de los escenarios probados, lo que indica que las funcionalidades principales de consulta de álbumes y artistas funcionan correctamente bajo las condiciones evaluadas.
Recomendación: Continuar con pruebas adicionales para otras funcionalidades y escenarios, así como pruebas en dispositivos físicos para complementar la validación en emulador.

