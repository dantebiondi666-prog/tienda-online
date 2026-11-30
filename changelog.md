# Changelog

Este archivo se actualiza con cada Pull Request para registrar avances y correcciones.

---

## [Unreleased]

Las contribuciones y correcciones del Segundo Parcial
pendientes de publicación definitiva se documentan
en la sección siguiente.

## [Segundo Parcial]

### Added

- [feature/coord-devops-segundo-parcial] feat(devops): coordinacion y documentacion del segundo parcial
  PR: [#138](https://github.com/dantebiondi666-prog/tienda-online/pull/138) - @juanmartinbritos7-cmd (Coordinador / DevOps).
  Responsable: @juanmartinbritos7-cmd (Coordinador / DevOps).
  Issue: [#133](https://github.com/dantebiondi666-prog/tienda-online/issues/133).

  Contribuciones realizadas:
  - Publicación de la Release v1.2-cuarta-entrega.
  - Backport de la AO4 hacia develop mediante el PR [#132](https://github.com/dantebiondi666-prog/tienda-online/pull/132).
  - Elaboración del SPEC inicial del Coordinador.
  - Organización y seguimiento de tareas mediante GitHub Projects.
  - Actualización del README con los objetivos, tecnologías, arquitectura prevista y roles del Segundo Parcial.
  - Revisión técnica asistida por ChatGPT del PR [#137](https://github.com/dantebiondi666-prog/tienda-online/pull/137).
  - Revisión técnica asistida por ChatGPT del PR [#136](https://github.com/dantebiondi666-prog/tienda-online/pull/136).
  - Publicación de cuatro observaciones técnicas mediante comentarios inline.
  - Detección de 37 fallos en las pruebas del PR #137.
  - Identificación de conflictos de integración entre Fetch y AOS.
  - Revalidación del PR #137: 167 tests, 0 failures y 98,21% de cobertura general de líneas.
  - Verificación de la resolución de RC01 y RC02 del PR #137.
  - LGTM y Approve del PR #137.
  - Documentación de siete instancias de Code Review asistidas por IA sobre tres PR distintos de compañeros (#137, #136 y #144), incluyendo revisiones iniciales y revalidaciones.
  - Revalidación del PR #136 mediante Node.js y JSDOM.
  - Aceptación técnica de RC01 del PR #136.
  - Verificación de Lighthouse baseline y post-fetch.
  - Merge del PR #137 de Fetch hacia develop (d1fd091).
  - Revalidación definitiva de RC02 del PR #136.
  - Validación de Fetch y AOS: 167 specs, 0 failures y 95,41% de cobertura general de líneas.
  - LGTM y Approve del PR #136.
  - Merge del PR #136 de AOS hacia develop (3d41731).
  - Actualización de la rama del Coordinador desde develop.
  - Resolución del conflicto de changelog.md, conservando las contribuciones de los integrantes.
  - Coordinación y resolución de las issues #139 y #140 de Lighthouse.
  - Integración del PR #143 en la rama del Coordinador, con aprobación de Dante.
  - Auditoría Lighthouse local: Performance 97, Accessibility 100, Best Practices 100 y SEO 100.
  - Revisión preliminar del testing avanzado del Tester QA.
  - Simulación de integración mediante git merge-tree y worktree independiente.
  - Validación de 230 specs, 0 failures.
  - Cobertura general de líneas del 98,35%.
  - Cobertura del 100% en apiService.js y animaciones.js.
  - Identificación de observaciones pendientes para la revisión definitiva del Tester QA.
  - Revisión y revalidación del PR #144 del Tester QA.
  - Resolución y aceptación de los seis Request Changes.
  - Siete instancias de Code Review asistidas por IA sobre tres PR distintos.
  - Integración del testing avanzado: 235 specs, 0 failures.
  - Cobertura general de líneas del 98,91%.
  - Lighthouse de integración local: 98/100/100/100.

  Documentación: [SPEC Coordinador / DevOps](docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md).
- [feature/dev-libreria-externa-aos] [Segundo Parcial] Desarrollador JS Librerías Externas: integrar AOS por CDN con wrapper en catálogo y carrito
  PR: [#136](https://github.com/dantebiondi666-prog/tienda-online/pull/136) - @LucasFUces (Desarrollador JS Librerías Externas)
  Issue:
  [#134](https://github.com/dantebiondi666-prog/tienda-online/issues/134)
- [feature/dev-async-fetch-api] [Segundo Parcial] Desarrollador JS Asíncrono: implementar carga del catálogo mediante Fetch
  PR: [#137](https://github.com/dantebiondi666-prog/tienda-online/pull/137) - @dantebiondi666-prog (Desarrollador JS Asíncrono - Fetch & APIs)
  Issue:
  [#135](https://github.com/dantebiondi666-prog/tienda-online/issues/135)
- [feature/tester-qa-js-testing-suite] [Segundo Parcial] Tester QA/JS: suite de testing en Jasmine y auditorías Lighthouse
  PR: [#144](https://github.com/dantebiondi666-prog/tienda-online/pull/144) - @Zikoloogo (Tester QA/JS)
  Issue:
  [#141](https://github.com/dantebiondi666-prog/tienda-online/issues/141)

  Hallazgos de las auditorías Lighthouse (TC11 a TC13):
  - [#139](https://github.com/dantebiondi666-prog/tienda-online/issues/139) - Performance: recursos que bloquean el renderizado.
  - [#140](https://github.com/dantebiondi666-prog/tienda-online/issues/140) - SEO: falta meta description.

### Fixed

- [fix/rc2-code-review] RC2 - Revisiones retrospectivas asistidas por IA de los PR de corrección.
  - Autor: Juan Martin Britos.
  - Rol: Coordinador/DevOps.
  - PR: [#164](https://github.com/dantebiondi666-prog/tienda-online/pull/164).
  - Issue: [#148](https://github.com/dantebiondi666-prog/tienda-online/issues/148).
  - Revisión docente: [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).
  - Se documentó la autorización excepcional del docente del 29/11/2026.
  - Se realizaron ocho revisiones retrospectivas asistidas por IA sobre los PR #147, #150, #152, #154, #156, #158, #160 y #163.
  - Se documentaron los prompts, hallazgos, archivos, líneas, severidades, sugerencias y decisiones finales.
  - Se identificaron once hallazgos y observaciones: uno de severidad media, ocho de severidad baja y dos informativos.
  - Se corrigieron diez hallazgos y se documentó explícitamente una limitación de reproducibilidad de Lighthouse.
  - Se fortalecieron las pruebas automatizadas correspondientes a los talles disponibles en el modal de productos.
  - Se actualizaron README.md, changelog.md, los SPEC del Coordinador/DevOps y Tester QA, el índice general de testing y el TC14.
  - Se conservaron las siete instancias originales de revisión asistida por IA sobre tres PR distintos de compañeros.
  - Se diferenciaron las revisiones originales, complementarias y retrospectivas.
  - Se incorporó un resumen consolidado de los hallazgos y sus resoluciones.
  - Documentación: [Anexo RC2](docs/03-specs/segundo-parcial/anexo-rc2-code-review.md).
  - Evidencia: [Autorización docente](docs/04-testing/capturas/rc2-code-review/rc2-autorizacion-docente.png).
  - Validación automatizada final: 236 pruebas, 0 fallos.
  - Cobertura final: 98,91% de sentencias, 97,35% de ramas, 100% de funciones y 98,91% de líneas.
  - No se detectaron regresiones en las pruebas ejecutadas ni disminuciones en la cobertura.
  - Evidencias finales:
    - [Pruebas automatizadas](docs/04-testing/capturas/rc2-code-review/rc2-tests-final.png).
    - [Cobertura final](docs/04-testing/capturas/rc2-code-review/rc2-cobertura-final.png).
    - Revisión asistida por IA del PR #164 completada.
  - Tres hallazgos adicionales corregidos y revalidados.
  - Decisión técnica sugerida por la IA: LGTM - Approve.
  - PR #164 integrado en release/segundo-parcial mediante el commit `03e5a80`.
  - Issue #148 cerrada y trasladada a Done.
  - Estado: RC2 integrada y cerrada.
  - Pendiente: aprobación docente definitiva y operaciones de cierre del Segundo Parcial.

- [fix/rc9-changelog-title] RC9 - Incorporación del título del Segundo Parcial en changelog.md.
  - Autor: Juan Martin Britos.
  - Rol: Coordinador/DevOps.
  - PR: [#163](https://github.com/dantebiondi666-prog/tienda-online/pull/163).
  - Issue: [#161](https://github.com/dantebiondi666-prog/tienda-online/issues/161).
  - Revisión docente: [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).
  - Se incorporó un encabezado específico para el Segundo Parcial.
  - Se conservaron todas las contribuciones y correcciones existentes.
  - Se mantuvo la estructura histórica del changelog.

- [fix/rc8-lighthouse] RC8 - Formalización de la auditoría Lighthouse post-correcciones como Test Case 14.
  - Autor: Juan Martin Britos.
  - Rol: Coordinador/DevOps.
  - PR: [#160](https://github.com/dantebiondi666-prog/tienda-online/pull/160).
  - Issue: [#159](https://github.com/dantebiondi666-prog/tienda-online/issues/159).
  - Revisión docente: [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).
  - Se formalizó la auditoría Lighthouse post-correcciones como Test Case 14.
  - Se adaptó el documento a la estructura de los Test Cases existentes.
  - Se incorporó la comparación de resultados entre TC11, TC12, TC13 y TC14.
  - Se actualizaron el índice general de testing, README.md, changelog.md y los SPEC del Coordinador/DevOps y Tester QA.
  - Se conservaron los Test Cases originales del Tester QA y sus evidencias.
  - Resultados del TC14: Performance 97, Accessibility 100, Best Practices 100 y SEO 100.
  - Las cuatro categorías cumplen el umbral mínimo de 95.
  - Se conservaron los resultados históricos de las pruebas automatizadas y la cobertura de cada ejecución.
  - Se documentaron las limitaciones relacionadas con las diferencias entre los entornos de ejecución.
  - Evidencia: [TC14 — Lighthouse post-correcciones](docs/04-testing/test-case-14-lighthouse-post-correcciones.md).
  - La validación definitiva de las issues #139 y #140 permanece sujeta al retest del Tester QA.

- [fix/rc7-issues-kanban] RC7 - Actualización de issues pendientes y tablero Kanban.
  - Autor: Juan Martin Britos.
  - Rol: Coordinador/DevOps.
  - PR: [#158](https://github.com/dantebiondi666-prog/tienda-online/pull/158).
  - Issue: [#157](https://github.com/dantebiondi666-prog/tienda-online/issues/157).
  - Revisión docente: [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).
  - Se actualizaron los checkboxes de la issue #133 y se documentaron las tareas realizadas y pendientes.
  - Se cerraron las issues #139 y #140, vinculando las correcciones implementadas mediante el PR #143.
  - Se verificó que las issues correspondientes a las correcciones integradas se encuentren en Done.
  - Se verificó la actualización de los estados del tablero Kanban.
  - Al momento de obtener la evidencia del 29/11/2026, las issues #133, #157 y #148 se encontraban en In progress, respetando el límite de tres tareas simultáneas.
  - En esa misma verificación, las issues #139 y #140 se encontraban cerradas y ubicadas en Done.
  - Posteriormente, el PR #158 fue integrado y la issue #157 fue cerrada y trasladada a Done.
  - Evidencias:
    - [Issue #133 - Tareas](docs/04-testing/capturas/rc7-issues-kanban/rc7-issue-133.png).
    - [Issue #133 - Comentario](docs/04-testing/capturas/rc7-issues-kanban/rc7-issue-133-comentario.png).
    - [Issue #139 - Performance](docs/04-testing/capturas/rc7-issues-kanban/rc7-issue-139.png).
    - [Issue #140 - SEO](docs/04-testing/capturas/rc7-issues-kanban/rc7-issue-140.png).
    - [Tablero Kanban actualizado](docs/04-testing/capturas/rc7-issues-kanban/rc7-kanban.png).
  - Tablero: [GitHub Projects](https://github.com/users/dantebiondi666-prog/projects/3/views/1).

- [fix/rc6-cantidad-reviews] RC6 - Unificación de la cantidad de revisiones asistidas por IA.
  - Autor: Juan Martin Britos.
  - Rol: Coordinador/DevOps.
  - PR: [#156](https://github.com/dantebiondi666-prog/tienda-online/pull/156).
  - Issue: [#155](https://github.com/dantebiondi666-prog/tienda-online/issues/155).
  - Revisión docente: [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).
  - Se verificaron las instancias de revisión documentadas en el SPEC del Coordinador/DevOps.
  - Se unificó la cantidad declarada en siete instancias de Code Review asistidas por IA sobre tres PR distintos de compañeros (#137, #136 y #144).
  - Se diferenció la cantidad de instancias de revisión de la cantidad de PR independientes revisados.
  - Se actualizó README.md para aclarar que la revisión complementaria del PR #138 no cuenta para el mínimo exigido.
  - Al momento de integrar la RC6, la cuarta revisión de un PR ajeno permanecía pendiente de resolución mediante la RC2.
  - Posteriormente, el 29/11/2026, el docente autorizó una modalidad excepcional basada en revisiones retrospectivas asistidas por IA de los PR de corrección.
  - Las ocho revisiones retrospectivas se documentaron de forma independiente en el [Anexo RC2](docs/03-specs/segundo-parcial/anexo-rc2-code-review.md).

- [fix/rc5-talles-modal] RC5 - Corrección de los talles disponibles en el modal de productos.
  - Autor: Juan Martin Britos.
  - Rol: Coordinador/DevOps.
  - PR: [#154](https://github.com/dantebiondi666-prog/tienda-online/pull/154).
  - Issue: [#153](https://github.com/dantebiondi666-prog/tienda-online/issues/153).
  - Revisión docente: [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).
  - Se reemplazó `catalogo.obtenerOpcionesFiltro("talle")` por `producto.talles` en `js/script.js`.
  - Se actualizaron las pruebas automatizadas en `js/test/script.spec.js`, conservando la validación de talles incorrectos.
  - Se verificaron los talles disponibles de Remera (S/M/L), Pantalón (38/40/42) y Campera (M/L/XL).
  - Resultado: 236 pruebas automatizadas, 0 fallos.
  - Cobertura: 98,91% de sentencias, 97,35% de ramas, 100% de funciones y 98,91% de líneas.
  - Evidencias:
    - [Pruebas automatizadas](docs/04-testing/capturas/rc5-talles-modal/rc5-tests-236-specs.png).
    - [Cobertura](docs/04-testing/capturas/rc5-talles-modal/rc5-cobertura.png).
    - [Remera](docs/04-testing/capturas/rc5-talles-modal/rc5-remera.png).
    - [Pantalón](docs/04-testing/capturas/rc5-talles-modal/rc5-pantalon.png).
    - [Campera](docs/04-testing/capturas/rc5-talles-modal/rc5-campera.png).

- [fix/rc4-titulo-pr143] RC4 - Corrección del título del PR #143 en changelog.md.
  - Autor: Juan Martin Britos.
  - Rol: Coordinador/DevOps.
  - PR: [#152](https://github.com/dantebiondi666-prog/tienda-online/pull/152).
  - Issue: [#151](https://github.com/dantebiondi666-prog/tienda-online/issues/151).
  - Revisión docente: [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).
  - Se reemplazó el título anterior por el título exacto del PR #143: `fix(lighthouse): optimizar Performance, SEO y Best Practices`.
  - Se conservaron la rama, el autor, el rol y las issues asociadas al PR original.

- [fix/rc3-titulo-pr138] RC3 - Corrección del título del PR #138 en changelog.md.
  - Autor: Juan Martin Britos.
  - Rol: Coordinador/DevOps.
  - PR: [#150](https://github.com/dantebiondi666-prog/tienda-online/pull/150).
  - Issue: [#149](https://github.com/dantebiondi666-prog/tienda-online/issues/149).
  - Revisión docente: [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).
  - Se reemplazó el título anterior por el título exacto del PR #138: `feat(devops): coordinacion y documentacion del segundo parcial`.
  - Se conservaron la rama, el autor, el rol y la issue asociados al PR original.

- [fix/rc1-readme] RC1 - Actualización del estado de la entrega del Segundo Parcial en README.md.
  - Autor: Juan Martin Britos.
  - Rol: Coordinador/DevOps.
  - PR: [#147](https://github.com/dantebiondi666-prog/tienda-online/pull/147).
  - Issue: [#146](https://github.com/dantebiondi666-prog/tienda-online/issues/146).
  - Revisión docente: [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).
  - Se actualizó el estado del PR #138, el PR de entrega #145, GitHub Pages y la entrega en Slack y campus.
  - Se identificaron las acciones pendientes de aprobación docente, merge a master, tag, release y backport final.

- [feature/dev-async-fetch-api] [Segundo Parcial] Corregir RC01 y RC02: simular Fetch y esperar la carga del catálogo en los tests existentes; agregar pruebas del servicio API e incluir `js/api/*.js` en la cobertura de c8.
  PR: [#137](https://github.com/dantebiondi666-prog/tienda-online/pull/137) - @dantebiondi666-prog (Desarrollador JS Asíncrono - Fetch & APIs)
  Issue: [#135](https://github.com/dantebiondi666-prog/tienda-online/issues/135)
  Revisión: [RC01](https://github.com/dantebiondi666-prog/tienda-online/pull/137#discussion_r4713873747) y [RC02](https://github.com/dantebiondi666-prog/tienda-online/pull/137#discussion_r4713883086).
  
- [fix/lighthouse-performance-seo] fix(lighthouse): optimizar Performance, SEO y Best Practices
  PR: [#143](https://github.com/dantebiondi666-prog/tienda-online/pull/143) - @juanmartinbritos7-cmd (Coordinador / DevOps).
  Responsable: @juanmartinbritos7-cmd (Coordinador / DevOps).
  Issues:
  - [#139](https://github.com/dantebiondi666-prog/tienda-online/issues/139)
  - [#140](https://github.com/dantebiondi666-prog/tienda-online/issues/140)

  Correcciones implementadas:
  - Optimización de Google Fonts mediante preconnect.
  - Eliminación de @import en css/styles.css.
  - Incorporación del atributo defer en Bootstrap.
  - Incorporación de meta description.
  - Declaración de favicon para evitar el error 404.

  Resultados de Lighthouse:
  - Performance: 97.
  - Accessibility: 100.
  - Best Practices: 100.
  - SEO: 100.

  Validación automatizada:
  - 167 specs, 0 failures.
  - Cobertura de líneas: 95,41%.
  - Cobertura de ramas: 94,16%.
  - Cobertura de funciones: 97,91%.

  Evidencia: [TC14 — Lighthouse post-correcciones](docs/04-testing/test-case-14-lighthouse-post-correcciones.md).

## [Release Actividad Obligatoria N°4] - 2026-11-22

### Added

- [feature/dev-poo-logica-negocio] [AO4] Desarrollador JavaScript POO: implementar lógica de negocio orientada a objetos
  PR: [#102](https://github.com/dantebiondi666-prog/tienda-online/pull/102) - @juanmartinbritos7-cmd (Desarrollador JavaScript POO)
  Issue:
  [#101](https://github.com/dantebiondi666-prog/tienda-online/issues/101)


- [feature/tester-qa-specs] [AO4] Tester QA: testing de las clases del dominio y documentación de testing
  PR: [#105](https://github.com/dantebiondi666-prog/tienda-online/pull/105) - @LucasFUces (Tester QA)
    Issues:
  [#100](https://github.com/dantebiondi666-prog/tienda-online/issues/100)

  Faltantes de cobertura y casos límite identificados (RC31):
  - [#114](https://github.com/dantebiondi666-prog/tienda-online/issues/114) - Apertura y cierre del modal de productos.
  - [#115](https://github.com/dantebiondi666-prog/tienda-online/issues/115) - Eliminación del filtro persistido.
  - [#116](https://github.com/dantebiondi666-prog/tienda-online/issues/116) - Restauración del filtro persistido.
  - [#117](https://github.com/dantebiondi666-prog/tienda-online/issues/117) - Productos sin imagen configurada.
  - [#118](https://github.com/dantebiondi666-prog/tienda-online/issues/118) - Selección de productos inexistentes.
  - [#119](https://github.com/dantebiondi666-prog/tienda-online/issues/119) - Validaciones del formulario del modal.
  - [#120](https://github.com/dantebiondi666-prog/tienda-online/issues/120) - Eventos del carrito sin controles válidos.
  - [#121](https://github.com/dantebiondi666-prog/tienda-online/issues/121) - Navegación por teclado dentro del modal.
  - [#122](https://github.com/dantebiondi666-prog/tienda-online/issues/122) - Tratamiento de excepciones del controlador.
  - [#123](https://github.com/dantebiondi666-prog/tienda-online/issues/123) - Fallos en el registro de errores de StorageUtil.
  - [#124](https://github.com/dantebiondi666-prog/tienda-online/issues/124) - Valores no serializables en JSON.

- [feature/dev-eventos-dom] [AO4] Desarrollador JS Eventos + DOM: implementar interfaz interactiva
  PR: [#107](https://github.com/dantebiondi666-prog/tienda-online/pull/107) - @dantebiondi666-prog (Desarrollador JS Eventos + DOM)
  Issues:
  [#106](https://github.com/dantebiondi666-prog/tienda-online/issues/106)
  [#94](https://github.com/dantebiondi666-prog/tienda-online/issues/94)
  [#95](https://github.com/dantebiondi666-prog/tienda-online/issues/95)
- [feature/dev-storage] [AO4] Desarrollador JS Storage: capa de abstracción en js/utils/storage.js
  PR: [#109](https://github.com/dantebiondi666-prog/tienda-online/pull/109) - @Zikoloogo (Desarrollador JavaScript Local y Session Storage)
  Issue:
  [#108](https://github.com/dantebiondi666-prog/tienda-online/issues/108)
- [feature/coord-devops-cuarta-entrega] [AO4] Coordinador / DevOps: coordinación y documentación de la cuarta entrega
  PR: [#104](https://github.com/dantebiondi666-prog/tienda-online/pull/104) - @LucasFUces (Coordinador / DevOps)
  Issue:
  [#99](https://github.com/dantebiondi666-prog/tienda-online/issues/99)

### Fixed

- [fix/rc51-ao4] docs(AO4): resolver RC51 y actualizar evidencias de testing
  PR: [#131](https://github.com/dantebiondi666-prog/tienda-online/pull/131) - @dantebiondi666-prog (Desarrollador JS Eventos + DOM)

- [fix/rc45-49-ao4] test(AO4): resolver RC45-RC49 y completar cobertura solicitada
  PR: [#130](https://github.com/dantebiondi666-prog/tienda-online/pull/130) - @dantebiondi666-prog (Desarrollador JS Eventos + DOM)

- [fix/rc33-rc44-ao4] [AO4] Correcciones de seguimiento RC33 y RC35–RC44
  PR: [#129](https://github.com/dantebiondi666-prog/tienda-online/pull/129) - @dantebiondi666-prog (Desarrollador JS Eventos + DOM)

- [fix/rc16-rc19-logica-dominio] fix(AO4): resolver RC16-RC23 y documentar RC28-RC31
  PR: [#127](https://github.com/dantebiondi666-prog/tienda-online/pull/127) - @juanmartinbritos7-cmd (Desarrollador JavaScript POO)
  Issues:
  [#113](https://github.com/dantebiondi666-prog/tienda-online/issues/113),
  [#114](https://github.com/dantebiondi666-prog/tienda-online/issues/114),
  [#115](https://github.com/dantebiondi666-prog/tienda-online/issues/115),
  [#116](https://github.com/dantebiondi666-prog/tienda-online/issues/116),
  [#117](https://github.com/dantebiondi666-prog/tienda-online/issues/117),
  [#118](https://github.com/dantebiondi666-prog/tienda-online/issues/118),
  [#119](https://github.com/dantebiondi666-prog/tienda-online/issues/119),
  [#120](https://github.com/dantebiondi666-prog/tienda-online/issues/120),
  [#121](https://github.com/dantebiondi666-prog/tienda-online/issues/121),
  [#122](https://github.com/dantebiondi666-prog/tienda-online/issues/122),
  [#123](https://github.com/dantebiondi666-prog/tienda-online/issues/123) y
  [#124](https://github.com/dantebiondi666-prog/tienda-online/issues/124)

- [fix/rc1-15-testing-ao4] [AO4] Correcciones de testing RC1–RC15
  PR: [#128](https://github.com/dantebiondi666-prog/tienda-online/pull/128) - @dantebiondi666-prog (Desarrollador JS Eventos + DOM)

- [fix/producto-eliminar-normalizar-texto] [Fix AO4] Eliminar función normalizarTexto sin uso en Producto.js
  PR: [#111](https://github.com/dantebiondi666-prog/tienda-online/pull/111) - [**@juanmartinbritos7-cmd**](https://github.com/juanmartinbritos7-cmd) (Desarrollador JavaScript POO)
  Issue:
  [#103](https://github.com/dantebiondi666-prog/tienda-online/issues/103)
- [backport/release-tercera-entrega] [Backport] Backport de release/tercera-entrega hacia develop
  PR: [#98](https://github.com/dantebiondi666-prog/tienda-online/pull/98) - @LucasFUces (Coordinador / DevOps)



## [Release Actividad Obligatoria N.º 3] - 2026-11-02

### Added

- [feature/coord-devops-tercera-entrega-2] [AO3] Coordinador / DevOps: completar coordinación y documentación de tercera entrega.

  PR: [#92](https://github.com/dantebiondi666-prog/tienda-online/pull/92) - @dantebiondi666-prog (Coordinador / DevOps)

  Issue:
  [#84](https://github.com/dantebiondi666-prog/tienda-online/issues/84)

- [feature/tester-javascript-jasmine] test(qa): implementar suites Jasmine y evidencias Playwright AO3
  PR: [#91](https://github.com/dantebiondi666-prog/tienda-online/pull/91) - @juanmartinbritos7-cmd (Tester JavaScript / QA Engineer)
  Issues:
  [#88](https://github.com/dantebiondi666-prog/tienda-online/issues/88)

- [feature/dev-javascript-logica-negocio] [AO3][Desarrollador JavaScript] Lógica de negocio en js/script.js
  PR: [#90](https://github.com/dantebiondi666-prog/tienda-online/pull/90) - @Zikoloogo (Desarrollador JavaScript)
  Issues:
  [#89](https://github.com/dantebiondi666-prog/tienda-online/issues/89)

- [feature/coord-devops-tercera-entrega] [AO3] Coordinador / DevOps: definir base y coordinación de tercera entrega.
  PR: [#85](https://github.com/dantebiondi666-prog/tienda-online/pull/85) - @dantebiondi666-prog (Coordinador / DevOps)

  Issue:
  [#84](https://github.com/dantebiondi666-prog/tienda-online/issues/84)

- [feature/arq-diagramas-actividades] Feature/arq diagramas actividades
  PR: [#87](https://github.com/dantebiondi666-prog/tienda-online/pull/87) - @LucasFUces (Arquitecto de Diagramas de Actividades)
  Issues:
  [#86](https://github.com/dantebiondi666-prog/tienda-online/issues/86)

### Fixed

- [fix/rc-changelog-ao3] [Fix RC1-RC3] Corregir títulos de trazabilidad en changelog
  PR: [#96](https://github.com/dantebiondi666-prog/tienda-online/pull/96) - @LucasFUces (Coordinador / DevOps)
- [fix/rc-testing-integracion-cobertura] [Fix RC4-RC8] Pruebas de integración y cobertura formal en AO3
  PR: [#97](https://github.com/dantebiondi666-prog/tienda-online/pull/97) - @LucasFUces (Coordinador / DevOps)

## [Release Primer Parcial] - 2026-10-07

### Added

- [feature/coord-devops-update-figma-and-readme] [Primer Parcial] Coordinador/DevOps: mockup Bootstrap, README y plan.md.
  PR: [#56](https://github.com/dantebiondi666-prog/tienda-online/pull/56) - @Zikoloogo (Coordinador / DevOps)
  Issues:
  [#54](https://github.com/dantebiondi666-prog/tienda-online/issues/54)

- [feature/dev-frontend-bootstrap-migration] feat(frontend): integrar Bootstrap y grilla responsive.
  PR: [#60](https://github.com/dantebiondi666-prog/tienda-online/pull/60) - @juanmartinbritos7-cmd (Desarrollador Frontend / Bootstrap)
  Issues:
  [#58](https://github.com/dantebiondi666-prog/tienda-online/issues/58)
  [#59](https://github.com/dantebiondi666-prog/tienda-online/issues/59)

- [feature/esp-componentes-bootstrap-add-components] [Primer Parcial] Especialista en Componentes Bootstrap: Carousel y Modal.
  PR: [#62](https://github.com/dantebiondi666-prog/tienda-online/pull/62) - @LucasFUces (Especialista en Componentes Bootstrap)
  Issues:
  [#61](https://github.com/dantebiondi666-prog/tienda-online/issues/61)
  [#64](https://github.com/dantebiondi666-prog/tienda-online/issues/64)

- [feature/dev-comp-html-avanzados-add-components] [Primer Parcial] Desarrollador HTML Avanzado: details, summary y datalist.
  PR: [#63](https://github.com/dantebiondi666-prog/tienda-online/pull/63) - @dantebiondi666-prog (Desarrollador de Componentes HTML Avanzados)
  Issues:
  [#57](https://github.com/dantebiondi666-prog/tienda-online/issues/57)

### Changed

### Fixed

- [backport/release-actividad-obligatoria-2] [Backport] Backport de release/actividad-obligatoria-2 hacia develop.
  PR: [#53](https://github.com/dantebiondi666-prog/tienda-online/pull/53) - @Zikoloogo (Coordinador / DevOps)
  Issues:
  [#52](https://github.com/dantebiondi666-prog/tienda-online/issues/52)

- [fix/spec-devops-primer-parcial] [Primer Parcial] DevOps: completar trazabilidad y documentación de entrega.
  PR: [#66](https://github.com/dantebiondi666-prog/tienda-online/pull/66) - @Zikoloogo (Coordinador / DevOps)

- [fix/issue-59-bootstrap-grid] [Fix RC5] Trazabilidad del Issue #59.
  PR: [#70](https://github.com/dantebiondi666-prog/tienda-online/pull/70) - @dantebiondi666-prog (Coordinador/Devops)

  Issue:
  [#59](https://github.com/dantebiondi666-prog/tienda-online/issues/59)

- [fix/issue-64-modal-talles] [Fix RC5] Trazabilidad del Issue #64.
PR: [#71](https://github.com/dantebiondi666-prog/tienda-online/pull/71) - @dantebiondi666-prog (Coordinador/Devops)

  Issue:
  [#64](https://github.com/dantebiondi666-prog/tienda-online/issues/64)

- [fix/rc9-cname-trazabilidad] [Fix RC9] Documentar ingresos directos de CNAME.
  PR: [#72](https://github.com/dantebiondi666-prog/tienda-online/pull/72) - @dantebiondi666-prog (Coordinador/Devops)

- [direct-release-commit] `Create CNAME` ingresó directamente a `release/primer-parcial` sin una PR `fix/*`.
  Commit: [c2d9afaa25f29c91f23908aa8e4c09d7a92890c0](https://github.com/dantebiondi666-prog/tienda-online/commit/c2d9afaa25f29c91f23908aa8e4c09d7a92890c0)
  Desvío histórico de GitFlow.

- [direct-release-commit] `Delete CNAME` ingresó directamente a `release/primer-parcial` sin una PR `fix/*`.
  Commit: [95d9f4ee5c141960b7dda6c7636c288dbb6c9c3a](https://github.com/dantebiondi666-prog/tienda-online/commit/95d9f4ee5c141960b7dda6c7636c288dbb6c9c3a)
  Desvío histórico de GitFlow.

- [fix/rc10-textarea-resize] [Fix RC10] Limitar redimensionamiento del textarea.
  PR: [#73](https://github.com/dantebiondi666-prog/tienda-online/pull/73) - @dantebiondi666-prog (Coordinador/Devops)

- [fix/rc11-mockup-modal] [Fix RC11] Representar visualmente el Modal Bootstrap en el mockup.
  PR: [#74](https://github.com/dantebiondi666-prog/tienda-online/pull/74) - @dantebiondi666-prog (Coordinador/Devops)

- [fix/rc12-layout-widths] [Fix RC12] Unificar anchos del layout responsive.
  PR: [#75](https://github.com/dantebiondi666-prog/tienda-online/pull/75) - @dantebiondi666-prog (Coordinador/Devops)

- [fix/rc13-carousel-images] [Fix RC13] Evitar recorte de imágenes del Carousel.
  PR: [#77](https://github.com/dantebiondi666-prog/tienda-online/pull/77) - @dantebiondi666-prog (Coordinador/Devops)

- [fix/rc14-carousel-controls] [Fix RC14] Evitar superposiciones en el Carousel.
  PR: [#78](https://github.com/dantebiondi666-prog/tienda-online/pull/78) - @dantebiondi666-prog (Coordinador/Devops)

- [fix/rc15-form-required] [Fix RC15] Agregar validación nativa al formulario de contacto.
  PR: [#79](https://github.com/dantebiondi666-prog/tienda-online/pull/79) - @dantebiondi666-prog (Coordinador/Devops)

- [fix/rc20-34-changelog-titles] [Fix RC20-RC34] Corregir títulos de trazabilidad en changelog
  PR: [#80](https://github.com/dantebiondi666-prog/tienda-online/pull/80) - @dantebiondi666-prog (Coordinador/Devops)

- [fix/rc16-testing-final] [Fix RC16] Actualizar testing final del Primer Parcial
  PR: [#81](https://github.com/dantebiondi666-prog/tienda-online/pull/81) - @dantebiondi666-prog (Coordinador/Devops)

- [fix/rc35-direct-commit-trazabilidad] [Fix RC35] Completar trazabilidad de commits directos de CNAME
  PR: [#82](https://github.com/dantebiondi666-prog/tienda-online/pull/82) - @dantebiondi666-prog (Coordinador/Devops)
---

## [Release Actividad Obligatoria N°2] - 2026-09-27

### Added
- [feature/coord-devops-update-figma-and-readme] docs: agregar sistema de diseño de Actividad N°2 (spec, mockup, README y plan)
PR: [#25](https://github.com/dantebiondi666-prog/tienda-online/pull/25) - @zikoloogo (Coordinador / DevOps)

  Issues:
  [#24](https://github.com/dantebiondi666-prog/tienda-online/issues/24)

- [feature/dev-frontend-css-add-styles]  [Actividad Obligatoria N°2] Frontend/CSS - estilos base y componentes - Se incorporaron los estilos base y componentes visuales de la tienda en `styles.css` y `components.css`. Se aplicó el diseño de Figma y se realizaron ajustes manuales de header, navegación, categorías y formulario.
PR: [#28](https://github.com/dantebiondi666-prog/tienda-online/pull/28) - @dantebiondi666-prog (Desarrollador Frontend)

  Issues:
  [#26](https://github.com/dantebiondi666-prog/tienda-online/issues/26)
  [#27](https://github.com/dantebiondi666-prog/tienda-online/issues/27)

- [feature/responsive-design-add-responsive-styles] [Actividad Obligatoria N°2] Responsive Design - Especialista en Responsive Design - Creación de `css/responsive.css` con diseño mobile-first (breakpoints en 600px y 1024px) para header, navegación, filtros, catálogo, guía de talles, formulario de contacto y footer. Se vinculó `responsive.css` en `index.html`. Sin overflow horizontal verificado en 390px, 820px y 1280px.
PR: [#29](https://github.com/dantebiondi666-prog/tienda-online/pull/29) - @LucasFUces (Especialista en Responsive Design)

Issues:
  [#32](https://github.com/dantebiondi666-prog/tienda-online/issues/32)

- [fix/tabla-talles-accesibilidad] Fix: corrige overflow de tabla de talles y accesibilidad de scroll (TC2 y TC4)
PR: [#33](https://github.com/dantebiondi666-prog/tienda-online/pull/33) - @LucasFUces (Especialista en Responsive Design)
Issues:
  [#48](https://github.com/dantebiondi666-prog/tienda-online/issues/48)

- [feature/doc-qa-tester-add-test-cases] **docs(qa): agregar test cases y documentación de QA** — Documentación y ejecución del proceso de QA de la Actividad Obligatoria N.º 2. Se realizaron 5 test cases con Playwright MCP para compatibilidad desktop, responsive design, performance, accesibilidad y HTML semántico/validación. Se documentaron Momento 1 y Momento 2, evidencias, Issues #30 y #31, retests y verificación final de las correcciones de TC2 y TC4.  
  PR: [#34](https://github.com/dantebiondi666-prog/tienda-online/pull/34) - @juanmartinbritos7-cmd (Documentador / QA Tester)

 Issues:
 [#30](https://github.com/dantebiondi666-prog/tienda-online/issues/30)
 [#31](https://github.com/dantebiondi666-prog/tienda-online/issues/31)
 [#36](https://github.com/dantebiondi666-prog/tienda-online/issues/36)
 [#37](https://github.com/dantebiondi666-prog/tienda-online/issues/37)
 [#38](https://github.com/dantebiondi666-prog/tienda-online/issues/38)
 [#42](https://github.com/dantebiondi666-prog/tienda-online/issues/42)
 [#43](https://github.com/dantebiondi666-prog/tienda-online/issues/43)
 [#44](https://github.com/dantebiondi666-prog/tienda-online/issues/44)

### Changed
### Fixed

- [feature/dev-frontend-css-add-styles]  Corrección de contraste WCAG AA detectada por QA.
PR: [#28](https://github.com/dantebiondi666-prog/tienda-online/pull/28) - @dantebiondi666-prog (Desarrollador Frontend)

  Issues:
  [#31](https://github.com/dantebiondi666-prog/tienda-online/issues/31)

  - [fix/actividad-obligatoria-2] Fix/actividad obligatoria 2 — Integra los ajustes finales de la tienda, las evidencias de QA y el cierre documental en la release.
PR: [#41](https://github.com/dantebiondi666-prog/tienda-online/pull/41) - @Zikoloogo (Coordinador / DevOps)

- [fix/test-case-issues] docs(qa): add issue traceability to test cases — Vincula TC1, TC3 y TC5 con sus issues y registra sus resultados y limitaciones de validación.
PR: [#45](https://github.com/dantebiondi666-prog/tienda-online/pull/45) - @Zikoloogo (Coordinador / DevOps)

- [fix/RC5] Update evidencia-integracion.md — Corrige los enlaces a las capturas de integración y agrega evidencia adicional.
PR: [#46](https://github.com/dantebiondi666-prog/tienda-online/pull/46) - @Zikoloogo (Coordinador / DevOps)

- [fix/changelog-fix] docs(changelog): record PRs 41, 45, and 46 — Agrega al changelog de la Actividad Obligatoria N.º 2 las entradas de las PR #41, #45 y #46.
PR: [#47](https://github.com/dantebiondi666-prog/tienda-online/pull/47) - @Zikoloogo (Coordinador / DevOps)

- [fix/changelog-tc4-fix] Update changelog and TC4 issue references — Corrige la trazabilidad de issues en el changelog y en la documentación de TC4.
PR: [#49](https://github.com/dantebiondi666-prog/tienda-online/pull/49) - @Zikoloogo (Coordinador / DevOps)

- [fix/RC21-RC22-changelog] docs(qa): actualización de changelog y referencias de issues de QA - Actualiza el changelog con la corrección de TC4, elimina la referencia obsoleta a retests.md y corrige el enlace al issue #37 en la documentación de TC4.
PR: [#50](https://github.com/dantebiondi666-prog/tienda-online/pull/50) - @Zikoloogo (Coordinador / DevOps)

- [fix/retest-gone] docs(qa): eliminar referencias redundantes de retests — Elimina referencias redundantes a retests y actualiza la documentación QA para reflejar la estructura actual de evidencias.
PR: [#51](https://github.com/dantebiondi666-prog/tienda-online/pull/51) - @Zikoloogo (Coordinador / DevOps)

- [backport/release-actividad-obligatoria-2] [Backport] Backport de release/actividad-obligatoria-2 hacia develop - Sincronización de develop con las correcciones de la Actividad N°2 aprobadas y mergeadas a master, como base del Primer Parcial.
PR: [#53](https://github.com/dantebiondi666-prog/tienda-online/pull/53) - @zikoloogo (Coordinador / DevOps)

  Issues:
  [#51](https://github.com/dantebiondi666-prog/tienda-online/issues/51)

---

## [Release Actividad Obligatoria N°1] - 2026-08-30

### Added
- [feature/ia-setup-sdd] Definición de la metodología Spec-Driven Development (SDD) para el proyecto: redacción de spec-ia.md, investigación y documentación de decisiones SDD en sdd-decisions.md, y creación del template spec-[rol].md para uso de todos los roles del equipo.
  
  PR: [#9](https://github.com/dantebiondi666-prog/tienda-online/pull/9) - @zikoloogo (Especialista en IA y Prompt Engineering)

  Issues:
  [#8](https://github.com/dantebiondi666-prog/tienda-online/issues/8)
  
- [feature/coordinador-setup-repo-and-pages] Estructura inicial del proyecto, creación de plan.md, changelog.md, templates para PR de release y feature, redacción de spec-devops.md y actualización de changelog.md.  
  PR: [#6](https://github.com/dantebiondi666-prog/tienda-online/pull/6) - @dantebiondi666-prog (Coordinador / DevOps)

  Issues:
  [#1](https://github.com/dantebiondi666-prog/tienda-online/issues/1)
  [#2](https://github.com/dantebiondi666-prog/tienda-online/issues/2) 
  [#3](https://github.com/dantebiondi666-prog/tienda-online/issues/3) 
  [#4](https://github.com/dantebiondi666-prog/tienda-online/issues/4) 
    [#5](https://github.com/dantebiondi666-prog/tienda-online/issues/5) 

- [feature/frontend-add-html-structure] Implementación de la estructura HTML5 inicial de la tienda online, basada en el mockup de Figma y en los requerimientos definidos en `plan.md`. Se incorporaron etiquetas semánticas, catálogo de productos, filtros, guía de talles, formulario de contacto y comentarios para futuras implementaciones de CSS y JavaScript.
  PR: [#12](https://github.com/dantebiondi666-prog/tienda-online/pull/12) - @juanmartinbritos7-cmd (Desarrollador Frontend)

  Issues:
  [#11](https://github.com/dantebiondi666-prog/tienda-online/issues/11)

- [feature/doc-ux-add-readme-and-mockup] Agrega README.md con carátula, objetivos, tecnologías y funcionalidades previstas; mockup inicial de la tienda en docs/01-mockup/actividad-obligatoria-1/diseño-inicial.png; especificación spec-ux.md con trazabilidad a plan.md.
  PR: [#7](https://github.com/dantebiondi666-prog/tienda-online/pull/7) - @LucasFUces (Documentador / UX)

  Issues:
  [#10](https://github.com/dantebiondi666-prog/tienda-online/issues/10)

- [feature/ia-add-prompts-1-to-5] Redacción de `docs/02-prompts/comparativa-modelos.md` con comparación entre Claude Sonnet 5 Medium y GitHub Copilot Agent. Documentación completa del uso de IA en `prompts.md` y en `prompts-1.md` a `prompts-5.md`, incluyendo modelo, método de prompting, prompt exacto, resultado esperado, resultado obtenido, correcciones manuales y archivo aplicado.  
  PR: [#15](https://github.com/dantebiondi666-prog/tienda-online/pull/15) - @Zikoloogo (Especialista en IA)

  Issues:
  [#13](https://github.com/dantebiondi666-prog/tienda-online/issues/13)
  [#14](https://github.com/dantebiondi666-prog/tienda-online/issues/14)


- [release/actividad-obligatoria-1] changelog update, emprolijamiento del proyecto borrando .gitkeeps pendientes.  
  PR: [#16](https://github.com/dantebiondi666-prog/tienda-online/pull/16) - @dantebiondi666-prog (Coordinador / DevOps)

### Fixed
- [fix/decisions-add-checklist] Actualice sdd-decisions.md, faltaban dos checklists por quedar marcados.
PR: [#17](https://github.com/dantebiondi666-prog/tienda-online/pull/17) - @zikoloogo (Coordinador / DevOps)
- [fix/add-prompt-de-README] Actualizamos README.md y spec-ux.md, agregamos el prompt usado para generar README.md.
PR: [#18](https://github.com/dantebiondi666-prog/tienda-online/pull/18) - @zikoloogo (Coordinador / DevOps)
- [fix/prompt-fixes] Se agregaron las imágenes de los prompts y se actualizaron los archivos prompts-3.md, prompts-4.md, sdd-decisions.md, spec-ux.md, changelog.md.
PR: [#19](https://github.com/dantebiondi666-prog/tienda-online/pull/19) - @zikoloogo (Coordinador / DevOps)
- [fix/more-changes] Se enlazaron las imagenes de los prompts y nos echamos para atras con algunos cambios.
PR: [#20](https://github.com/dantebiondi666-prog/tienda-online/pull/20) - @zikoloogo (Coordinador / DevOps)
- [fix/pascalcase-fix] Se corrigieron los nombres de los archivos de imagenes prompts de 1 al 5 y sus enlaces en prompts.md.
PR: [#21](https://github.com/dantebiondi666-prog/tienda-online/pull/21) - @zikoloogo (Coordinador / DevOps)
- [backport/release-actividad-obligatoria-1] Sincronización de develop con las correcciones de la Actividad N°1 aprobadas y mergeadas a master.
PR: [#23](https://github.com/dantebiondi666-prog/tienda-online/pull/23) - @zikoloogo (Coordinador / DevOps)

---

## Cómo usar este archivo

- Para cada PR, simplemente agregar una línea breve en la sección correspondiente a su cambio (Added, Changed, Fixed).  
- No es necesario escribir párrafos, sólo una frase corta + link a PR y responsable con rol.  
- Al hacer la entrega final, copiar todo lo que está en **[Unreleased]** a una nueva sección con la fecha y nombre de la entrega (release). 
- Mantener el orden y formato para facilitar el seguimiento.
