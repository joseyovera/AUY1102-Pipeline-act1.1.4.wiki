# 12 · Seguridad del código

**Actividad 2.2.4** · Activar las herramientas de seguridad de GitHub, integrar Snyk y SonarCloud, revisar las alertas y corregirlas.

## Las herramientas

**Analogía:** instalar en el repositorio un **sistema de alarmas** con varios detectores, porque cada uno ve cosas distintas.

- 🔔 **Dependabot:** librerías con vulnerabilidades conocidas. Como un detector de materiales vencidos.
- 🔍 **Code scanning (CodeQL):** código inseguro. Como un inspector de la construcción.
- 🔑 **Secret scanning:** contraseñas o tokens en el código. Como un detector de llaves olvidadas en la puerta.
- 🛡️ **Snyk:** dependencias e imágenes de contenedor.
- ☁️ **SonarCloud:** calidad y seguridad del código.

Las de GitHub, Snyk y SonarCloud hacen **SAST** (*Static Application Security Testing*): revisan el código **sin ejecutarlo**. El **DAST** (*Dynamic*) ataca la aplicación mientras funciona, y no se usó en esta actividad.

## Paso 1: Activar las herramientas de GitHub

En el fork: **Settings → Security and quality → Advanced Security**. La guía lo llama *"Security & analysis"*: GitHub cambió el nombre del menú.

- **Private vulnerability reporting → Enable.** Es lo que la guía llama *Security Advisories*: permite que otros reporten fallas en privado.
- **Dependency graph → On.** El mapa de librerías; Dependabot lo necesita.
- **Dependabot alerts → On.**
- **Dependabot security updates → On.** Abre PRs automáticos con las correcciones.
- **Grouped security updates → On.** Junta las correcciones en un solo PR, para no recibir decenas.
- **Dependabot version updates → Off.** No es de seguridad y llenaría el repositorio de PRs.
- **Secret Protection** y **Push protection:** ya venían activados, porque el repositorio es público.
- **Code scanning → CodeQL analysis → Set up → Default.**

**¿Por qué Default y no Advanced, como dice la guía?** *Advanced* crea un archivo `codeql.yml`, y el fork ya tenía uno. Ese archivo aparecía como *Disabled* en Actions, porque GitHub apaga en los forks los workflows programados, así que **el fork nunca había sido analizado**. *Default* analiza sin crear archivos y empieza de inmediato.

## Paso 2: Code scanning (CodeQL), 4 alertas

Rama `fix/security-alerts`.

**🔴 Critical · Code injection (`src/quality/insecure-1-object.ts`).** El texto que el usuario escribe en el formulario se pegaba dentro de una plantilla Pug, que luego se ejecutaba. Un atacante podía escribir código en vez de su nombre. Es como un mozo que lee en voz alta todo lo que dice la comanda.

Corrección: la plantilla queda fija y el dato se entrega aparte, como variable. Pug lo escapa.

```typescript
//   antes: value='${input}'  ·  p Hello ${input}  ·  fn()
//   ahora: value=username    ·  p Hello #{username} ·  fn({ username: input })
```

**🟠 High · Clear-text logging (`src/quality/insecure-2-object.ts`).** Se imprimía la contraseña en el registro. Corrección:

```typescript
console.log('Error: La contraseña no es válida');
```

**🟡 Medium ×2 · Workflow sin permisos (`.github/workflows/pull_request.yml`).** Los jobs recibían permisos amplios por defecto. Corrección, entre `on:` y `jobs:`:

```yaml
permissions:
  contents: read
```

Es el **principio de mínimo privilegio**: a cada uno, solo los permisos que necesita. Como darle al técnico la llave de la cocina y no la de toda la casa.

Resultado: **4 Closed, 0 Open.** Al unirse el PR a `master`, CodeQL volvió a analizar y cerró las alertas solo.

**Observación:** `insecure-2-object.ts` tiene más problemas que CodeQL no marcó, como contraseñas en el código o SQL armado con texto. El archivo está incompleto (usa `app` y `req` sin declararlos), así que CodeQL no pudo seguir el camino de los datos.

## Paso 3: Secret scanning, 0 alertas

