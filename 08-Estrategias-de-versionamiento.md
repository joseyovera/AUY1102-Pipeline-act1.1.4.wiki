# 08 · Estrategias de versionamiento en la práctica

**Actividad 1.4.2** · Aplicar Trunk-Based Development, Feature Branch y Short-Lived Branches en mi fork.

## Ajustes a la guía

- La guía dice `main`, pero este repositorio usa **`master`**.
- Todo se hizo en **mi fork**, porque en el original no tengo permiso de push.

## El ciclo que se repite en las tres estrategias

```mermaid
flowchart LR
    A[master actualizado] --> B[crear rama] --> C[cambio] --> D[commit + push] --> E[PR] --> F[merge] --> G[borrar rama]
```

**Analogía: una cocina con tres tipos de pedidos.** Trunk-Based es un ajuste mínimo, como *"agrégale sal"*. Feature Branch es un plato nuevo que se prepara aparte y se prueba antes de agregarlo a la carta. Short-Lived (hotfix) es una emergencia que se arregla al tiro.

## Comandos base

Antes de cada estrategia, partir desde `master` actualizado:

```
git checkout master
git pull origin master
git checkout -b NOMBRE-RAMA
```

Al terminar cada una, borrar la rama en el computador y en GitHub:

```
git checkout master
git pull origin master
git branch -d NOMBRE-RAMA
git push origin --delete NOMBRE-RAMA
```

No se puede borrar la rama en la que uno está parado, por eso primero se vuelve a `master`.

## 1. Trunk-Based Development 🚂

**Rama:** `update-readme`

**Cambio:** se agregó una sección *Development setup* al `README.md`, con los pasos para instalar Node.js y Git, clonar, instalar dependencias y ejecutar lint y pruebas.

```
git add README.md
git commit -m "Add development setup instructions to README"
git push origin update-readme
```

Es un cambio **pequeño y seguro** que se une a la rama principal en minutos.

## 2. Feature Branch 🌿

**Rama:** `feature/generate-report`

**Cambio:** una funcionalidad que genera un informe de los datos procesados. Recibe una lista de números y devuelve el total, la suma, el promedio, el mínimo y el máximo.

- `src/report/generate-report.ts`: la funcionalidad.
- `test/report/generateReport.test.ts`: 2 pruebas unitarias, una con datos y otra con una lista vacía.
- `package.json`: versión **1.0.1 → 1.1.0** (MINOR, por ser una funcionalidad nueva y compatible).

```
git add .
git commit -m "Implement report generation feature"
git push origin feature/generate-report
```

**Problema encontrado:** el push fue **rechazado** (*non-fast-forward*), porque el fork ya tenía una rama con ese nombre, copiada de otra alumna. Se solucionó borrando la rama antigua del fork y subiendo la nueva:

```
git push origin --delete feature/generate-report
git push origin feature/generate-report
```

**Segundo problema:** al cambiar la rama base, GitHub volvió a poner el repositorio de Duoc como destino, y el PR (#106) se envió al original. Se **cerró sin merge** y se creó de nuevo con el link seguro `.../compare/master...feature/generate-report`.

La guía pide **solicitar revisión**. En un equipo se agrega a un compañero en *Reviewers*; uno no puede revisarse a sí mismo.

## 3. Short-Lived Branches 🚑

**Rama:** `hotfix/deploy-script-typo`

**Cambio:** en `.github/workflows/reusable-workflow.yml` se corrigió `Re-usable Workflow` por `Reusable Workflow`. Versión **1.1.0 → 1.1.1** (PATCH, por ser una corrección).

```
git add .
git commit -m "Fix typo in deployment script"
git push origin hotfix/deploy-script-typo
```

## Resultado final

```
git log --oneline --graph -12
```

```mermaid
%%{init: {"gitGraph": {"mainBranchName": "master"}}}%%
gitGraph
    commit id: "PR #46 (Duoc)"
    branch prueba-pipeline
    commit id: "docs: prueba"
    commit id: "1.0.1"
    checkout master
    merge prueba-pipeline id: "PR #1"
    branch update-readme
    commit id: "setup README"
    checkout master
    merge update-readme id: "PR #2"
    branch feature/generate-report
    commit id: "informe 1.1.0"
    checkout master
    merge feature/generate-report id: "PR #3"
    branch hotfix/deploy-script-typo
    commit id: "typo 1.1.1"
    checkout master
    merge hotfix/deploy-script-typo id: "PR #4"
```

Cuatro ramas que **salieron y volvieron** a `master` por PR, y que se borraron después. La versión pasó de **1.0.0 a 1.1.1**.

## Lo aprendido

- Las tres estrategias comparten el mismo ciclo. Cambian el **tamaño** y la **urgencia** del cambio.
- Borrar las ramas después del merge mantiene el repositorio ordenado.
- Siempre hay que **revisar el destino del PR** cuando se trabaja con un fork.
