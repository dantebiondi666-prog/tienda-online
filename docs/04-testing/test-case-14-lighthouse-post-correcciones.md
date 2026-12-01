# Test Case 14: Auditoría Lighthouse - Post Correcciones

## Información General

- **Fecha de ejecución:** 27/11/2026.
- **URL testeada:** `http://localhost:8080/`.
- **Rama:** `fix/lighthouse-performance-seo`.
- **Commit base:** `3d41731`.
- **Navegador:** Google Chrome.
- **Servidor local:** `http-server` mediante Node.js.
- **Responsable:** Juan Martin Britos (@juanmartinbritos7-cmd) – Coordinador / DevOps.
- **Herramienta:** Lighthouse (DevTools de Google Chrome).
- **Issues relacionadas:** #139 y #140.
- **Referencias:** [TC11 (baseline)](./test-case-11-lighthouse-baseline.md), [TC12 (post-fetch)](./test-case-12-lighthouse-post-fetch.md) y [TC13 (post-library)](./test-case-13-lighthouse-post-library.md).

## Objetivo

Validar las correcciones de Performance y SEO implementadas
a partir de los hallazgos identificados por el Tester QA
durante las auditorías Lighthouse del Segundo Parcial.

Verificar el cumplimiento de los umbrales establecidos
y comprobar que las modificaciones no introduzcan
regresiones funcionales ni disminuciones en la cobertura.

## Umbrales Mínimos Definidos

- **Performance:** ≥ 95.
- **Accessibility:** ≥ 95.
- **Best Practices:** ≥ 95.
- **SEO:** ≥ 95.

## Resumen de Resultados

| Categoría | TC11 Baseline | TC12 Post-fetch | TC13 Post-library | TC14 Post-correcciones | Umbral | Estado |
|---|---:|---:|---:|---:|---:|---|
| Performance | 93 | 96 | 97 | 97 | ≥ 95 | Cumple |
| Accessibility | 100 | 100 | 100 | 100 | ≥ 95 | Cumple |
| Best Practices | 96 | 96 | 96 | 100 | ≥ 95 | Cumple |
| SEO | 91 | 91 | 91 | 100 | ≥ 95 | Cumple |

Las cuatro categorías alcanzaron el umbral mínimo
establecido para el Segundo Parcial en esta ejecución.

## Correcciones Implementadas

### Issue #139 - Performance

- Eliminación de `@import` de Google Fonts en `css/styles.css`.
- Carga de las fuentes mediante `link` en `index.html`.
- Incorporación de `preconnect` para `fonts.googleapis.com`.
- Incorporación de `preconnect` para `fonts.gstatic.com`.
- Conservación de `font-display: swap` mediante `display=swap`.
- Incorporación del atributo `defer` al script de Bootstrap.

### Issue #140 - SEO

- Incorporación de `meta description` en `index.html`.

### Corrección adicional - Best Practices

- Declaración de un favicon vacío mediante data URI
  para evitar la solicitud automática de `favicon.ico`,
  que anteriormente generaba un error 404.

## Resultados Obtenidos

### Performance: 97

- Se mantiene el puntaje obtenido en el TC13.
- Se implementaron las correcciones relacionadas con
  la carga de fuentes y recursos que bloquean el renderizado.
- Se cumple el umbral mínimo establecido.

### Accessibility: 100

- Se mantiene el puntaje obtenido en las auditorías
  TC11, TC12 y TC13.
- No se observa una disminución en el puntaje
  de accesibilidad automatizada.

### Best Practices: 100

- El puntaje aumenta de 96 a 100 respecto del TC13.
- Se corrigió el error 404 asociado a `favicon.ico`.

### SEO: 100

- El puntaje aumenta de 91 a 100 respecto del TC13.
- Se incorporó la etiqueta `meta description`.
- Se alcanza el umbral mínimo establecido.

## Evidencia de Lighthouse

![Lighthouse post-correcciones](./capturas/lighthouse-correcciones/lighthouse-post-correcciones.png)

## Comparación entre los Cuatro Momentos

- **Performance:** 93 → 96 → 97 → 97.
- **Accessibility:** 100 → 100 → 100 → 100.
- **Best Practices:** 96 → 96 → 96 → 100.
- **SEO:** 91 → 91 → 91 → 100.

En el TC14 se observa el cumplimiento simultáneo
de los cuatro umbrales establecidos.

Las diferencias entre auditorías deben interpretarse
considerando las limitaciones del entorno de ejecución.