*"No secrets found"*, aunque `credentials.yml` tenía un token de GitHub. Razones probables: GitHub revoca solo los tokens de GitHub que aparecen en repositorios públicos; los secretos heredados de un fork no siempre generan alertas; y las contraseñas como `password123` no tienen un formato de proveedor reconocible.

**Lección:** *"no secrets found"* significa *"no encontré secretos con formatos que reconozco"*, no *"no hay secretos"*.

Se eliminó `credentials.yml` con `git rm credentials.yml`. Como el token queda en el historial de Git, su dueño debe **revocarlo**.

## Paso 4: Dependabot, 66 alertas

Etiquetas de las alertas:

- **Development:** la librería solo se usa mientras se programa (Jest, ESLint...) y no viaja con el programa final. Todas las alertas eran de este tipo.
- **Transitive:** es una dependencia de una dependencia. Si compras una torta que trae crema, y la crema trae leche vencida, el problema está en tu torta aunque nunca compraste leche.

**Lección importante: `npm audit fix` no es tan "seguro".** Se probó en una copia del proyecto:

```
ANTES:    82 vulnerabilidades (2 críticas)  · pruebas en verde
DESPUÉS: 107 vulnerabilidades (0 críticas)  · 1 prueba rota
```

Actualizó `@faker-js/faker` de 7.4.0 a 7.6.0, una versión "compatible", pero que cambió su comportamiento y rompió `isEmpty.test.ts`. Por eso no se usó, y se corrigió solo lo crítico, verificando con las pruebas. Rama `fix/dependencias-y-secretos`:

```
npm update handlebars
npm run test:unit
npx cucumber-js
```

Resultado: críticas de 2 a 1, con las pruebas en verde. La crítica restante es `tar`, que viene **empaquetada dentro de npm** (a través de `semantic-release`); corregirla exige una actualización mayor. Quedó documentada como riesgo aceptado, por ser una herramienta de desarrollo.

GitHub mostró luego **56 vulnerabilidades, sin críticas**. npm y GitHub cuentan distinto: npm revisa todo lo instalado, incluso lo empaquetado, y Dependabot solo lee el `package-lock.json`.

**Sobre los PRs automáticos de Dependabot:** quedaron abiertos. Como lint y test siempre fallan en el pipeline (Node 14), no hay forma automática de saber si cada PR rompe algo. **Un pipeline roto le quita valor a la automatización.**

## Paso 5: Snyk

