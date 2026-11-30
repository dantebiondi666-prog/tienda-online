# Anexo RC2 — Revisiones retrospectivas asistidas por IA

## Información general

- **Proyecto:** Tienda Online.
- **Materia:** Programación Web I.
- **Entrega:** Segundo Parcial.
- **Responsable:** Juan Martin Britos.
- **Rol:** Coordinador/DevOps.
- **Herramienta de IA:** ChatGPT.
- **Rama:** `fix/rc2-code-review`.
- **Issue:** [#148](https://github.com/dantebiondi666-prog/tienda-online/issues/148).
- **PR de resolución:** [#164](https://github.com/dantebiondi666-prog/tienda-online/pull/164).
- **Revisión docente:** [PR #145](https://github.com/dantebiondi666-prog/tienda-online/pull/145).

## 1. Autorización docente

El 29/11/2026, el docente autorizó excepcionalmente
la revisión asistida por IA de los Pull Requests
de corrección realizados contra la rama
`release/segundo-parcial`, incluyendo aquellos
que ya fueron integrados.

Esta modalidad reemplaza la cuarta revisión de
un PR ajeno solicitada originalmente en la RC2.

Las revisiones retrospectivas se documentan por separado
de las siete instancias de revisión asistida por IA
realizadas sobre los tres PR originales de compañeros.

**Evidencia de la autorización docente:**

![Autorización docente RC2](../../04-testing/capturas/rc2-code-review/rc2-autorizacion-docente.png)

## 2. Inventario de Pull Requests

| PR | Corrección | Commit de integración | Estado |
|---|---|---|---|
| #147 | RC1 - README | `a11b66a` | Revisado |
| #150 | RC3 - Título PR #138 | `cfbc1e0` | Revisado |
| #152 | RC4 - Título PR #143 | `921c0c0` | Revisado |
| #154 | RC5 - Talles del modal | `1e0d72d` | Revisado |
| #156 | RC6 - Cantidad de reviews | `ecc8f02` | Revisado |
| #158 | RC7 - Issues y Kanban | `91f5df5` | Revisado |
| #160 | RC8 - Lighthouse TC14 | `c640f58` | Revisado |
| #163 | RC9 - Título del changelog | `57994da` | Revisado |

## 3. Revisiones retrospectivas

### 3.1 PR #147 — RC1: Actualización del README

#### Información de la revisión

- **PR:** [#147](https://github.com/dantebiondi666-prog/tienda-online/pull/147).
- **Fecha:** 29/11/2026.
- **Herramienta:** ChatGPT.
- **Modalidad:** revisión retrospectiva.
- **Commit de integración:** `a11b66a`.
- **Archivos modificados:** 2.
- **Inserciones:** 16.
- **Eliminaciones:** 1.

#### Contexto proporcionado a la IA

Se proporcionó el diff original de integración
del PR #147 mediante los siguientes comandos:

```powershell
git --no-pager diff "a11b66a^1" a11b66a --stat
git --no-pager diff "a11b66a^1" a11b66a
```

Archivos analizados:

- `README.md`.
- `changelog.md`.

#### Prompt exacto utilizado

Actuá como revisor técnico de código del proyecto Tienda Online, correspondiente al Segundo Parcial de Programación Web I.

Realizá una revisión retrospectiva del PR #147, correspondiente a la RC1, utilizando el diff proporcionado.

Evaluá la consistencia de la documentación, la trazabilidad, los enlaces, el cumplimiento de la observación docente y los posibles errores introducidos.

Por cada hallazgo, indicá:

- Archivo.
- Número de línea.
- Descripción del problema.
- Severidad.
- Sugerencia de corrección.
- Justificación técnica.

No inventes hallazgos ni números de línea. Si no existe evidencia suficiente, indicá qué información adicional necesitás.

Proponé una decisión final sobre la revisión y diferenciá las correcciones necesarias de las mejoras opcionales.

#### Hallazgo H01 — Terminología incorrecta de la release

- **Archivo:** `changelog.md`.
- **Línea original:** 83, commit `a11b66a`.
- **Línea al momento de la corrección:** 181.
- **Severidad:** Baja.

**Problema identificado:**

Se identifica incorrectamente al PR #145 como una
release, cuando corresponde al Pull Request de entrega
del Segundo Parcial.

**Texto anterior:**

```markdown
Se actualizó el estado del PR #138, la release vigente #145, GitHub Pages y la entrega en Slack y campus.
```

**Sugerencia de la IA:**

Reemplazar la expresión "la release vigente #145"
por "el PR de entrega #145".

**Justificación técnica:**

Una release y un Pull Request representan elementos
diferentes de GitHub. La terminología correcta permite
mantener una trazabilidad documental precisa.

**Decisión:** aceptada.

**Corrección aplicada:**

```markdown
Se actualizó el estado del PR #138, el PR de entrega #145, GitHub Pages y la entrega en Slack y campus.
```

**Validación:**

- Se verificó la existencia del problema mediante `Select-String`.
- Se modificó únicamente la línea correspondiente.
- Se verificó la modificación mediante `git diff`.
- `git diff --check` no informó errores.

#### Hallazgo H02 — Referencia temporal ambigua

- **Archivo:** `README.md`.
- **Línea original:** 224, commit `a11b66a`.
- **Línea actual:** 224.
- **Severidad:** Informativa.

**Problema identificado:**

La expresión "Actualmente se están resolviendo las
Request Changes" puede quedar desactualizada a medida
que se integran las correcciones.

**Sugerencia de la IA:**

Actualizar el estado del README al finalizar todas
las correcciones o incorporar una fecha de referencia.

**Justificación técnica:**

Permite mantener actualizada la información sobre
el estado de la entrega.

**Decisión:** mejora diferida hasta finalizar la RC2.

**Justificación de la decisión:**

La RC2 continúa en ejecución. No corresponde declarar
anticipadamente que todas las correcciones fueron
resueltas.

#### Resultado de la revisión

| Severidad | Cantidad |
|---|---:|
| Alta | 0 |
| Media | 0 |
| Baja | 1 |
| Informativa | 1 |
| Total | 2 |

**Decisión inicial sugerida por la IA:** Request Changes.

**Resultado posterior a la corrección:** hallazgo H01
corregido y validado mediante Git. H02 permanece como
mejora documental diferida.

La revisión se realizó sobre el diff proporcionado.
No se verificó externamente la disponibilidad de los
enlaces ni se consultó el comentario docente original
de la RC1 durante esta revisión.

No se ejecutaron pruebas automatizadas nuevas, ya que
la corrección aplicada solamente modifica documentación.

La aceptación técnica definitiva de esta revisión
corresponde al responsable humano.

### 3.2 PR #150 — RC3: Corrección del título del PR #138

#### Información de la revisión

- **PR:** [#150](https://github.com/dantebiondi666-prog/tienda-online/pull/150).
- **Fecha:** 29/11/2026.
- **Herramienta:** ChatGPT.
- **Modalidad:** revisión retrospectiva.
- **Commit de integración:** `cfbc1e0`.
- **Archivos modificados:** 1.
- **Inserciones:** 10.
- **Eliminaciones:** 1.

#### Contexto proporcionado a la IA

Se proporcionó el diff original de integración
del PR #150 mediante los siguientes comandos:

```powershell
git --no-pager diff "cfbc1e0^1" cfbc1e0 --stat
git --no-pager diff "cfbc1e0^1" cfbc1e0
git --no-pager show -s --format="%B" 5dc64c3
```

Archivo analizado:

- `changelog.md`.

También se proporcionó el mensaje del commit de
integración del PR #138 para verificar la coincidencia
del título incorporado.

#### Prompt exacto utilizado

Actuá como revisor técnico de código del proyecto Tienda Online, correspondiente al Segundo Parcial de Programación Web I.

Realizá una revisión retrospectiva del PR #150, correspondiente a la RC3, utilizando el diff proporcionado.

Evaluá la corrección del título del PR #138 en changelog.md, la consistencia documental, la trazabilidad, los enlaces y los posibles errores introducidos.

Por cada hallazgo, indicá:

- Archivo.
- Número de línea.
- Descripción del problema.
- Severidad.
- Sugerencia de corrección.
- Justificación técnica.

No inventes hallazgos ni números de línea. Si no existe evidencia suficiente, indicá qué información adicional necesitás.

Proponé una decisión final sobre la revisión y diferenciá las correcciones necesarias de las mejoras opcionales.

#### Análisis de la modificación

- **Archivo:** `changelog.md`.
- **Línea original de la modificación:** 11.
- **Commit analizado:** `cfbc1e0`.

**Título anterior:**

```text
[Segundo Parcial] Coordinador / DevOps: gestión, coordinación, revisión técnica y documentación del proyecto.
```

**Título corregido:**

```text
feat(devops): coordinacion y documentacion del segundo parcial
```

El mensaje del commit de integración `5dc64c3`,
correspondiente al PR #138, contiene exactamente
el mismo título incorporado al changelog.

#### Verificaciones realizadas

Las líneas indicadas corresponden al archivo
en el commit de integración `cfbc1e0`.

| Archivo | Líneas | Verificación | Resultado |
|---|---|---|---|
| changelog.md | 11 | Correspondencia del título | Correcto |
| changelog.md | 12-14 | Conservación de autor, rol e issue | Correcto |
| changelog.md | 77-84 | Registro de la RC3 | Correcto |
| changelog.md | 80-82 | Referencias al PR #150, Issue #149 y PR #145 | Estructura correcta |

#### Hallazgos de la revisión

No se identificaron defectos que requieran
correcciones adicionales en el diff analizado.

La IA recomendó conservar el título exactamente
como figura en el mensaje del commit de integración,
sin introducir modificaciones ortográficas que
alteren su correspondencia.

#### Resultado de la revisión

| Severidad | Cantidad |
|---|---:|
| Alta | 0 |
| Media | 0 |
| Baja | 0 |
| Informativa | 0 |
| Total | 0 |

**Decisión sugerida por la IA:** LGTM - Approve.

**Correcciones necesarias:** ninguna.

**Mejoras opcionales:** ninguna identificada.

**Acción propuesta:** conservar la modificación
original del PR #150.

#### Limitaciones

La revisión se realizó sobre el diff proporcionado
y el mensaje del commit de integración del PR #138.

No se verificó independientemente el título del PR
en GitHub, la disponibilidad externa de los enlaces
ni el comentario docente original.

No se ejecutaron nuevas pruebas automatizadas,
debido al carácter exclusivamente documental
de la modificación analizada.

La aceptación técnica definitiva corresponde
al responsable humano.

### 3.3 PR #152 — RC4: Corrección del título del PR #143

#### Información de la revisión

- **PR:** [#152](https://github.com/dantebiondi666-prog/tienda-online/pull/152).
- **Fecha:** 29/11/2026.
- **Herramienta:** ChatGPT.
- **Modalidad:** revisión retrospectiva.
- **Commit de integración:** `921c0c0`.
- **Archivos modificados:** 1.
- **Inserciones:** 10.
- **Eliminaciones:** 1.

#### Contexto proporcionado a la IA

Se proporcionó el diff original de integración
del PR #152 mediante los siguientes comandos:

```powershell
git --no-pager diff "921c0c0^1" 921c0c0 --stat
git --no-pager diff "921c0c0^1" 921c0c0
git --no-pager log --all --merges --grep="Merge pull request #143" --format="%h%n%B"
```

Archivo analizado:

- `changelog.md`.

También se proporcionó el mensaje del commit de
integración del PR #143 para verificar la coincidencia
del título incorporado.

#### Prompt exacto utilizado

Actuá como revisor técnico de código del proyecto Tienda Online, correspondiente al Segundo Parcial de Programación Web I.

Realizá una revisión retrospectiva del PR #152, correspondiente a la RC4, utilizando el diff proporcionado.

Evaluá la corrección del título del PR #143 en changelog.md, la consistencia documental, la trazabilidad, los enlaces y los posibles errores introducidos.

Por cada hallazgo, indicá:

- Archivo.
- Número de línea.
- Descripción del problema.
- Severidad.
- Sugerencia de corrección.
- Justificación técnica.

No inventes hallazgos ni números de línea. Si no existe evidencia suficiente, indicá qué información adicional necesitás.

Proponé una decisión final sobre la revisión y diferenciá las correcciones necesarias de las mejoras opcionales.

#### Análisis de la modificación

- **Archivo:** `changelog.md`.
- **Línea original de la modificación:** 109.
- **Commit analizado:** `921c0c0`.

**Título anterior:**

```text
[Segundo Parcial] Correcciones de Performance, SEO y Best Practices.
```

**Título corregido:**

```text
fix(lighthouse): optimizar Performance, SEO y Best Practices
```

El mensaje del commit de integración `b26800d`,
correspondiente al PR #143, contiene exactamente
el mismo título incorporado al changelog.

#### Verificaciones realizadas

Las líneas indicadas corresponden al archivo
en el commit de integración `921c0c0`.

| Archivo | Líneas | Verificación | Resultado |
|---|---|---|---|
| changelog.md | 109 | Correspondencia del título | Correcto |
| changelog.md | 110-111 | Conservación del PR, autor y responsable | Correcto |
| changelog.md | 77-84 | Registro de la RC4 | Correcto |
| changelog.md | 80-82 | Referencias al PR #152, Issue #151 y PR #145 | Estructura correcta |

#### Hallazgos de la revisión

No se identificaron defectos que requieran
correcciones adicionales en el diff analizado.

La modificación conserva la rama original
`fix/lighthouse-performance-seo`, las referencias
visibles y la identificación del responsable.

La IA recomendó mantener el título incorporado,
ya que coincide con el mensaje del commit de
integración del PR #143.

#### Verificación complementaria en la rama actual

Se proporcionó una captura de Visual Studio Code
para verificar la conservación de la modificación.

| Elemento | Línea actual | Resultado |
|---|---|---|
| Título del PR #143 | 189 | Correcto |
| Referencia al PR #143 | 190 | Conservada |
| Responsable y rol | 191 | Conservados |
| Issue #139 | 193 | Conservada |
| Issue #140 | 194 | Conservada |

Se comprobó que el título corregido permanece
en el changelog actual y que se conservaron
las referencias a ambas issues.

#### Resultado de la revisión

| Severidad | Cantidad |
|---|---:|
| Alta | 0 |
| Media | 0 |
| Baja | 0 |
| Informativa | 0 |
| Total | 0 |

**Decisión sugerida por la IA:** LGTM - Approve.

**Correcciones necesarias:** ninguna.

**Mejoras opcionales:** ninguna identificada.

**Acción propuesta:** conservar la modificación
original del PR #152.

#### Limitaciones

La revisión se realizó sobre el diff proporcionado,
el mensaje del commit de integración del PR #143
y una captura del changelog actual.

No se verificó independientemente el título del PR
en GitHub, la disponibilidad externa de los enlaces
ni el comentario docente original.

No se ejecutaron nuevas pruebas automatizadas,
debido al carácter exclusivamente documental
de la modificación analizada.

La aceptación técnica definitiva corresponde
al responsable humano.

### 3.4 PR #154 — RC5: Talles disponibles en el modal

#### Información de la revisión

- **PR:** [#154](https://github.com/dantebiondi666-prog/tienda-online/pull/154).
- **Fecha:** 29/11/2026.
- **Herramienta:** ChatGPT.
- **Modalidad:** revisión retrospectiva.
- **Commit de integración:** `1e0d72d`.
- **Archivos modificados:** 8.
- **Inserciones:** 47.
- **Eliminaciones:** 4.

#### Contexto proporcionado a la IA

Se proporcionaron el diff original de integración,
el contexto de la implementación actual, las pruebas
del modal y el contenido del modelo Producto.

Comandos utilizados para la revisión inicial:

```powershell
git --no-pager diff "1e0d72d^1" 1e0d72d --stat
git --no-pager diff "1e0d72d^1" 1e0d72d -- "*.js" "*.md"
Select-String -Path js/script.js -Pattern "producto.talles" -Context 15,15
```

Archivos analizados:

- `js/script.js`.
- `js/test/script.spec.js`.
- `js/models/Producto.js`.
- `changelog.md`.

#### Prompt exacto utilizado

Actuá como revisor técnico de código del proyecto Tienda Online, correspondiente al Segundo Parcial de Programación Web I.

Realizá una revisión retrospectiva del PR #154, correspondiente a la RC5, utilizando el diff proporcionado y el contexto de la implementación actual.

Evaluá:

- La lógica de selección de talles del producto.
- El funcionamiento del modal de Bootstrap.
- La validación de talles incorrectos.
- La cobertura y calidad de las pruebas automatizadas.
- Los posibles casos límite y regresiones funcionales.
- La consistencia de la documentación y la trazabilidad.

Por cada hallazgo, indicá:

- Archivo.
- Número de línea.
- Descripción del problema.
- Severidad.
- Sugerencia de corrección.
- Justificación técnica.

No inventes hallazgos ni números de línea. Si no existe evidencia suficiente, indicá qué información adicional necesitás.

Proponé una decisión final sobre la revisión y diferenciá las correcciones necesarias de las mejoras opcionales.

#### Análisis de la implementación

- **Archivo:** `js/script.js`.
- **Línea:** 411.
- **Commit analizado:** `1e0d72d`.

Código anterior:

```javascript
for (const talle of catalogo.obtenerOpcionesFiltro("talle")) {
```

Código corregido:

```javascript
for (const talle of producto.talles) {
```

La modificación permite mostrar únicamente los talles
disponibles del producto seleccionado, evitando incluir
opciones correspondientes a otros productos del catálogo.

También se verificó la eliminación de las opciones
anteriores, el reinicio del formulario y la limpieza
de los mensajes de validación.

La implementación utiliza los eventos del modal de
Bootstrap para preparar su contenido, gestionar el foco
y restablecer el estado al cerrar el modal.

#### Hallazgo H03 — Inconsistencia en la indentación

- **Archivo:** `js/test/script.spec.js`.
- **Líneas originales:** 377-409.
- **Commit:** `1e0d72d`.
- **Severidad:** Baja.

**Problema identificado:**

Las dos pruebas incorporadas mediante la RC5 presentan
inconsistencias en su indentación respecto de las
demás pruebas de la suite.

**Sugerencia de la IA:**

Normalizar la indentación de los bloques `it()`,
sus instrucciones internas y sus cierres.

**Justificación técnica:**

Mantener un formato consistente facilita la lectura
y el mantenimiento de las pruebas automatizadas.

**Decisión:** aceptada.

**Corrección aplicada:**

Se normalizó el formato de ambas pruebas sin alterar
la lógica de validación del producto.

#### Hallazgo H04 — Comprobación incompleta de talles

- **Archivo:** `js/test/script.spec.js`.
- **Líneas originales:** 383-384.
- **Commit:** `1e0d72d`.
- **Severidad:** Baja.

**Problema identificado:**

La prueba verificaba únicamente la presencia del talle M
y la ausencia del talle XL.

Código anterior:

```javascript
expect(talles).toContain("M");
expect(talles).not.toContain("XL");
```

La prueba podía aprobar aunque faltaran incorrectamente
los talles S o L.

**Sugerencia de la IA:**

Comprobar todas las opciones disponibles del producto,
incluyendo la opción vacía inicial.

**Justificación técnica:**

La comparación completa permite detectar opciones
faltantes, adicionales o duplicadas.

**Decisión:** aceptada.

**Corrección aplicada:**

```javascript
expect(talles.sort()).toEqual(["", "L", "M", "S"]);
```

Se utiliza el ordenamiento del array local para evitar
que el resultado dependa del orden de presentación
de los talles.

Se conservaron las comprobaciones de los mensajes
de error y del botón de envío deshabilitado.

#### Verificación complementaria

Se revisó el modelo `js/models/Producto.js`.

Se comprobó que:

- Los talles se almacenan como cadenas válidas.
- No se permiten arrays de talles vacíos.
- Se eliminan espacios mediante `trim()`.
- El getter devuelve una copia del array.
- La comparación no distingue mayúsculas y minúsculas.
- Los talles numéricos representados como cadenas
  son compatibles con la validación.

También se comprobó la existencia de pruebas de
integración que utilizan los talles 38, 40 y 42
del producto Pantalón.

No se requirieron modificaciones adicionales en
`js/script.js` ni en `js/models/Producto.js`.

#### Validación automatizada

Comandos ejecutados:

```powershell
npm.cmd test
npm.cmd run cobertura
```

| Comando | Resultado | Seed | Tiempo |
|---|---|---|---|
| npm.cmd test | 236 specs, 0 failures | 64452 | 1,446 s |
| npm.cmd run cobertura | 236 specs, 0 failures | 42818 | 2,538 s |

#### Comparación de cobertura

| Indicador | Antes | Después |
|---|---:|---:|
| Sentencias | 98,91% | 98,91% |
| Ramas | 97,35% | 97,35% |
| Funciones | 100% | 100% |
| Líneas | 98,91% | 98,91% |

Las pruebas automatizadas se ejecutaron correctamente.

No se detectaron regresiones en las pruebas ejecutadas
ni disminuciones en la cobertura.

El modelo Producto mantuvo una cobertura del 100%
en todos sus indicadores.

#### Verificación de las modificaciones

Se revisó el diff de `js/test/script.spec.js` mediante:

```powershell
git --no-pager diff -- js/test/script.spec.js
git diff --check
```

Se comprobó la incorporación de la comparación
completa de talles y la conservación de las
validaciones anteriores.

#### Resultado de la revisión

| Severidad | Cantidad |
|---|---:|
| Alta | 0 |
| Media | 0 |
| Baja | 2 |
| Informativa | 0 |
| Total | 2 |

**Decisión inicial sugerida por la IA:** Request Changes.

**Hallazgos aceptados:** H03 y H04.

**Correcciones aplicadas:** normalización del formato
y fortalecimiento de las pruebas automatizadas.

**Decisión posterior recomendada:** LGTM - Approve.

**Mejoras opcionales:**

Evaluar la incorporación de pruebas específicas de
reapertura del modal y comparación completa de talles
de otros productos, si no existen pruebas equivalentes.

#### Limitaciones

La revisión se realizó sobre los diffs, fragmentos
de código y resultados de ejecución proporcionados.

No se realizó una nueva validación del modal en un
navegador real durante esta revisión retrospectiva.

La ejecución de Jasmine y cobertura corresponde
a las pruebas modificadas antes del ajuste final
de un espacio de indentación.

No se verificó externamente la disponibilidad de los
enlaces del changelog.

La aceptación técnica definitiva corresponde
al responsable humano.

### 3.5 PR #156 — RC6: Cantidad de revisiones asistidas por IA

#### Información de la revisión

- **PR:** [#156](https://github.com/dantebiondi666-prog/tienda-online/pull/156).
- **Fecha:** 29/11/2026.
- **Herramienta:** ChatGPT.
- **Modalidad:** revisión retrospectiva.
- **Commit de integración:** `ecc8f02`.
- **Archivos modificados:** 2.
- **Inserciones:** 14.
- **Eliminaciones:** 2.

#### Contexto proporcionado a la IA

Se proporcionó el diff original de integración
del PR #156 y las referencias actuales del README,
changelog y SPEC del Coordinador/DevOps.

Comandos utilizados:

```powershell
git --no-pager diff "ecc8f02^1" ecc8f02 --stat
git --no-pager diff "ecc8f02^1" ecc8f02
Select-String -Path README.md,changelog.md -Pattern "siete instancias|ocho instancias|cuarta revisión|tres PR distintos" -Context 2,3
Select-String -Path docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md -Pattern "siete instancias|ocho instancias|cuatro PR distintos" -Context 2,3
```

Archivos analizados:

- `README.md`.
- `changelog.md`.
- `docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md`.

También se proporcionaron fragmentos complementarios
del SPEC y los encabezados de las revisiones originales.

#### Prompt exacto utilizado

Actuá como revisor técnico de código del proyecto Tienda Online, correspondiente al Segundo Parcial de Programación Web I.

Realizá una revisión retrospectiva del PR #156, correspondiente a la RC6, utilizando el diff proporcionado y las referencias de la documentación actual.

Evaluá:

- La consistencia de la cantidad de revisiones asistidas por IA.
- La distinción entre instancias de revisión y Pull Requests distintos.
- La coherencia entre README.md, changelog.md y el SPEC del Coordinador/DevOps.
- La exclusión de las autorrevisiones del requisito original.
- La trazabilidad de las revisiones realizadas.
- Los posibles errores o contradicciones documentales.

Considerá por separado la autorización excepcional del docente del 29/11/2026 para resolver la RC2 mediante revisiones retrospectivas de los PR de corrección.

Por cada hallazgo, indicá:

- Archivo.
- Número de línea.
- Descripción del problema.
- Severidad.
- Sugerencia de corrección.
- Justificación técnica.

No inventes hallazgos ni números de línea. Si no existe evidencia suficiente, indicá qué información adicional necesitás.

Proponé una decisión final sobre la revisión y diferenciá las correcciones necesarias de las mejoras opcionales.

#### Análisis de la modificación

El PR #156 unificó las cantidades declaradas
en README.md y changelog.md.

Se verificó la siguiente clasificación:

| Concepto | Cantidad |
|---|---:|
| Instancias originales de revisión de PR ajenos | 7 |
| PR distintos de compañeros | 3 |
| Registro complementario del PR #138 | 1 |
| PR de corrección identificados para revisión retrospectiva | 8 |

Los tres PR originales corresponden a:

- PR #137: Fetch y APIs.
- PR #136: Librería AOS.
- PR #144: Tester QA.

El registro complementario del PR #138 no se
contabiliza para el requisito original de cuatro
PR ajenos distintos.

Las revisiones retrospectivas autorizadas por
el docente se documentan independientemente.

#### Hallazgo H05 — Ambigüedad en el cómputo de revisiones

- **Archivo:** `docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md`.
- **Líneas antes de la corrección:** 2470-2473, 2630 y 2644-2645.
- **Severidad:** Media.

**Problema identificado:**

El SPEC contiene un registro de siete instancias
sobre tres PR distintos y otro de ocho instancias
sobre cuatro PR distintos.

Aunque corresponden a diferentes alcances de revisión,
la documentación no distingue suficientemente los
registros válidos para el requisito original de
aquellos realizados de manera complementaria.

El PR #156 corrigió las cantidades del README y
changelog, pero no modificó el SPEC, por lo que
esta ambigüedad permaneció sin resolver.

**Sugerencia de la IA:**

Diferenciar explícitamente:

- Las siete instancias originales sobre tres PR ajenos.
- El registro complementario del PR #138.
- Las revisiones retrospectivas autorizadas por el docente.

**Justificación técnica:**

La distinción permite mantener una trazabilidad
precisa y evita interpretar una autorrevisión
como un PR ajeno válido para la rúbrica original.

**Decisión:** aceptada.

**Correcciones aplicadas:**

- Se aclaró el registro de las siete instancias
  originales de Code Review.
- Se identificaron los tres PR ajenos revisados.
- Se actualizó la tabla de observaciones de Dante
  para aclarar la exclusión del PR #138.
- Se diferenciaron los ocho registros numerados
  de las siete instancias originales sobre PR ajenos.
- Se incorporó la autorización excepcional del docente
  del 29/11/2026.
- Se agregó una referencia al anexo de la RC2.
- Se agregó una referencia a la captura de la
  autorización docente.
- Se conservaron los registros históricos.

#### Hallazgo H06 — Actualización de la modalidad de resolución de RC2

- **Archivos:** `README.md` y `changelog.md`.
- **Líneas al momento de la revisión:** README.md:193 y changelog.md:137.
- **Severidad:** Informativa.

**Problema identificado:**

La documentación indica que permanece pendiente
la cuarta revisión de un PR ajeno.

Esta información era válida al momento de integrar
el PR #156, pero posteriormente el docente autorizó
una modalidad excepcional para resolver la RC2.

No constituye un defecto introducido originalmente
por el PR #156, sino una necesidad de actualización
documental posterior.

**Sugerencia de la IA:**

Actualizar el README al completar las revisiones
retrospectivas e incorporar en el changelog una
aclaración sobre la autorización docente.

**Justificación técnica:**

Permite conservar el registro histórico de la RC6
y documentar el procedimiento excepcional utilizado
para resolver la RC2.

**Decisión:** aceptada y diferida.

**Justificación de la decisión:**

Las revisiones retrospectivas todavía se encuentran
en ejecución. La actualización definitiva se realizará
al finalizar el proceso.

#### Verificación complementaria

Se localizaron los siete encabezados correspondientes
a las revisiones originales y el octavo registro
complementario del PR #138.

Se comprobó que las revisiones iniciales y
revalidaciones no deben contabilizarse como
Pull Requests independientes.

La autorización docente permite sustituir
excepcionalmente la cuarta revisión solicitada,
sin modificar el cómputo histórico original.

#### Validación de las correcciones

Comandos ejecutados:

```powershell
git --no-pager diff -- docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md
git diff --check
git status --short
```

Se verificaron las tres modificaciones realizadas
en el SPEC del Coordinador/DevOps.

`git diff --check` no informó errores.

No se modificó la lógica JavaScript como parte
de la resolución del hallazgo H05.

#### Resultado de la revisión

| Severidad | Cantidad |
|---|---:|
| Alta | 0 |
| Media | 1 |
| Baja | 0 |
| Informativa | 1 |
| Total | 2 |

**Decisión inicial sugerida por la IA:** Request Changes.

**Hallazgo H05:** corregido y validado mediante Git.

**Hallazgo H06:** actualización documental diferida.

**Decisión posterior recomendada:** LGTM - Approve
respecto del hallazgo H05, manteniendo H06 como
seguimiento documental de la RC2.

#### Limitaciones

La revisión se realizó sobre los diffs, fragmentos
documentales y encabezados proporcionados.

No se auditaron nuevamente todas las evidencias
individuales de las siete instancias originales.

No se verificó externamente la disponibilidad
de los enlaces.

No se ejecutaron nuevas pruebas automatizadas
específicamente para H05, debido al carácter
exclusivamente documental de la corrección.

La aceptación técnica definitiva corresponde
al responsable humano.

### 3.6 PR #158 — RC7: Actualización de issues y tablero Kanban

#### Información de la revisión

- **PR:** [#158](https://github.com/dantebiondi666-prog/tienda-online/pull/158).
- **Fecha:** 29/11/2026.
- **Herramienta:** ChatGPT.
- **Modalidad:** revisión retrospectiva.
- **Commit de integración:** `91f5df5`.
- **Archivos modificados:** 7.
- **Inserciones:** 60.
- **Eliminaciones:** 3.
- **Evidencias incorporadas:** 5 capturas.

#### Contexto proporcionado a la IA

Se proporcionó el diff original de integración
del PR #158, las referencias actuales del changelog
y del SPEC del Coordinador/DevOps, y el listado
de las evidencias incorporadas.

Comandos utilizados:

```powershell
git --no-pager diff "91f5df5^1" 91f5df5 --stat
git --no-pager diff "91f5df5^1" 91f5df5 -- "*.md"
Get-ChildItem docs/04-testing/capturas/rc7-issues-kanban
git ls-files -- docs/04-testing/capturas/rc7-issues-kanban
Select-String -Path changelog.md -Pattern "RC7 - Actualización" -Context 0,20
Select-String -Path docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md -Pattern "### RC7" -Context 0,40
```

Archivos analizados:

- `changelog.md`.
- `docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md`.

También se verificó el listado de archivos de evidencia
incorporados en `docs/04-testing/capturas/rc7-issues-kanban/`.

#### Prompt exacto utilizado

Actuá como revisor técnico de código del proyecto Tienda Online, correspondiente al Segundo Parcial de Programación Web I.

Realizá una revisión retrospectiva del PR #158, correspondiente a la RC7, utilizando el diff proporcionado y las referencias de la documentación actual.

Evaluá:

- La actualización y trazabilidad de las issues #133, #139, #140 y #157.
- La consistencia de los estados registrados en el tablero Kanban.
- El cumplimiento del límite de tareas simultáneas en In progress.
- La conservación de las evidencias y la validez de sus referencias.
- La coherencia entre changelog.md y el SPEC del Coordinador/DevOps.
- La distinción entre el cierre administrativo de las issues y su validación técnica.
- Los posibles errores, contradicciones o estados documentales desactualizados.

Diferenciá los estados históricos registrados al momento de obtener las evidencias de los estados actuales del proyecto.

Por cada hallazgo, indicá:

- Archivo.
- Número de línea.
- Descripción del problema.
- Severidad.
- Sugerencia de corrección.
- Justificación técnica.

No inventes hallazgos ni números de línea. Si no existe evidencia suficiente, indicá qué información adicional necesitás.

Proponé una decisión final sobre la revisión y diferenciá las correcciones necesarias de las mejoras opcionales.

#### Análisis de la modificación

El PR #158 incorporó la actualización documental
de las issues pendientes y las evidencias del tablero
Kanban de GitHub Projects.

Los estados históricos registrados al momento
de obtener la evidencia fueron:

| Issue | Descripción | Estado histórico |
|---|---|---|
| #133 | Coordinador/DevOps | In progress |
| #148 | RC2 - Cuarta revisión asistida por IA | In progress |
| #157 | RC7 - Issues y Kanban | In progress |
| #139 | Performance Lighthouse | Done |
| #140 | SEO Lighthouse | Done |

Se verificó el cumplimiento del límite de tres
tareas simultáneas en In progress (3/3) al momento
de obtener la evidencia.

También se comprobó que el SPEC distingue el
cierre administrativo de las issues #139 y #140
de la realización de un nuevo retest técnico.

#### Verificación de evidencias

| Archivo | Existe | Rastreado por Git |
|---|---|---|
| rc7-issue-133.png | Sí | Sí |
| rc7-issue-133-comentario.png | Sí | Sí |
| rc7-issue-139.png | Sí | Sí |
| rc7-issue-140.png | Sí | Sí |
| rc7-kanban.png | Sí | Sí |

Se comprobó que los cinco archivos existen,
tienen contenido y se encuentran rastreados por Git.

Los nombres y las rutas relativas coinciden
con las referencias documentadas.

Evidencia histórica del tablero:

![Tablero Kanban RC7](../../04-testing/capturas/rc7-issues-kanban/rc7-kanban.png)

#### Hallazgo H07 — Estados históricos sin referencia temporal explícita

- **Archivo:** `changelog.md`.
- **Líneas originales:** 105-106.
- **Commit analizado:** `91f5df5`.
- **Líneas antes de la corrección retrospectiva:** 117-118.
- **Severidad:** Baja.

**Problema identificado:**

El changelog describe en tiempo presente los estados
de las issues #133, #157, #148, #139 y #140.

Esta redacción puede generar confusión porque
los estados corresponden al momento de obtener
la evidencia y no necesariamente al estado posterior
del proyecto.

**Sugerencia de la IA:**

Incorporar una referencia temporal explícita
y documentar posteriormente el cierre de la RC7.

**Justificación técnica:**

Permite conservar los registros históricos sin
confundirlos con el estado posterior a la integración.

**Decisión:** aceptada.

**Correcciones aplicadas:**

- Se incorporó la fecha de obtención de la evidencia:
  29/11/2026.
- Se modificó la redacción de los estados históricos
  para utilizar el tiempo pasado.
- Se documentó la integración posterior del PR #158.
- Se registró el cierre de la issue #157 y su
  actualización a Done.

#### Hallazgo H08 — Estado de resolución de RC7 desactualizado

- **Archivo:** `docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md`.
- **Líneas originales:** 2722-2723.
- **Commit analizado:** `91f5df5`.
- **Líneas antes de la corrección retrospectiva:** 2764-2765.
- **Severidad:** Baja.

**Problema identificado:**

El SPEC mantenía el siguiente estado:

```markdown
**Estado de la RC7:** actualización del tablero verificada,
pendiente de integración del PR #158 y cierre de la issue #157.
```

Sin embargo, el PR #158 ya había sido integrado
y la issue #157 había sido cerrada y trasladada
a Done, según las evidencias previas del proyecto.

**Sugerencia de la IA:**

Actualizar el estado final de la RC7 e incorporar
la trazabilidad del cierre y del commit de integración.

**Justificación técnica:**

Evita declarar como pendiente una corrección
que ya fue integrada y cerrada.

Este hallazgo corresponde a una actualización
posterior al merge, no a un error del estado
registrado antes de la integración.

**Decisión:** aceptada.

**Correcciones aplicadas:**

- Se incorporó la sección Estado final de la RC7.
- Se documentó la integración del PR #158 en
  `release/segundo-parcial`.
- Se incorporó el commit de integración `91f5df5`.
- Se registró el cierre de la issue #157.
- Se documentó su estado Done en GitHub Projects.
- Se conservaron los estados históricos del tablero.
- Se mantuvo la distinción entre el cierre
  administrativo y la validación técnica de Lighthouse.

#### Validación de las correcciones

Comandos ejecutados:

```powershell
git --no-pager diff -- changelog.md
git --no-pager diff -- docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md
git diff --check
git status --short
```

Se revisaron los diffs de ambos archivos y se
confirmó la incorporación de las correcciones
correspondientes a H07 y H08.

También se comprobó la conservación de las
correcciones anteriores H01 y H05.

`git diff --check` no informó errores.

No se realizaron modificaciones en la lógica
JavaScript como parte de esta revisión.

#### Resultado de la revisión

| Severidad | Cantidad |
|---|---:|
| Alta | 0 |
| Media | 0 |
| Baja | 2 |
| Informativa | 0 |
| Total | 2 |

**Decisión inicial sugerida por la IA:** Request Changes.

**Hallazgos aceptados:** H07 y H08.

**Correcciones aplicadas:** diferenciación de estados
históricos y actualización del estado final de RC7.

**Decisión posterior recomendada:** LGTM - Approve.

#### Mejoras opcionales

Incorporar una captura adicional del tablero Kanban
posterior al cierre de la issue #157.

Revisar los restantes estados pendientes de la sección
de evidencias finales del SPEC durante el cierre
documental de la RC2.

#### Limitaciones

La revisión se realizó sobre los diffs, fragmentos
documentales, listados de archivos y evidencias
previas proporcionados.

No se inspeccionó nuevamente el contenido individual
de las cinco capturas.

No se consultaron en tiempo real los estados de
GitHub Projects ni se verificó externamente
la disponibilidad de los enlaces.

No se realizó un nuevo retest de Lighthouse.

No se ejecutaron nuevas pruebas automatizadas
específicamente para H07 y H08, debido al carácter
exclusivamente documental de las modificaciones.

La aceptación técnica definitiva corresponde
al responsable humano.

### 3.7 PR #160 — RC8: Formalización de Lighthouse como TC14

#### Información de la revisión

- **PR:** [#160](https://github.com/dantebiondi666-prog/tienda-online/pull/160).
- **Fecha:** 29/11/2026.
- **Herramienta:** ChatGPT.
- **Modalidad:** revisión retrospectiva.
- **Commit de integración:** `c640f58`.
- **Archivos afectados:** 7.
- **Inserciones:** 324.
- **Eliminaciones:** 126.

#### Contexto proporcionado a la IA

Se proporcionaron el diff original de integración
del PR #160, el contenido completo del TC14,
las referencias documentales y el listado de
evidencias de Lighthouse.

Comandos utilizados:

```powershell
git --no-pager diff "c640f58^1" c640f58 --stat
git --no-pager diff --find-renames "c640f58^1" c640f58 -- "*.md"
Get-Content docs/04-testing/test-case-14-lighthouse-post-correcciones.md -Encoding UTF8
git --no-pager grep -n "test-case-14-lighthouse-post-correcciones.md" -- "*.md"
Test-Path docs/04-testing/capturas/lighthouse-correcciones/lighthouse-post-correcciones.png
git ls-files -- docs/04-testing/capturas/lighthouse-correcciones/
git --no-pager grep -n -E '(^|[/ (])lighthouse-post-correcciones\.md' -- "*.md"
```

Archivos analizados:

- `README.md`.
- `changelog.md`.
- `docs/04-testing/testing-doc.md`.
- `docs/04-testing/lighthouse-post-correcciones.md` (versión anterior).
- `docs/04-testing/test-case-14-lighthouse-post-correcciones.md`.
- `docs/03-specs/segundo-parcial/spec-coord-devops-segundo-parcial.md`.
- `docs/03-specs/segundo-parcial/spec-tester-qa-segundo-parcial.md`.

También se proporcionó la captura original
de la auditoría Lighthouse.

#### Prompt exacto utilizado

Actuá como revisor técnico de código del proyecto Tienda Online, correspondiente al Segundo Parcial de Programación Web I.

Realizá una revisión retrospectiva del PR #160, correspondiente a la RC8, utilizando el diff proporcionado y el contenido actual del Test Case 14.

Evaluá:

- La nomenclatura y estructura del Test Case 14.
- La conservación de las métricas originales de Lighthouse.
- La comparación de resultados entre TC11, TC12, TC13 y TC14.
- El cumplimiento del umbral mínimo de 95 en las cuatro categorías.
- Las diferencias entre los entornos de ejecución de las auditorías.
- La conservación de los resultados históricos de Jasmine y cobertura.
- La coherencia entre testing-doc.md, README.md, changelog.md y los SPEC del Coordinador/DevOps y Tester QA.
- La validez de las referencias y evidencias incorporadas.
- La existencia de enlaces obsoletos al archivo anterior.
- La distinción entre auditoría complementaria y validación definitiva del Tester QA.

Por cada hallazgo, indicá:

- Archivo.
- Número de línea.
- Descripción del problema.
- Severidad.
- Sugerencia de corrección.
- Justificación técnica.

No inventes hallazgos ni números de línea. Si no existe evidencia suficiente, indicá qué información adicional necesitás.

No atribuyas las mejoras de rendimiento exclusivamente a las correcciones implementadas si existen diferencias entre los entornos de ejecución.

Proponé una decisión final sobre la revisión y diferenciá las correcciones necesarias de las mejoras opcionales.

#### Análisis de la modificación

El PR #160 formalizó la auditoría complementaria
de Lighthouse como Test Case 14.

El archivo anterior:

`lighthouse-post-correcciones.md`

Fue reemplazado por:

`test-case-14-lighthouse-post-correcciones.md`

La nueva nomenclatura es consistente con los
Test Cases 11, 12 y 13.

Se incorporaron secciones de información general,
objetivos, umbrales, resultados, evidencias,
validaciones automatizadas, limitaciones y conclusión.

#### Comparación de resultados Lighthouse

| Categoría | TC11 | TC12 | TC13 | TC14 | Umbral |
|---|---:|---:|---:|---:|---:|
| Performance | 93 | 96 | 97 | 97 | 95 |
| Accessibility | 100 | 100 | 100 | 100 | 95 |
| Best Practices | 96 | 96 | 96 | 100 | 95 |
| SEO | 91 | 91 | 91 | 100 | 95 |

Se comprobó la consistencia de las métricas
registradas en el TC14, el índice general
de testing, el changelog y el SPEC del Tester QA.

Las cuatro categorías del TC14 cumplen
el umbral mínimo establecido.

Las diferencias entre los entornos de ejecución
impiden atribuir exclusivamente las variaciones
de rendimiento a las correcciones implementadas.

#### Conservación de los resultados históricos

| Indicador | Resultado histórico TC14 |
|---|---:|
| Pruebas automatizadas | 167 |
| Fallos | 0 |
| Sentencias | 95,41% |
| Ramas | 94,16% |
| Funciones | 97,91% |
| Líneas | 95,41% |

| Comando | Seed | Tiempo |
|---|---|---|
| npm.cmd test | 47394 | 1,054 s |
| npm.cmd run cobertura | 02157 | 1,67 s |

Se conservaron los resultados originales
correspondientes al 27/11/2026.

No se reemplazaron por las 236 pruebas actuales,
debido a que corresponden a diferentes momentos
del desarrollo del proyecto.

#### Verificación de referencias y evidencias

Se localizaron siete referencias al nuevo
archivo TC14 en los documentos rastreados.

La búsqueda de referencias coincidentes
con el nombre anterior no devolvió resultados.

Se verificó la existencia de la captura
original y su incorporación al repositorio.

Evidencia:

![Lighthouse post-correcciones](../../04-testing/capturas/lighthouse-correcciones/lighthouse-post-correcciones.png)

La inspección visual confirmó los puntajes:

- Performance: 97.
- Accessibility: 100.
- Best Practices: 100.
- SEO: 100.

También se confirmó la URL auditada:

`http://localhost:8080/`

#### Hallazgo H09 — Estado de integración desactualizado

- **Archivos y líneas antes de la corrección:**
  - `docs/04-testing/test-case-14-lighthouse-post-correcciones.md`: 172-174.
  - `docs/04-testing/testing-doc.md`: 709-711.
  - `docs/03-specs/segundo-parcial/spec-tester-qa-segundo-parcial.md`: 198-199.
- **Severidad:** Baja.

**Problema identificado:**

Los documentos conservaban expresiones que
indicaban que la resolución de las issues
#139 y #140 permanecía sujeta a la integración
del PR correspondiente.

Sin embargo, el PR #143 ya había sido integrado
y las issues habían sido cerradas administrativamente.

El hallazgo corresponde a una actualización
posterior a la auditoría original.

**Sugerencia de la IA:**

Conservar el contexto histórico de la auditoría
e incorporar el estado posterior de integración
y cierre administrativo.

No declarar como realizado el retest definitivo
del Tester QA sin evidencia suficiente.

**Justificación técnica:**

Permite distinguir entre la integración del código,
el cierre administrativo y la validación técnica
definitiva de las correcciones.

**Decisión:** aceptada.

**Verificación complementaria:**

```powershell
git --no-pager show -s --format="%h%n%B" b26800d
git merge-base --is-ancestor b26800d HEAD
$LASTEXITCODE
```

Resultado:

- Commit de integración: `b26800d`.
- Pull Request integrado: #143.
- Código de salida: 0.

Se confirmó que el commit de integración
forma parte del historial de la rama actual.

**Correcciones aplicadas:**

- Se actualizó el TC14.
- Se actualizó el índice general de testing.
- Se actualizó el SPEC del Tester QA.
- Se documentó la integración del PR #143.
- Se registró el cierre administrativo de las
  issues #139 y #140.
- Se conservaron los resultados históricos.
- Se mantuvo la distinción entre cierre
  administrativo y retest técnico definitivo.

No se acreditó la ejecución de un nuevo retest
del Tester QA durante esta revisión retrospectiva.

#### Hallazgo H10 — Información incompleta para reproducir la auditoría

- **Archivo:** `docs/04-testing/test-case-14-lighthouse-post-correcciones.md`.
- **Líneas antes de la corrección:** 5-14 y 148-162.
- **Severidad:** Baja.

**Problema identificado:**

La documentación original no especificaba
todos los parámetros necesarios para reproducir
exactamente la auditoría Lighthouse.

El commit base no identifica necesariamente
el estado exacto del código auditado.

Esta limitación ya existía antes de la
formalización del TC14 mediante el PR #160.

**Sugerencia de la IA:**

Recuperar los datos faltantes a partir de las
evidencias originales, siempre que sea posible.

En caso contrario, documentar explícitamente
qué información no pudo ser confirmada.

**Justificación técnica:**

La identificación precisa del entorno y del
estado del código permite mejorar la
reproducibilidad y comparabilidad de las auditorías.

**Decisión:** aceptada.

**Verificación complementaria:**

Se inspeccionó la captura original de Lighthouse.

También se buscaron informes adicionales mediante:

```powershell
Get-ChildItem docs -Recurse -File | Where-Object { $_.Name -match "lighthouse" -and $_.Extension -in ".html",".json" } | Select-Object FullName
```

No se localizaron informes HTML o JSON
de Lighthouse dentro del directorio docs.

| Parámetro | Resultado |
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

**Corrección aplicada:**

Se incorporó al TC14 una sección denominada
Limitaciones de reproducibilidad.

La sección documenta los datos confirmados,
los datos no recuperados y las restricciones
para comparar las auditorías.

No se inventaron valores ni se utilizó el
commit de integración del PR #143 como si
fuera el commit exacto auditado.

#### Validación de las correcciones

Comandos ejecutados:

```powershell
git --no-pager diff -- docs/04-testing/test-case-14-lighthouse-post-correcciones.md
git --no-pager diff -- docs/04-testing/testing-doc.md
git --no-pager diff -- docs/03-specs/segundo-parcial/spec-tester-qa-segundo-parcial.md
git diff --check
git status --short
```

Se revisaron los tres diffs y se confirmó
la incorporación de las correcciones H09 y H10.

`git diff --check` no informó errores.

Se conservaron los resultados históricos de
Lighthouse, Jasmine y cobertura.

No se modificó la lógica JavaScript como
parte de esta revisión.

#### Resultado de la revisión

| Severidad | Cantidad |
|---|---:|
| Alta | 0 |
| Media | 0 |
| Baja | 2 |
| Informativa | 0 |
| Total | 2 |

**Decisión inicial sugerida por la IA:** Request Changes.

**Hallazgos aceptados:** H09 y H10.

**Correcciones aplicadas:** actualización de la
trazabilidad posterior a la auditoría y
documentación de las limitaciones de reproducibilidad.

**Decisión posterior recomendada:** LGTM - Approve.

#### Mejoras opcionales

Conservar informes completos de Lighthouse
en formato HTML o JSON en futuras auditorías.

Realizar futuras comparaciones utilizando
el mismo navegador, dispositivo, modo,
servidor y configuración de Lighthouse.

Registrar el commit exacto auditado.

#### Limitaciones

La revisión se realizó sobre los diffs,
documentos, resultados históricos y captura
de Lighthouse proporcionados.

No se ejecutó una nueva auditoría Lighthouse.

No se realizó un nuevo retest del Tester QA.

No se verificó externamente la disponibilidad
de los enlaces de GitHub.

No se ejecutaron nuevas pruebas automatizadas
específicamente para H09 y H10, debido al
carácter documental de las modificaciones.

La aceptación técnica definitiva corresponde
al responsable humano.

### 3.8 PR #163 — RC9: Incorporación del título del Segundo Parcial

#### Información de la revisión

- **PR:** [#163](https://github.com/dantebiondi666-prog/tienda-online/pull/163).
- **Fecha:** 29/11/2026.
- **Herramienta:** ChatGPT.
- **Modalidad:** revisión retrospectiva.
- **Commit de integración:** `57994da`.
- **Archivos modificados:** 1.
- **Inserciones:** 12.
- **Eliminaciones:** 0.

#### Contexto proporcionado a la IA

Se proporcionó el diff original de integración
del PR #163, la estructura actual de los encabezados
del changelog y las referencias correspondientes
a la RC9.

Comandos utilizados:

```powershell
git --no-pager diff "57994da^1" 57994da --stat
git --no-pager diff "57994da^1" 57994da
Select-String -Path changelog.md -Pattern '^#{1,3} '
Get-Content changelog.md -Encoding UTF8 -TotalCount 25
Select-String -Path changelog.md -Pattern "RC9 - Incorporación" -Context 0,12
```

Archivo analizado:

- `changelog.md`.

#### Prompt exacto utilizado

Actuá como revisor técnico de código del proyecto Tienda Online, correspondiente al Segundo Parcial de Programación Web I.

Realizá una revisión retrospectiva del PR #163, correspondiente a la RC9, utilizando el diff proporcionado y la estructura actual del changelog.

Evaluá:

- La incorporación del encabezado del Segundo Parcial.
- La conservación del encabezado Unreleased.
- La jerarquía de encabezados Markdown.
- La organización de las secciones Added y Fixed.
- La conservación de las contribuciones y correcciones anteriores.
- La consistencia con las entregas históricas del changelog.
- La trazabilidad del PR #163, la issue #161 y la revisión docente del PR #145.
- Los posibles errores, contradicciones o problemas de estructura documental.

Por cada hallazgo, indicá:

- Archivo.
- Número de línea.
- Descripción del problema.
- Severidad.
- Sugerencia de corrección.
- Justificación técnica.

No inventes hallazgos ni números de línea. Si no existe evidencia suficiente, indicá qué información adicional necesitás.

Proponé una decisión final sobre la revisión y diferenciá las correcciones necesarias de las mejoras opcionales.

#### Análisis de la modificación

El PR #163 incorporó un encabezado específico
para identificar las contribuciones correspondientes
al Segundo Parcial.

Estructura anterior:

```markdown
## [Unreleased]

### Added
```

Estructura incorporada:

```markdown
## [Unreleased]

## [Segundo Parcial]

### Added
```

La modificación conserva el encabezado Unreleased
y organiza las contribuciones del Segundo Parcial
bajo un encabezado independiente.

El diff original registra únicamente inserciones,
sin eliminaciones de contenido.

Se conservaron las contribuciones anteriores,
las correcciones y las secciones históricas
de las entregas del proyecto.

#### Verificaciones realizadas

Las líneas corresponden al changelog antes
de aplicar la corrección retrospectiva.

| Elemento | Línea | Resultado |
|---|---:|---|
| Encabezado Changelog | 1 | Correcto |
| Encabezado Unreleased | 7 | Conservado |
| Encabezado Segundo Parcial | 9 | Correcto |
| Sección Added | 11 | Correcta |
| Sección Fixed | 77 | Correcta |
| Registro de RC9 | 79 | Correcto |
| Autor y rol | 80-81 | Correctos |
| Referencia al PR #163 | 82 | Correcta |
| Referencia a la issue #161 | 83 | Correcta |
| Referencia al PR docente #145 | 84 | Correcta |
| Descripción de la corrección | 85-87 | Correcta |

La jerarquía de encabezados Markdown es válida
y mantiene una estructura compatible con las
entregas históricas del proyecto.

#### Hallazgo H11 — Encabezado Unreleased sin contenido explicativo

- **Archivo:** `changelog.md`.
- **Líneas antes de la corrección:** 7-11.
- **Commit analizado:** `57994da`.
- **Severidad:** Baja.

**Problema identificado:**

El encabezado Unreleased se encuentra vacío,
debido a que las secciones Added y Fixed
pasaron a pertenecer al encabezado Segundo Parcial.

Esta estructura es sintácticamente válida,
pero no aclara dónde se encuentran documentadas
las contribuciones pendientes de publicación.

**Sugerencia de la IA:**

Incorporar una aclaración debajo de Unreleased
que indique que las contribuciones y correcciones
pendientes de publicación definitiva se encuentran
documentadas en la sección Segundo Parcial.

**Justificación técnica:**

La aclaración mejora la interpretación del
estado de publicación de las contribuciones,
sin modificar la estructura histórica ni
el encabezado solicitado por el docente.

El hallazgo no representa un error de sintaxis
Markdown ni un defecto funcional.

Tampoco constituye un incumplimiento demostrado
de la rúbrica, sino una mejora de claridad documental.

**Decisión:** aceptada.

**Corrección aplicada:**

```markdown
## [Unreleased]

Las contribuciones y correcciones del Segundo Parcial
pendientes de publicación definitiva se documentan
en la sección siguiente.

## [Segundo Parcial]

### Added
```

Se conservaron ambos encabezados y las contribuciones
correspondientes al Segundo Parcial.

No se modificaron las secciones históricas
de las entregas anteriores.

#### Validación de la corrección

Comandos ejecutados:

```powershell
Get-Content changelog.md -Encoding UTF8 -TotalCount 20
git --no-pager diff -- changelog.md
git diff --check
git status --short
```

Se verificó la incorporación de la aclaración
debajo del encabezado Unreleased.

También se comprobó la conservación de las
correcciones retrospectivas H01 y H07.

`git diff --check` no informó errores
en los archivos rastreados.

No se realizaron modificaciones en la lógica
JavaScript como parte de esta revisión.

#### Resultado de la revisión

| Severidad | Cantidad |
|---|---:|
| Alta | 0 |
| Media | 0 |
| Baja | 1 |
| Informativa | 0 |
| Total | 1 |

**Decisión inicial sugerida por la IA:** Request Changes.

**Hallazgo aceptado:** H11.

**Corrección aplicada:** incorporación de una
aclaración documental en la sección Unreleased.

**Decisión posterior recomendada:** LGTM - Approve.

#### Mejoras opcionales

Incorporar el número de versión y la fecha
de publicación del Segundo Parcial cuando
se publique efectivamente la release definitiva.

Actualizar la aclaración de Unreleased después
de completar la publicación de dicha release.

#### Limitaciones

La revisión se realizó sobre el diff original,
la estructura de encabezados y las referencias
documentales proporcionadas.

No se verificó independientemente el comentario
docente original del PR #145.

No se verificó externamente la disponibilidad
de los enlaces de GitHub.

No se acreditó una exigencia de utilizar una
convención específica de changelog.

No se ejecutaron nuevas pruebas automatizadas
específicamente para H11, debido al carácter
exclusivamente documental de la modificación.

La aceptación técnica definitiva corresponde
al responsable humano.

## 4. Resumen consolidado de hallazgos

Como resultado de las ocho revisiones retrospectivas
asistidas por IA, se identificaron once hallazgos
y observaciones de carácter técnico y documental.

### 4.1 Registro consolidado

| ID | PR | Descripción | Severidad | Estado |
|---|---|---|---|---|
| H01 | #147 | Terminología incorrecta de la release | Baja | Corregido |
| H02 | #147 | Referencia temporal ambigua en README | Informativa | Corregido |
| H03 | #154 | Inconsistencia en la indentación de las pruebas | Baja | Corregido |
| H04 | #154 | Comprobación incompleta de talles disponibles | Baja | Corregido |
| H05 | #156 | Ambigüedad en el cómputo de revisiones | Media | Corregido |
| H06 | #156 | Actualización de la modalidad de resolución de RC2 | Informativa | Corregido |
| H07 | #158 | Estados históricos sin referencia temporal explícita | Baja | Corregido |
| H08 | #158 | Estado de resolución de RC7 desactualizado | Baja | Corregido |
| H09 | #160 | Estado de integración desactualizado | Baja | Corregido |
| H10 | #160 | Información incompleta para reproducir la auditoría | Baja | Limitación documentada |
| H11 | #163 | Encabezado Unreleased sin contenido explicativo | Baja | Corregido |

### 4.2 Distribución por severidad

| Severidad | Cantidad |
|---|---:|
| Alta | 0 |
| Media | 1 |
| Baja | 8 |
| Informativa | 2 |
| Total | 11 |

### 4.3 Distribución por Pull Request

| PR | RC | Hallazgos y observaciones |
|---|---|---:|
| #147 | RC1 | 2 |
| #150 | RC3 | 0 |
| #152 | RC4 | 0 |
| #154 | RC5 | 2 |
| #156 | RC6 | 2 |
| #158 | RC7 | 2 |
| #160 | RC8 | 2 |
| #163 | RC9 | 1 |
| Total | | 11 |

### 4.4 Resolución de las actualizaciones diferidas

#### H02 - Referencia temporal ambigua

Se actualizó el README para identificar
el estado de las correcciones al 29/11/2026.

Se diferenciaron las correcciones integradas,
las revisiones retrospectivas completadas y
las actividades pendientes de aprobación e integración.

Estado: corregido.

#### H06 - Modalidad excepcional de resolución de RC2

Se actualizaron README.md y changelog.md para
documentar la autorización excepcional del docente.

Se incorporaron las referencias a las ocho
revisiones retrospectivas y al presente anexo.

Se conservaron las cantidades históricas de
las siete instancias originales de revisión
sobre tres PR distintos de compañeros.

Estado: corregido.

#### Validación

```powershell
git --no-pager diff -- README.md
git --no-pager diff -- changelog.md
git diff --check
git status --short
```

Se verificaron los cambios documentales
y la conservación de las correcciones anteriores.

Git no informó errores mediante git diff --check
en los archivos rastreados.

### 4.5 Balance de las revisiones

- Ocho PR de corrección analizados.
- Ocho revisiones retrospectivas documentadas.
- Once hallazgos y observaciones identificados.
- Once hallazgos tratados mediante correcciones
  o documentación explícita de sus limitaciones.
- Cero hallazgos de severidad alta.
- Dos PR sin defectos adicionales identificados.
- Cero correcciones retrospectivas pendientes
  de implementación según el registro consolidado.

Los hallazgos incluyen defectos documentales,
mejoras de calidad de pruebas y actualizaciones
posteriores a la integración de los PR.

No todos constituyen defectos introducidos por
los Pull Requests originales.

Las revisiones retrospectivas se contabilizan
de manera independiente de las siete instancias
originales de revisión asistida por IA.

### 4.6 Validación automatizada final de la RC2

Se ejecutó nuevamente la suite completa de pruebas
automatizadas y el análisis de cobertura después
de aplicar las correcciones retrospectivas.

#### Resultados de ejecución

| Comando | Pruebas | Fallos | Seed | Tiempo |
|---|---:|---:|---|---|
| npm.cmd test | 236 | 0 | 86696 | 1,36 s |
| npm.cmd run cobertura | 236 | 0 | 09904 | 2,042 s |

#### Comparación de cobertura

| Indicador | Anterior | Final |
|---|---:|---:|
| Sentencias | 98,91% | 98,91% |
| Ramas | 97,35% | 97,35% |
| Funciones | 100% | 100% |
| Líneas | 98,91% | 98,91% |

No se detectaron regresiones en las pruebas
ejecutadas ni disminuciones en la cobertura
respecto de la validación anterior.

#### Evidencias

**Pruebas automatizadas:**

![RC2 - Pruebas finales](../../04-testing/capturas/rc2-code-review/rc2-tests-final.png)

**Cobertura final:**

![RC2 - Cobertura final](../../04-testing/capturas/rc2-code-review/rc2-cobertura-final.png)

**Resultado:** validación automatizada final satisfactoria,
con 236 pruebas y cero fallos.

### 4.7 Estado de la RC2

Las ocho revisiones retrospectivas asistidas por IA
fueron completadas y documentadas.

Los once hallazgos originales fueron tratados:
diez fueron corregidos y una limitación de
reproducibilidad fue documentada.

La validación automatizada final obtuvo 236 pruebas,
cero fallos y una cobertura de líneas del 98,91%.

Se completaron las siguientes actividades:

- Validación de la documentación.
- Verificación de las referencias locales.
- Creación del PR #164.
- Revisión asistida por IA del PR #164.
- Corrección y revalidación de tres hallazgos adicionales.
- Integración en release/segundo-parcial.
- Cierre de la issue #148.
- Actualización del tablero Kanban a Done.

PR de resolución: #164.

Commit de integración: `03e5a80`.

**Estado de la RC2: integrada y cerrada.**

Quedan pendientes la aprobación docente definitiva
del Segundo Parcial, el merge hacia master,
la publicación del tag y release y el backport
final hacia develop.

## 5. Revisión asistida por IA del PR #164

### 5.1 Información general

- PR: #164.
- Issue: #148.
- Herramienta: ChatGPT.
- Rama origen: fix/rc2-code-review.
- Rama destino: release/segundo-parcial.
- Commit base: 57994da.
- Commit revisado: 5eae6ad.
- Archivos analizados: 12.
- Inserciones: 2465.
- Eliminaciones: 50.

### 5.2 Consigna de revisión

Se proporcionó a ChatGPT el diff completo del PR #164
para evaluar la consistencia documental, la trazabilidad,
las pruebas automatizadas, las referencias, los posibles
errores y el cumplimiento de la RC2.

### 5.3 Hallazgos identificados

| ID | Archivo | Líneas del commit revisado | Severidad | Hallazgo | Sugerencia |
|---|---|---|---|---|---|
| R164-01 | README.md | 241 | Baja | Estado de validación desactualizado | Actualizar los resultados y mencionar el PR #164 |
| R164-02 | SPEC Coordinador/DevOps | 2899-2902 | Baja | Creación del PR declarada pendiente | Actualizar la conclusión provisoria |
| R164-03 | changelog.md | 104-106 | Baja | Indentación de evidencias | Subordinar ambas referencias al apartado correspondiente |

### 5.4 Resultado de la revisión

- Hallazgos de severidad alta: 0.
- Hallazgos de severidad media: 0.
- Hallazgos de severidad baja: 3.
- Hallazgos informativos: 0.

Decisión inicial sugerida por la IA: Request Changes.

Los tres hallazgos corresponden exclusivamente a
mejoras documentales y se contabilizan por separado
de los once hallazgos retrospectivos originales.

No se identificaron nuevos defectos funcionales
en el código modificado.

### 5.5 Validación

Se conservan los resultados de la validación
automatizada final:

- 236 pruebas ejecutadas.
- 0 fallos.
- 98,91% de cobertura de sentencias.
- 97,35% de cobertura de ramas.
- 100% de cobertura de funciones.
- 98,91% de cobertura de líneas.

Se verificó la existencia de las cinco referencias
locales del anexo RC2.

### 5.6 Limitaciones

La revisión se realizó sobre el diff proporcionado.

No se ejecutaron nuevas pruebas automatizadas
ni auditorías Lighthouse durante esta revisión.

No se verificó independientemente la disponibilidad
de los enlaces externos ni el contenido binario
de las imágenes incorporadas.

### 5.7 Estado final

Los tres hallazgos identificados en el PR #164
fueron corregidos y revalidados.

- R164-01: corregido y validado.
- R164-02: corregido y validado.
- R164-03: corregido y validado.

Decisión final sugerida por la IA: LGTM - Approve.

El PR #164 fue integrado en release/segundo-parcial
mediante el commit `03e5a80`.

La issue #148 fue cerrada y trasladada a Done.

La RC2 se encuentra integrada y cerrada.

La aprobación académica definitiva del Segundo
Parcial permanece pendiente.