## Validación Automatizada

Comandos ejecutados:

```powershell
npm.cmd test
npm.cmd run cobertura
```

| Comando | Resultado | Seed | Tiempo |
|---|---|---|---|
| npm.cmd test | 167 specs, 0 failures | 47394 | 1,054 s |
| npm.cmd run cobertura | 167 specs, 0 failures | 02157 | 1,67 s |

## Comparación de Cobertura

| Indicador | Antes | Después |
|---|---:|---:|
| Sentencias | 95,41% | 95,41% |
| Ramas | 94,16% | 94,16% |
| Funciones | 97,91% | 97,91% |
| Líneas | 95,41% | 95,41% |

No se detectaron regresiones en las pruebas automatizadas
ni disminuciones en la cobertura.

## Validación Funcional en Navegador

- [x] Carga del catálogo mediante Fetch.
- [x] Visualización de imágenes y fuentes.
- [x] Funcionamiento de las animaciones de AOS.
- [x] Apertura y cierre del modal de Bootstrap.
- [x] Incorporación de productos al carrito.
- [x] Modificación de cantidades y eliminación de productos.
- [x] Ausencia de errores en la consola.

**Resultado:** validación funcional satisfactoria.

## Limitaciones

La auditoría se realizó utilizando Google Chrome y
`http-server`, mientras que las auditorías anteriores
del Tester QA utilizaron Microsoft Edge y un servidor
local de Python.

Por lo tanto, las diferencias de rendimiento no pueden
atribuirse exclusivamente a las modificaciones realizadas.

Los resultados corresponden a la ejecución documentada
y están sujetos a la variabilidad propia de Lighthouse.

Esta auditoría complementaria no reemplaza ni modifica
el Test Case 13 de Lighthouse post-library.

### Limitaciones de reproducibilidad

Durante la revisión retrospectiva del PR #160
se verificó la captura original de Lighthouse.

La evidencia confirma la URL auditada y los
puntajes de las cuatro categorías.

Sin embargo, no fue posible recuperar los
siguientes datos de la ejecución original:

| Parámetro | Información disponible |
|---|---|
| Commit base | `3d41731` |
| Commit exacto auditado | No confirmado |
| Navegador | Google Chrome |
| Versión del navegador | No confirmada |
| Versión de Lighthouse | No confirmada |
| Dispositivo | No confirmado |
| Modo de ejecución | No confirmado |
| Servidor | http-server mediante Node.js |
| Informe HTML o JSON | No localizado dentro de docs |

El commit `b26800d` acredita la integración
posterior del PR #143, pero no permite identificar
por sí solo el estado exacto del código auditado.

Estas limitaciones no invalidan los resultados
históricos registrados, pero restringen la
reproducibilidad exacta de la auditoría y su
comparación con las ejecuciones anteriores.

No se realizó una nueva auditoría Lighthouse
como parte de esta revisión retrospectiva.

## Issues Relacionadas

- **#139:** Performance - Recursos que bloquean el renderizado.
- **#140:** SEO - Ausencia de meta description.

Las correcciones fueron implementadas y verificadas
en la rama `fix/lighthouse-performance-seo`.

Al momento de la auditoría original, la resolución
definitiva de ambas issues quedaba sujeta a la revisión
del PR, su integración y la validación final del Tester QA.

#### Actualización posterior a la auditoría

- PR #143 integrado mediante el commit `b26800d`.
- Issues #139 y #140 cerradas administrativamente.
- Ambas issues ubicadas en Done en GitHub Projects.

La integración del PR #143 fue verificada mediante
el historial de Git.

El cierre administrativo no sustituye el retest
definitivo del Tester QA, cuya ejecución posterior
no fue acreditada durante esta revisión retrospectiva.

**Trazabilidad:**

- [PR #143](https://github.com/dantebiondi666-prog/tienda-online/pull/143).
- [Issue #139](https://github.com/dantebiondi666-prog/tienda-online/issues/139).
- [Issue #140](https://github.com/dantebiondi666-prog/tienda-online/issues/140).

## Resultado Final

**TC14: satisfactorio en el entorno de ejecución documentado.**

Performance (97), Accessibility (100), Best Practices (100)
y SEO (100) cumplen el umbral mínimo de 95.

Las 167 pruebas automatizadas se ejecutaron sin fallos
y se mantuvieron los porcentajes de cobertura existentes.

No se detectaron regresiones en las validaciones
automatizadas ni funcionales realizadas.