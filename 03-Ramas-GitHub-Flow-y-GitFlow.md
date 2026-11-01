# 03 · Ramas: GitHub Flow y GitFlow

## ¿Qué es una rama?

Una **rama** es una línea de trabajo independiente. Permite hacer cambios sin tocar la rama principal (`master`) hasta que estén listos.

**Analogía:** un informe grupal. El documento final es `master`. Cada integrante escribe su parte en un **borrador propio** (su rama), pide que se lo revisen (**Pull Request**) y recién entonces se pega al informe final (**merge**).

## Ramas encontradas en el repositorio

```
master                  → rama principal
feat/act1.1.4 ... (7)   → una rama por actividad
feature/generate-report → otra funcionalidad
dependabot/... (5)      → robot que actualiza librerías
snyk-... (2)            → herramienta que corrige vulnerabilidades
```

## GitFlow vs GitHub Flow

**GitFlow** usa varias ramas permanentes: `master`, `develop`, `feature/*`, `release/*` y `hotfix/*`.

**GitHub Flow** es más simple: solo `master` y ramas cortas que entran por Pull Request.

```mermaid
%%{init: {"gitGraph": {"mainBranchName": "master"}}}%%
gitGraph
    commit id: "inicio"
    branch feat/nueva
    checkout feat/nueva
    commit id: "cambio 1"
    commit id: "cambio 2"
    checkout master
    merge feat/nueva id: "PR aprobado"
    commit id: "sigue master"
```

**Analogía:** GitFlow es una autopista con varias pistas (desarrollo, versiones, emergencias). GitHub Flow es una calle principal con pasajes que entran y salen.

## Conclusión

En el repositorio **no existen** `develop`, `release/*` ni `hotfix/*`, así que **no es GitFlow**. Usa **GitHub Flow**, también llamado *feature branching*. El archivo `docs/CONTRIBUTING.md` lo confirma: pide usar una *feature branch* y abrir un Pull Request para cada cambio.

## Comandos útiles

```
git checkout nombre-rama      # cambiarse a una rama existente
git checkout -b nueva-rama    # crear una rama nueva y cambiarse a ella
git branch                    # ver ramas locales
```

Al cambiar de rama, los archivos de la carpeta cambian. No se borran: siguen guardados en su rama.
