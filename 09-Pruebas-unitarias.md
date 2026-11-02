# 09 · Pruebas unitarias con Jest

**Actividad 2.1.2** · Ejecutar las pruebas del proyecto, agregar un archivo de pruebas mejorado y reflexionar sobre su importancia.

## ¿Qué es una prueba unitaria?

Una **prueba unitaria** revisa **una pieza pequeña del código por separado**, por ejemplo una sola función, y comprueba que entregue el resultado esperado.

**Analogía: construir con Lego.** 🧱 Antes de armar la nave, revisas **cada pieza por separado**. Si una viene chueca, la detectas al tiro, y no cuando la nave ya está armada.

## Paso 1: Preparar Node.js

Las pruebas necesitan **Node.js** y **npm**, que viene incluido con Node.

1. Descargar el instalador **LTS** desde [nodejs.org](https://nodejs.org), con el botón **Windows Installer (.msi)**.
2. Instalar con **Next** en todo, **sin marcar** "Tools for Native Modules".
3. Cerrar **todas** las ventanas de VS Code y abrirlo de nuevo.

**Problemas encontrados y su solución:**

- **`node` no se reconoce**, aunque esté instalado. La terminal no tenía la ruta actualizada. Se verificó la instalación y se recargaron las rutas:

    ```
    Test-Path "C:\Program Files\nodejs\node.exe"
    $env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
    ```

- **`npm` bloqueado:** *"la ejecución de scripts está deshabilitada en este sistema"*. PowerShell bloquea los scripts `.ps1` por defecto. Se permitió solo para el usuario, una sola vez:

    ```
    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
    ```

Verificación final:

```
node -v
npm -v
```

## Paso 2: Instalar las dependencias

```
cd D:\Trabajos-con-Github\AUY1102-Pipeline-act1.1.4-1
npm i
```

`npm i` lee el `package.json` (la "lista de compras" del proyecto) y descarga las librerías en la carpeta `node_modules`: cerca de 1.600 paquetes.

Avisos que aparecen y **no son errores**:

- `npm warn deprecated`: librerías antiguas.
- **82 vulnerabilities:** librerías con fallas de seguridad conocidas. ⚠️ No ejecutar `npm audit fix --force`, porque actualiza a versiones incompatibles y rompe el proyecto.
- `npm i` modifica el `package-lock.json` cuando npm es más nuevo. Ese cambio no se guarda: `git restore package-lock.json`.

## Paso 3: Explorar las carpetas de pruebas

```
test/
├── mother-object/          → "fábricas" de datos de prueba
│   ├── MotherCreator.ts
│   ├── IntegerMother.ts    → genera números al azar
│   └── WordMother.ts       → genera palabras al azar
├── value-object/primitives/
│   ├── NumberValueObject/  → pruebas de números
│   ├── StringValueObject/  → pruebas de textos
│   └── EnumValueObject/    → pruebas de listas de opciones
└── report/                 → pruebas del informe (actividad 1.4.2)
```

- **Mother Object:** patrón que **fabrica** datos de prueba en vez de escribirlos a mano. Como una máquina de dulces sorpresa: cada vez entrega un valor distinto.
- **Value Object:** objeto que representa un valor, como una edad o un nombre, y sabe compararse.

Las tres palabras clave de una prueba con Jest:

- `describe(...)`: agrupa pruebas relacionadas, como un **capítulo**.
- `it(...)`: **una prueba**. Se lee como una frase: *"it should return true if..."*.
- `expect(...).toBe(...)`: la **comprobación**: *"espero que el resultado sea..."*.

## Paso 4: Ejecutar las pruebas

```
npm run test:unit
```

Resultado: **11 archivos y 20 pruebas, todas en verde.**

El texto rojo con `ENOTFOUND api.example.com` **no es una prueba fallida**. Es un mensaje que imprime `src/index.ts` al intentar conectarse a una dirección de ejemplo que no existe.

## Paso 5: Agregar el archivo de pruebas mejorado

Se creó `isDifferentThan.test.ts` en `test/value-object/primitives/NumberValueObject/` y se ejecutaron de nuevo las pruebas:

```
npm run test:unit
```

Resultado: **12 archivos y 24 pruebas, todas en verde.** ✅

**Observación crítica sobre el archivo "mejorado":**

- **Repite** el bloque *"equals to"*, que ya existía en `equalsTo.test.ts`. Lo nuevo es *"is different from"*.
- **No existe** un método `isDifferentThan`: la prueba solo niega `equalsTo` con `!`.
- **Puede fallar al azar:** compara dos números aleatorios entre 0 y 99.999 asumiendo que son distintos. Hay 1 probabilidad en 100.000 de que coincidan. Es una **prueba inestable** (*flaky test*).

## Reflexión

```mermaid
flowchart LR
    P[Pruebas unitarias] --> A[Detección temprana<br/>de errores]
    P --> B[Documentación viva]
    P --> C[Refactorizar<br/>con confianza]
    P --> D[Mejor diseño<br/>de código]
```

**Detección temprana de errores:** si alguien rompe `equalsTo`, las pruebas fallan en segundos, antes de que el error llegue a los usuarios. Es la misma idea del pipeline CI.

**Documentación viva:** el título *"should return true if the values are the same"* explica qué hace el código sin leerlo. Y si el código cambia y la prueba no, la prueba falla y avisa. Un manual en Word puede quedar desactualizado sin que nadie lo note.

**Refactorizar con confianza:** refactorizar es reescribir el código sin cambiar lo que hace. Con 24 pruebas en verde, si al terminar siguen en verde, no se rompió nada. Como cambiar las cañerías con un medidor de presión conectado.

**Mejor diseño de código:** para probar una pieza por separado, el código debe estar dividido en piezas pequeñas e independientes. `src/index.ts` se conecta a internet dentro de la función, y por eso es difícil de probar.
