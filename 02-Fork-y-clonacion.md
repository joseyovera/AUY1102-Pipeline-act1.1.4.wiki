# 02 · Fork y clonación

## ¿Qué es un fork?

Un **fork** es una **copia completa de un repositorio ajeno, guardada en mi propia cuenta de GitHub**. Trae el código, el historial y las ramas. La copia es mía: puedo cambiar lo que quiera sin afectar el original.

**Analogía:** el cuaderno de recetas de la abuela. No puedo rayarlo, así que le saco una **fotocopia** (el fork) y anoto mis cambios en ella. Si mi receta queda muy buena, se la **propongo** a la abuela: eso es un **Pull Request**.

```mermaid
flowchart TB
    O["Duoc / AUY1102-Pipeline<br/>(original, solo lectura)"] -- FORK<br/>GitHub a GitHub --> F["joseyovera / AUY1102-Pipeline-act1.1.4<br/>(mi copia)"]
    F -- CLONE<br/>GitHub a mi PC --> L["D:\Trabajos-con-Github<br/>(VS Code)"]
```

## Paso 1: Hacer el fork

1. Entrar a [AUY1102-Pipeline](https://github.com/Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline).
2. Presionar **Fork**, arriba a la derecha.
3. Elegir mi cuenta como **Owner** y darle un nombre: `AUY1102-Pipeline-act1.1.4`.
4. **Desmarcar** "Copy the master branch only", para que se copien todas las ramas.
5. Presionar **Create fork**.

## Paso 2: Clonar en VS Code

1. En mi fork, botón verde **Code** → pestaña **HTTPS** → copiar la URL.
2. En VS Code, **Ctrl + Shift + G** → **Clonar repositorio** → pegar la URL.
3. Elegir la carpeta `D:\Trabajos-con-Github` y abrir el repositorio.

También se puede clonar desde la terminal:

```
git clone https://github.com/joseyovera/AUY1102-Pipeline-act1.1.4.git
```

## Paso 3: Ver las ramas

```
git branch -a
```

Muestra las ramas locales y, con `-a` (*all*), también las de GitHub, que aparecen como `remotes/origin/...`. El asterisco `*` marca la rama actual.

## Lo aprendido

- **Fork** copia de GitHub a GitHub. **Clone** copia de GitHub a mi computador.
- El fork es necesario porque en el repositorio de Duoc **no tengo permiso para hacer push**.
- Si se clona dos veces en la misma carpeta, VS Code crea otra con `-1` al final.
