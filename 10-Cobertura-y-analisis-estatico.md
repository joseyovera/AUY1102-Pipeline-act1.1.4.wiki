# 10 · Cobertura y análisis estático

**Actividad 2.1.4** · Medir qué parte del código está probada y revisar la calidad del código con ESLint.

Los pasos de clonar, instalar y ejecutar las pruebas son los mismos de la [página 09](09-Pruebas-unitarias).

## Tres herramientas que se complementan

```mermaid
flowchart TB
    Q[Calidad del software]
    Q --> T["Pruebas unitarias<br/>¿funciona?"]
    Q --> C["Cobertura<br/>¿cuánto se probó?"]
    Q --> E["Análisis estático (ESLint)<br/>¿está bien escrito?"]
```

**Analogía:** las pruebas son **probar el plato**, la cobertura es saber **cuántos platos del menú se probaron** y ESLint es **revisar la receta** buscando errores de escritura, sin cocinar.

## Parte 1: Cobertura de pruebas

La **cobertura** mide qué porcentaje del código se ejecuta durante las pruebas. Como un guardia que hace su ronda: *¿por cuántas salas pasó?*

- **% Stmts:** instrucciones ejecutadas.
- **% Branch:** caminos de los `if` probados (el "sí" y el "no").
- **% Funcs:** funciones llamadas al menos una vez.
- **% Lines:** líneas ejecutadas.

### ⚠️ Ajuste a la guía: no usar nyc

La guía propone instalar `nyc` y cambiar el script a `"test:unit": "nyc npm run test"`. **No funciona** con este proyecto: apunta a un script `test` que no existe, y aun corrigiéndolo, `nyc` marca **0%** porque no logra medir el código que ejecuta Jest. El proyecto **ya trae** su propio comando de cobertura, que usa Jest:

```
npm run test:coverage
```

Para ver el informe visual, línea por línea:

```
start coverage\lcov-report\index.html
```

### Resultados

- **Total del proyecto: cerca del 48%** de las líneas. 🔴
- `src/report` (el informe de la actividad 1.4.2): **100%**. 🟢
- `number-value-object` y `string-value-object`: **100%**. 🟢
- `enum-value-object`: **83%**. Falta probar un camino de un `if` (línea 11). 🟡
- `date-value-object`: **6,66%**, con **0 de 7 funciones** probadas. No existe una carpeta de pruebas para fechas. 🔴
- `src/quality`: **0%**. Son los archivos inseguros de ejemplo. 🔴

**Conclusión:** que las 24 pruebas pasen **no significa** que el código esté bien probado. Cubren solo la mitad. La cobertura muestra **dónde faltan pruebas**: aquí, en `date-value-object.ts`.

La carpeta `coverage` se genera en cada ejecución, así que se agregó al `.gitignore` para no guardarla en Git.

## Parte 2: Análisis estático con ESLint

El **análisis estático** revisa el código **sin ejecutarlo**, buscando errores, malas prácticas y desorden.

### ⚠️ Ajuste a la guía: no reinstalar ESLint

La guía pide `npm install eslint --save-dev` y `npx eslint --init`. **No se ejecutaron**: instalarían ESLint 9, que usa otro formato de configuración, y el proyecto ya trae ESLint 8 configurado en `.eslintrc.json`.

### Paso 1: ESLint antes del cambio

```
npx eslint .
```

Aparecen varios `Parsing error: "parserOptions.project"...`. ESLint **no podía leer los archivos de prueba**, porque `tsconfig.eslint.json` solo incluía la carpeta `src`. Como un revisor de ortografía al que le dieron solo la mitad del libro.

### Paso 2: Incluir la carpeta test

En `tsconfig.eslint.json` se agregó `"test/**/*"`:

```json
{
  "extends": "./tsconfig.json",
  "include": ["src/**/*", "jest.config.ts","test/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

> ⚠️ **Error cometido y aprendizaje:** el contenido se pegó primero en `tsconfig.json`, que tiene un nombre casi igual. Ese archivo quedó "extendiéndose a sí mismo" (`Circularity detected`), y ESLint se quedó **sin memoria** (`JavaScript heap out of memory`). Se revisó con `git status` y se revirtió con `git restore tsconfig.json`.

### Paso 3: Separar el ruido de Windows

Al ejecutar ESLint de nuevo aparecieron **534 problemas**, casi todos con el símbolo `␍`. Es el **fin de línea de Windows** (`CRLF`): Git lo agrega al clonar en Windows, y Prettier exige el estilo Linux (`LF`). Son errores "falsos", que dependen del computador y no del código.

Para verlos sin ese ruido:

```
npx eslint . --rule "prettier/prettier: [error, {endOfLine: auto}]"
```

Resultado: **127 problemas reales.**

### Hallazgos

- **Formato (~89):** faltan punto y coma en casi todos los archivos de prueba. 📌 El archivo nuevo `isDifferentThan.test.ts` tiene **0 errores de formato**: es parte de lo que lo hace "mejorado".
- **Nombres de archivo (17):** la regla exige minúsculas con guiones (`is-bigger-than.test.ts`). El proyecto mezcla estilos.
- **Importar mocks directamente (11):** las pruebas importan desde `__mocks__`, algo que Jest no recomienda.
- **Malas prácticas (~6):** `githubToken` declarado y sin usar en `src/index.ts`, y además es un token escrito en el código; el parámetro `max` de `IntegerMother` nunca se usa; clases *Mother* con solo métodos estáticos; `@faker-js/faker` declarado en el lugar equivocado del `package.json`.
- **Archivos de `coverage` (3):** ESLint no debería revisarlos.

**92 de los 127** se pueden corregir automáticamente con `npx eslint . --fix`.

## Reflexión

- **Detección temprana:** ESLint encontró una variable sin usar y un token expuesto **sin ejecutar el código**. Las pruebas no los habrían detectado, porque el código funciona.
- **Documentación viva:** las pruebas documentan **qué hace** el código; las reglas de ESLint documentan **cómo debe escribirse**.
- **Refactorizar con confianza:** con 6,66% de cobertura, refactorizar `date-value-object.ts` sería arriesgado; con 100%, `number-value-object.ts` es seguro.
- **Mejor diseño:** los parámetros sin usar y las clases con solo métodos estáticos son señales de un diseño mejorable.

**Lección principal:** las 24 pruebas pasaban, pero cubrían la mitad del código, y había 127 problemas de calidad. Pruebas, cobertura y análisis estático se complementan: cada una ve algo que las otras no.

## Cambios guardados en el repositorio

Rama `test/calidad-software`, unida a `master` con un Pull Request y luego borrada:

- `test/value-object/primitives/NumberValueObject/isDifferentThan.test.ts`
- `tsconfig.eslint.json`
- `.gitignore` (se agregó `coverage`)

La versión se mantuvo en **1.1.1**: agregar pruebas o configuración no cambia lo que hace el programa para sus usuarios.
