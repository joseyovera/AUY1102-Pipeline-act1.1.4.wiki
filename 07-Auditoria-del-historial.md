# 07 · Auditoría del historial

**Actividad 1.3.2** · Descubrir qué estrategia de versionamiento usa el repositorio de Duoc.

## Paso 1: Clonar el original (solo para mirar)

```
cd D:\Trabajos-con-Github
git clone https://github.com/Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline.git
cd AUY1102-Pipeline
```

## Paso 2: Ver el historial como un mapa

```
git log --oneline --graph --decorate --all
```

- `--oneline`: un commit por línea.
- `--graph`: dibuja las ramas con líneas.
- `--decorate`: muestra nombres de ramas y tags.
- `--all`: incluye todas las ramas.

**Cómo leerlo, como un mapa del metro:** `*` es un commit, `|` es la línea de master, `|\` es una rama que sale y `|/` es una rama que vuelve. Se lee de arriba (lo más nuevo) hacia abajo.

## Hallazgos

**Commits:** 83 en total, 72 en `master` y solo 7 directos a `master`. El resto entró por Pull Request. Los mensajes siguen **Conventional Commits**: 40 `feat:`, 17 `fix:` y 11 `build:`.

**Ramas (16 además de master):** 8 de funcionalidades (`feat/` y `feature/`), 5 de Dependabot, 2 de Snyk y **ninguna** `hotfix/` ni `bugfix/`.

**Versiones:** tags `v1.0.0` y `v1.1.0`.

**Pull Requests:** 31 abiertos y 74 cerrados. Solo 13 se integraron: 6 de funcionalidades, 6 de Dependabot y 1 de un colaborador externo desde un fork. La mayoría de los demás son PRs de alumnos enviados al original.

**Malas prácticas detectadas:** mensajes poco claros (`mod: file`), el mismo commit repetido 6 veces (`feat: sql inyection`), 3 PRs de la misma rama el mismo día, prefijos mezclados (`feat/` y `feature/`) y ramas que no se borran después del merge.

## Conclusión: ¿qué estrategia usa?

```
❌ Trunk-Based Development → casi todo entra por PR, no directo a master
✅ Feature Branch          → ramas feat/ + Pull Requests
❌ Short-Lived Branches    → no hay hotfix/ y las ramas no se borran
❌ GitFlow                 → no hay develop ni release/
```

El repositorio usa **Feature Branch**, complementado con Conventional Commits, Semantic Versioning con tags y bots de actualización automática.

## Recomendaciones

1. Unificar el prefijo de ramas: siempre `feature/` o siempre `feat/`.
2. Borrar las ramas después del merge.
3. Revisar o cerrar los PRs abiertos, en especial los de seguridad.
4. Escribir mensajes de commit claros y no repetirlos.
5. Proteger `master` para que no se pueda unir con checks en rojo.
