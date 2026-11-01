# 05 · Probar el pipeline: rama, commit, push y PR

**Actividad 1.1.4, paso 4** · Ver el pipeline ejecutándose en GitHub.

## Paso 1: Activar Actions en el fork

GitHub deja **apagadas** las Actions en los forks por seguridad. En la pestaña **Actions** se presiona **"I understand my workflows, go ahead and enable them"**.

CodeQL aparece como *Disabled*, porque GitHub desactiva en los forks los workflows con horario programado.

## Paso 2: Crear una rama

```
git checkout master
git checkout -b prueba-pipeline
```

## Paso 3: Hacer un cambio, commit y push

Se agregó una línea al final de `README.md` y se guardó.

```
git status
git add README.md
git commit -m "docs: prueba de pipeline"
git push -u origin prueba-pipeline
```

**Analogía: enviar una encomienda.**

- `git status`: revisar qué hay para enviar.
- `git add`: meter el objeto en la caja.
- `git commit`: cerrar la caja y ponerle una etiqueta con el mensaje.
- `git push`: enviar la caja a GitHub. El `-u` hace que después baste con `git push`.

VS Code marca las líneas cambiadas con colores junto al número de línea: verde para lo nuevo y azul para lo modificado.

## Paso 4: Abrir el Pull Request

Se abrió el PR desde el link que entrega la terminal después del push.

> ⚠️ **Cuidado:** GitHub suele proponer como destino el **repositorio original de Duoc**. Hay que cambiar **base repository** a mi fork. La forma más segura es usar directamente este formato de link:
> `https://github.com/joseyovera/AUY1102-Pipeline-act1.1.4/compare/master...NOMBRE-RAMA`

El texto del PR se llenó solo, gracias a la plantilla `.github/pull_request_template.md`.

## Paso 5: Resultado del pipeline

Al abrir el PR se activaron los 2 jobs de `pull_request.yml`, y **ambos fallaron** ❌:

- **lint:** encontró 7 errores de estilo en `src/index.ts`, como comillas dobles en vez de simples y espacios de más.
- **test:** probablemente por usar **Node 14**, muy antiguo para las librerías actuales del proyecto. Con Node 22, las 18 pruebas pasan.

```mermaid
flowchart LR
    PR[Mi PR] --> L[lint ❌]
    PR --> T[test ❌]
    L --> X[PR marcado en rojo]
    T --> X
```

## Lo aprendido

El pipeline **funcionó como debe**: detectó problemas y lo avisó antes de unir el código. Los errores no venían de mi cambio, sino de código y configuración que ya existían en el repositorio.
