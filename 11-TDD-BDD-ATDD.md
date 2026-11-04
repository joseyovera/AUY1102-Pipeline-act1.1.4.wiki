# 11 · TDD, BDD y ATDD

**Actividad 2.2.2** · Implementar una función que suma dos números aplicando tres metodologías guiadas por pruebas.

## Las tres metodologías

```
TDD   → primero la PRUEBA, después el código           (lo usa el programador)
BDD   → el comportamiento escrito en lenguaje natural   (lo entiende todo el equipo)
ATDD  → pruebas de aceptación definidas con el cliente  (lo valida el cliente)
```

**Analogía: encargar una torta.** 🎂 En **TDD**, el pastelero prepara primero la lista de verificación ("debe pesar 1 kg") y después hornea hasta cumplirla. En **BDD**, esa lista se escribe en un lenguaje que todos entienden: *"Dado que pido chocolate, cuando la corto, entonces es de chocolate por dentro"*. En **ATDD**, el cliente participa en escribir la lista: *"la acepto si dice Feliz cumpleaños"*.

Rama de trabajo: `feature/tdd-bdd-atdd`.

## 1. TDD con Jest

TDD sigue un ciclo de tres colores:

```mermaid
flowchart LR
    R["🔴 RED<br/>escribir la prueba<br/>(falla)"] --> G["🟢 GREEN<br/>escribir el código mínimo<br/>(pasa)"]
    G --> B["🔵 REFACTOR<br/>mejorar el código<br/>(sigue en verde)"]
    B --> R
```

**Paso 1, 🔴 RED:** se creó primero `test/sum.test.js`, sin el código:

```javascript
const assert = require('assert');
const sum = require('../src/sum');

describe('Sum Function', function() {
  it('should return the sum of two numbers', function() {
    assert.strictEqual(sum(1, 2), 3);
  });
});
```

```
npm run test:unit
```

Resultado: `Test Suites: 1 failed`. El archivo no pudo cargarse (*Cannot find module '../src/sum'*), porque el código todavía no existía. **La prueba describe lo que el código debe hacer antes de que exista.**

**Paso 2, 🟢 GREEN:** se creó `src/sum.js`:

```javascript
function sum(a, b) {
  return a + b;
}

module.exports = sum;
```

Resultado: **13 archivos y 25 pruebas en verde.**

**Paso 3, 🔵 REFACTOR:** con una función de una línea no había nada que mejorar.

**Observación:** `sum("1", 2)` devuelve `"12"` en JavaScript, porque une los textos en vez de sumarlos. La prueba no lo detecta. En TDD, el siguiente ciclo sería escribir una prueba nueva 🔴 para ese caso. ESLint también lo advierte con la regla `restrict-plus-operands`.

## 2. BDD con Cucumber

**Paso 1:** instalar Cucumber como dependencia de desarrollo:

```
npm install --save-dev @cucumber/cucumber
```

**Paso 2:** crear la carpeta `features` en la raíz del proyecto y, dentro, `sum.feature`. Ojo: la guía dice `sum.features`, pero la extensión correcta es **`.feature`**, en singular.

```gherkin
Feature: Sum Function
  Scenario: Add two numbers
    Given I have numbers 1 and 2
    When I sum the numbers
    Then the result should be 3
```

Este lenguaje se llama **Gherkin**: *Dado* que tengo 1 y 2 → *Cuando* los sumo → *Entonces* el resultado es 3. Cualquier persona puede leerlo, aunque no programe.

**Paso 3:** conectar cada frase con código en `features/step_definitions/sum.steps.js`:

```javascript
const { Given, When, Then } = require('@cucumber/cucumber');
const assert = require('assert');
const sum = require('../../src/sum');

let a, b, result;

Given('I have numbers {int} and {int}', function (int1, int2) {
  a = int1;
  b = int2;
});

When('I sum the numbers', function () {
  result = sum(a, b);
});

Then('the result should be {int}', function (expectedResult) {
  assert.strictEqual(result, expectedResult);
});
```

`{int}` es un espacio para un número: Cucumber toma el `1`, el `2` y el `3` de la frase y se los pasa a la función.

```
npx cucumber-js
```

Resultado: **1 escenario y 3 pasos en verde.** Cada `.` del resultado es un paso que pasó; uno fallido se vería como `F`.

## 3. ATDD con Cucumber

Se agregó una prueba de aceptación de un **registro de usuario**, en `features/acceptance.feature`:

```gherkin
Feature: User Registration
  Scenario: Successful registration
    Given I am on the registration page
    When I enter valid registration details
    Then I should see a confirmation message
```

Sus pasos van en `features/step_definitions/acceptances.steps.js`.

```
npx cucumber-js
```

Resultado: **2 escenarios y 6 pasos en verde.**

**Observación crítica: un "falso verde".** Los pasos de `acceptances.steps.js` están **vacíos**: solo tienen comentarios (*"Simulate..."*), y la comprobación es `assert.strictEqual(true, true)`, que **siempre pasa**. En el proyecto no existe una página de registro, así que es solo una plantilla. Es como un inspector que firma *"revisado"* sin entrar al edificio. En la práctica, ATDD funciona así: el cliente y el equipo escriben el `.feature`, la prueba falla 🔴 porque la funcionalidad no existe, y el equipo programa hasta que pasa 🟢.

**Otra observación:** los archivos de la guía están en JavaScript, mientras que el proyecto usa TypeScript. Funcionan, pero ESLint los marca.

## Archivos creados

```
features/
├── step_definitions/
│   ├── sum.steps.js
│   └── acceptances.steps.js
├── sum.feature
└── acceptance.feature
src/sum.js
test/sum.test.js
```

## Reflexión

- **TDD, detección temprana:** la prueba existe antes que el código. El error aparece incluso antes de escribir la primera línea.
- **BDD, comunicación:** `sum.feature` lo entiende cualquiera. Es documentación viva que el cliente puede leer y aprobar.
- **ATDD, cumplir lo que pidió el usuario:** la prueba de aceptación es un acuerdo: *"si esto pasa, el trabajo está listo"*. Pero una prueba vacía da un falso verde.

Los tres usan el ciclo **prueba primero → código → verde**, pero suben de nivel: TDD prueba **piezas**, BDD prueba **comportamientos** y ATDD prueba **requisitos del cliente**.
