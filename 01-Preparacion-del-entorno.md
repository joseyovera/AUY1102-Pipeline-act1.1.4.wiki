# 01 · Preparación del entorno

## Qué se necesita

- **Visual Studio Code**, con la terminal en **PowerShell**.
- **Git** instalado en Windows.
- Una **cuenta de GitHub**.

## Paso 1: Verificar que Git está instalado

```
git --version
```

Si responde algo como `git version 2.54.0.windows.1`, Git está listo. Si dice que no existe, se descarga desde [git-scm.com](https://git-scm.com/download/win), se instala con las opciones por defecto y **se reinicia VS Code**.

## Paso 2: Configurar la identidad

Git anota **quién** hizo cada cambio. Se configura una sola vez por computador:

```
git config --global user.name "joseyovera"
git config --global user.email "correo-de-github@ejemplo.com"
```

El correo debe ser **el mismo de la cuenta de GitHub**, para que GitHub reconozca los commits como propios.

Para verificar:

```
git config --global --list
```

## Tips

- Para no mezclar proyectos, se abre una **ventana nueva** de VS Code con **Ctrl + Shift + N**.
- La terminal integrada se abre con **Ctrl + ñ**. Hay que revisar que diga **powershell** a la derecha.
- Conviene guardar los repositorios en una ruta **sin tildes ni espacios**, por ejemplo `D:\Trabajos-con-Github`.

## Lo aprendido

- `--global` significa que la configuración aplica a **todo el computador**, no a un solo proyecto.
- Sin nombre y correo configurados, Git no deja hacer commits.
