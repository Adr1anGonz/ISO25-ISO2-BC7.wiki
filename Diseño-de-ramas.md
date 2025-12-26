#### [Inicio](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki) / [Diseño de ramas](https://github.com/Adr1anGonz/ISO25-ISO2-BC7/wiki/Dise%C3%B1o-de-ramas)
---
# Branching design (BC7)

En este proyecto seguimos un **modelo basado en Git Flow**, adaptado a nuestro desarrollo **por componentes** y con una **rama de testing por componente** antes de consolidar una release. Este diseño garantiza **trazabilidad**, **integridad de versiones** y un flujo claro desde el desarrollo hasta la entrega final.

![ramas](https://github.com/user-attachments/assets/98b9e8f6-8a75-4187-bbd6-021c3e288c84)

---
## Objetivos del branching
- **Aislar el desarrollo**: cada avance se implementa sin afectar al producto estable.
- **Validar antes de integrar**: todo pasa por **testing** antes de convertirse en versión menor del producto.
- **Controlar cambios y errores**: si aparece un fallo en una versión ya liberada, se corrige mediante **hotfix** sin ensuciar el desarrollo en curso.
- **Versionado consistente**: se aplica **Semantic Versioning** `vM.m.p`.
---
## Ramas principales
### `main`
- Rama **principal y estable**.
- Contiene únicamente **versiones mayores** (release final del proyecto).
- La versión final se publica como **`v1.0.0`** una vez aprobada la liberación global.
**Regla:** no se desarrolla directamente en `main`.
---
### `release`
- Rama de **consolidación** donde se almacenan las **versiones menores** (incrementos del producto).
- Aquí quedan las versiones del estilo `v0.1.0`, `v0.2.0`, … hasta completar los componentes previstos.
**Uso típico:**
- Recibe merges desde `develop` (cuando un componente está listo).
- Puede recibir hotfixes (ver apartado “Hotfix”).
---
### `develop`
- Rama de desarrollo activo.
- **Existe una rama `develop` por componente**, siguiendo la organización definida en la gestión de configuración (Componente 1…11).
Ejemplo de naming (recomendado):
- `develop/component-1`
- `develop/component-2`
- …
**Qué se encuentra aquí:**
- Implementación incremental por iteración/componente.
- Integración del trabajo del equipo antes de pasar a pruebas.
---
### `testing`
- Rama espejo de `develop`, usada para **validar** antes de integrar en `release`.
- **Existe una rama `testing` por componente**, en paralelo a `develop`.
Ejemplo de naming (recomendado):
- `testing/component-1`
- `testing/component-2`
- …
**Qué ocurre aquí:**
- Se ejecuta la batería de pruebas (unitarias y/o de integración según corresponda).
- Si se detecta un fallo, se vuelve a `develop`, se corrige y se reitera el ciclo.

Este ciclo `develop → testing → develop` está reflejado en el diagrama (iteración del mismo incremento). 

---
### `hotfix/*`
- Ramas temporales para corregir errores detectados **después** de integrar en `release`.
- Se crean desde `release`, se corrige el fallo y se vuelve a integrar a `release`.
Ejemplo:
- `hotfix/v0.1.1-fix-login-timeout`
- `hotfix/v0.2.1-fix-user-crud`

En nuestro caso, el flujo de corrección y redistribución de cambios entre componentes se aplicó mediante esta lógica (corregir en `release` con hotfix y devolver el parche).

---
## Flujo de trabajo estándar
### 1) Desarrollo del componente
1. Se desarrolla en `develop/component-X`.
2. Se integra trabajo del equipo (commits/PRs).
3. Se prepara el incremento para pruebas.
### 2) Validación del componente
1. Se mergea `develop/component-X` → `testing/component-X`.
2. Se ejecutan pruebas y se validan evidencias.
3. Si hay fallos:
   - se vuelve a `develop/component-X`,
   - se corrige,
   - se repite el paso de testing.
### 3) Consolidación en `release`
1. Cuando `testing/component-X` es estable, se mergea a `release`.
2. Se etiqueta la versión menor correspondiente (`v0.X.0` o parche si aplica).
### 4) Publicación final
1. Tras completar el conjunto planificado y aprobar la liberación final, se mergea `release` → `main`.
2. Se etiqueta como `v1.0.0`.
---
## Versionado (Semantic Versioning)
Usamos `vM.m.p`:
- **M (Mayor)**: cambios incompatibles o liberación final del producto.
- **m (Menor)**: nueva entrega funcional (componente).
- **p (Parche)**: corrección compatible (hotfix o correcciones menores).
### Correspondencia con componentes
Cada componente se asocia a una versión menor:
- Componente 1 → `v0.1.0`
- Componente 2 → `v0.2.0`
- …
- Componente 11 (calidad) → `v0.11.0`
- Liberación final aprobada → `v1.0.0`
### Parches
Si tras integrar un componente se detecta un error y se corrige:
- `v0.2.0` → `v0.2.1`
- `v0.1.0` → `v0.1.1`

---
## Convenciones de nombres
### Ramas por componente
- `develop/component-<n>`
- `testing/component-<n>`
### Hotfix
- `hotfix/v<version>-<descripcion-corta>`
  - Ejemplo: `hotfix/v0.1.1-fix-auth-null`
---
## Normas operativas
- **Prohibido trabajar directamente en `main`** (solo merges de liberación).
- `release` solo recibe cambios **validados** (desde `testing`) o **hotfixes**.
- `testing` es el “filtro”: nada se considera “listo” hasta pasar por ahí.
- Toda corrección post-release se realiza con **hotfix** para mantener trazabilidad.