En [snyk.io](https://snyk.io): **Add projects → GitHub** → marcar **solo** el fork (no la casilla de todos los repositorios). Snyk creó dos proyectos.

**🐳 Dockerfile: 37 vulnerabilidades** (1 crítica, 14 altas, 17 medias, 5 bajas), por la imagen `node:14-alpine3.16`. Snyk decía *"the base image is up to date"*, pero eso significa que no hay una versión más nueva **de esa etiqueta**: Node 14 no tiene soporte desde 2023, y Alpine 3.16 tampoco, como advertía el propio Snyk. Como tener la última edición de un mapa de 1990.

**📦 package.json: 7 problemas** en 125 dependencias. Snyk solo analiza por defecto las dependencias de **producción**. Las únicas dos eran `chokidar` y `cosmiconfig`, y **ningún archivo del proyecto las usa**.

Correcciones, rama `fix/snyk-remediacion`:

```dockerfile
FROM node:24-alpine

WORKDIR /usr/src/app/

COPY . .

RUN npm version
```

Además de cambiar la imagen, `WORKDIR` se movió antes de `COPY`: el original copiaba el código antes de entrar a la carpeta de trabajo, como descargar las cajas de la mudanza en la vereda antes de entrar a la casa.

```
npm uninstall chokidar cosmiconfig
```

Como un calefactor viejo con fallas que nunca enciendes: no se repara, se saca. **Menos dependencias = menos superficie de ataque.** El `package-lock.json` bajó 2.743 líneas.

Al abrir el PR, Snyk lo revisó automáticamente (*security/snyk: 1 security test has passed*). Después de **Retest now**:

```
🐳 Dockerfile    37 → 0
📦 package.json   7 → 0  (0 dependencias de producción)
```

**44 vulnerabilidades desaparecieron con 2 cambios**: muchas alertas tienen una misma causa de fondo.

**Prueba inestable en vivo:** al ejecutar las pruebas, una vez falló `StringValueObject/equalsTo.test.ts` y al repetirla pasó. Compara dos palabras al azar asumiendo que serán distintas, y a veces salen iguales. Una prueba que falla al azar es peligrosa: el equipo se acostumbra al rojo y termina ignorando un error real.

## Paso 6: SonarCloud

En [sonarcloud.io](https://sonarcloud.io), el fork ya estaba importado. Resultado inicial:

- **Quality gate: Passed**, pero **Security rating: E** (la peor nota) y **13 problemas de seguridad**.
- **¿Cómo puede aprobar con nota E?** La regla por defecto sigue el enfoque **"Clean as You Code"**: el semáforo solo evalúa el **código nuevo** de cada PR. Lo antiguo se mejora de a poco.
- **Coverage: sin datos**, porque el pipeline no le envía el informe de Jest.

**Hallazgos y correcciones**, rama `fix/sonarcloud`:

- **⬛ Blocker · Token de GitHub en `.npmrc`.** Ni secret scanning, ni CodeQL, ni Snyk lo detectaron. El propio README del proyecto recomienda excluir `.npmrc` en el `.gitignore`. Corrección: `git rm .npmrc` y agregar `.npmrc` al `.gitignore`.
- **🟠 High · `COPY . .` copia todo a la imagen**, incluidos los secretos. Corrección: un archivo `.dockerignore`:

    ```
    .git
    .github
    .husky
    node_modules
    coverage
    .npmrc
    credentials.yml
    *.log
    ```

- **🟡 Medium ×8 · `npm install` en los workflows.** No respeta las versiones exactas del lock y permite que las librerías ejecuten scripts al instalarse. Corrección, en `pull_request.yml` y `reusable-workflow.yml`, con **Ctrl + H → Reemplazar todo**: `run: npm install` → `run: npm ci --ignore-scripts`. Como pedir *"esta leche, este lote exacto"* en vez de *"compra leche"*.
- **⚪ Low · El contenedor corre como root.** Corrección en el Dockerfile: `COPY --chown=node:node . .` y `USER node`. Como la tarjeta de hotel que abre solo tu habitación.
- **⚪ Low · Express revela su versión.** Corrección: `app.disable('x-powered-by');`. Como quitar de la puerta el letrero con la marca de la cerradura.

Resultado: **de 13 a 2.** Los dos restantes eran *Security Hotspots* (*"make sure it is safe here"*): SonarCloud no puede saber si son peligrosos y pide revisión humana. Se marcaron como **Accept** con su justificación escrita: el `.dockerignore` excluye los secretos, y la plantilla Pug ya es fija. **Aceptar un riesgo sin explicar por qué es como firmar sin leer.**

## Resultado final

```
🔍 CodeQL          4 → 0
🔑 Secret scanning 0 alertas, pero había 2 tokens (credentials.yml y .npmrc), ambos eliminados
🔔 Dependabot     66 → 49  (sin críticas)
🛡️ Snyk           44 → 0
☁️ SonarCloud     13 → 0   (11 corregidos y 2 revisados)
```

Versiones: **1.2.0** (función `sum` y correcciones de CodeQL) y **1.2.1** (correcciones de SonarCloud). Ambas son correcciones retrocompatibles o funcionalidades nuevas, según Semantic Versioning.

## Reflexión

- **Ninguna herramienta lo encuentra todo.** El token de `.npmrc` solo lo vio SonarCloud; las contraseñas de `insecure-2-object.ts`, ninguna. Por eso se combinan varias, y la revisión humana sigue siendo necesaria.
- **Leer los resultados con criterio.** *"Up to date"*, *"No secrets found"* y *"Passed"* parecían buenas noticias, y ninguna lo era del todo.
- **Buscar la causa de fondo.** Una imagen antigua y dos dependencias sin uso explicaban 44 vulnerabilidades.
- **Las pruebas protegen las correcciones.** Sin ellas, `npm audit fix` habría roto el proyecto sin que nadie lo notara.
- **Seguridad dentro del pipeline (DevSecOps).** CodeQL, Snyk y SonarCloud revisan cada PR antes de que entre a `master`: es CI aplicado a la seguridad.
- **Borrar un secreto no basta.** Queda en el historial de Git; hay que revocarlo.
