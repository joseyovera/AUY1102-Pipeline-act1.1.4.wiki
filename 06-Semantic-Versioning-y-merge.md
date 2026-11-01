# 06 · Semantic Versioning y merge

**Actividad 1.2.2** · Completar el flujo de colaboración y numerar la versión.

## El flujo completo

```mermaid
flowchart LR
    A[Fork] --> B[Clone] --> C[Branch] --> D[Commit] --> E[Push] --> F[Pull Request] --> G[Merge] --> H[Versión]
```

Los primeros pasos ya se habían hecho en la página 05. Faltaban la **versión** y el **merge**.

## ¿Qué es Semantic Versioning?

Una regla para numerar versiones con tres números: **MAYOR.MENOR.PARCHE**.

```
   1   .   0   .   0
   │       │       └─ PATCH: corrijo un error            → 1.0.1
   │       └───────── MINOR: agrego algo nuevo y compatible → 1.1.0
   └───────────────── MAJOR: cambio que rompe lo anterior  → 2.0.0
```

**Analogía: un celular.** PATCH es *"se arregló la batería"*, MINOR es *"ahora tiene modo oscuro"* y MAJOR es *"el cargador antiguo ya no sirve"*. Cuando sube un número, los de su derecha vuelven a 0.

## Paso 1: Subir la versión

En `package.json` se cambió `"version": "1.0.0"` por `"version": "1.0.1"`. Es un **PATCH**, porque el cambio en el README no agrega funcionalidades ni rompe nada.

```
git status
git add package.json
git commit -m "chore: bump version to 1.0.1"
git push
```

El prefijo `chore:` se usa para tareas de mantenimiento.

## Paso 2: Describir bien el PR

El PR se actualizó solo con el nuevo commit. Se completó la descripción y se marcaron **solo las casillas que corresponden**. Marcar *Breaking change* habría contradicho la versión 1.0.1, porque un cambio que rompe algo exige subir a 2.0.0.

## Paso 3: Merge

**Merge pull request → Confirm merge.** GitHub permitió unir aunque los checks estaban en rojo, porque el repositorio **no tiene reglas de protección de rama** (*branch protection rules*). Es una mejora a proponer.

## Paso 4: Actualizar y limpiar

```
git checkout master
git pull
git branch -d prueba-pipeline
git push origin --delete prueba-pipeline
```

`git pull` es lo contrario de `push`: **descarga** los cambios de GitHub. "Fast-forward" significa que Git solo tuvo que adelantar la rama.

## Lo aprendido

- La versión **comunica** qué tipo de cambio se hizo.
- La descripción del PR debe ser **coherente** con la versión.
