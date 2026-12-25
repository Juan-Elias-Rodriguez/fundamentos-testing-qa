# Fundamentos de Testing QA

Workshop de Coderhouse completado el **25 de diciembre de 2026**. Este repositorio reúne el certificado, los trabajos del curso y el portfolio final de QA Tester.

## Contenido

| Carpeta | Qué hay |
|---|---|
| `certificado/` | Certificado del workshop (PDF) |
| `entregables/` | Los trabajos del curso, en el orden en que los entregué |
| `portfolio/` | Portfolio final (14 páginas) y resumen de una página |
| `evidencias/` | Capturas reales de la ejecución de pruebas, con recuadros |

## Entregables

| # | Trabajo | Tema | Resultado |
|---|---|---|---|
| 01 | [Criterios de aceptación](entregables/01-Criterios-de-Aceptacion.pdf) | Historias de usuario y criterios medibles | 100 % |
| 02 | [Anatomía de un caso de prueba](entregables/02-Anatomia-de-un-Caso-de-Prueba.pdf) | Estructura de un caso (opcional) | 97 % |
| 03 | [Reporte de bugs](entregables/03-Reporte-de-Bugs.pdf) | Cómo documentar bugs reproducibles (opcional) | 97 % |
| 04 | [Matriz de trazabilidad (RTM)](entregables/04-Matriz-de-Trazabilidad-RTM.xlsx) | 6 requisitos, 13 casos, cobertura con fórmulas | 100 % |
| 05 | [Pre-entrega M1: requisitos](entregables/05-Preentrega-M1-Documento-de-Requisitos.pdf) | 4 historias de usuario, criterios y 5 ambigüedades | 99 % |
| 06 | [Pre-entrega M2: suite de casos](entregables/06-Preentrega-M2-Suite-de-Casos.pdf) | 9 casos positivos, negativos y de borde | 91 % |
| 07 | [Pre-entrega M3: ejecución y bugs](entregables/07-Preentrega-M3-Ejecucion-y-Bugs.pdf) | Ejecución real y reporte de 5 bugs | 95 % |
| 08 | [Portfolio final](portfolio/Rodriguez_Juan_PortfolioQA.pdf) | Proyecto integrador con trazabilidad y conclusión de calidad | 92 % |

El resumen de una página para postulaciones está en [`portfolio/Resumen-1-pagina.pdf`](portfolio/Resumen-1-pagina.pdf).

## Proyecto final

Pruebas funcionales de **búsqueda** y **carrito** en [Automation Exercise](https://automationexercise.com), un sitio público de práctica.

- 10 casos ejecutados el 25/12/2026: 3 pasaron, 5 fallaron y 2 quedaron bloqueados.
- 5 bugs reportados, todos en estado Nuevo, con severidad, prioridad y capturas.
- Sin defectos Blocker ni Critical. Recomendación condicionada: corregir antes BUG-004 (Enter no ejecuta la búsqueda) y BUG-002 (búsqueda sin resultados, sin mensaje).
- Los casos de registro y recuperación de contraseña quedaron **diseñados y no ejecutados**: el sitio de práctica no permite preparar sus precondiciones.

**Limitaciones:** el curso no indicaba una aplicación de práctica, así que elegí un sitio público. Los casos de stock quedaron bloqueados porque la aplicación no muestra el stock. Algunas capturas incluyen anuncios externos a la aplicación.

## Qué aprendí

- Escribir historias de usuario (Como / Quiero / Para) con criterios de aceptación medibles.
- Diseñar casos positivos, negativos y de borde con valores límite y partición de equivalencia.
- Reportar bugs reproducibles y justificar severidad y prioridad con una regla común.
- Mantener la trazabilidad requisito → caso → bug y la cobertura en una matriz.
- Escribir una conclusión de calidad honesta sobre alcance y límites de las pruebas.

## Uso de IA

Los trabajos fueron elaborados con ayuda de Claude (IA) y revisados por el estudiante. Claude operó el navegador para la ejecución de las pruebas del proyecto final; los resultados son los observados en la aplicación real.
