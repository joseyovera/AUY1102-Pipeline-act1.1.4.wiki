# Glosario

**Branch (rama):** línea de trabajo independiente para hacer cambios sin tocar `master`. Como un borrador personal.

**CD (Entrega/Despliegue Continuo):** empaquetar y publicar automáticamente el código que pasó las revisiones.

**CI (Integración Continua):** revisar y probar automáticamente cada cambio antes de unirlo a la rama principal.

**Checkout:** cambiarse de rama. `git checkout -b` crea una rama nueva y se cambia a ella.

**Clone:** descargar un repositorio de GitHub al computador.

**CodeQL:** herramienta de GitHub que busca vulnerabilidades de seguridad en el código.

**Commit:** "foto" guardada de los cambios, con un mensaje que explica qué se hizo.

**Conventional Commits:** convención de prefijos para los mensajes: `feat:` (funcionalidad), `fix:` (corrección), `docs:` (documentación), `chore:` (mantenimiento), `build:` (dependencias).

**continue-on-error:** opción de un step que hace que su falla no detenga el pipeline.

**Cron:** forma de programar una tarea repetida. `24 18 * * 1` significa todos los lunes a las 18:24 UTC.

**Dependabot:** robot de GitHub que propone actualizaciones de librerías.

**Diff:** comparación de cambios: en rojo lo que se quitó y en verde lo que se agregó.

**Docker (imagen):** caja que contiene la aplicación con todo lo necesario para funcionar en cualquier computador. Como una lonchera armada.

**Fast-forward:** cuando Git solo tiene que adelantar una rama, sin mezclar cambios.

**Feature Branch:** estrategia en la que cada funcionalidad se desarrolla en su propia rama y entra por Pull Request.

**Fork:** copia de un repositorio ajeno en mi propia cuenta de GitHub.

**GitFlow:** estrategia con ramas permanentes `master`, `develop`, `feature/*`, `release/*` y `hotfix/*`.

**GitHub Actions:** servicio de GitHub para ejecutar pipelines definidos en archivos YAML.

**GitHub Flow:** estrategia simple con `master` y ramas cortas que entran por Pull Request.

**GitHub Secrets:** "cofre" donde GitHub guarda claves y tokens de forma oculta.

**Hotfix:** corrección urgente en una rama de vida corta.

**Job:** trabajo dentro de un workflow. Corre en su propio computador virtual. Como un cocinero en su propia cocina.

**Lint:** revisión automática del estilo del código.

**Merge:** unir los cambios de una rama a otra.

**needs:** indica que un job debe esperar a que termine otro.

**npm (paquete):** código empaquetado como librería para que otros lo instalen.

**Pipeline:** secuencia de pasos automáticos de CI/CD. Como una línea de montaje.

**Pull:** descargar los cambios de GitHub al computador.

**Pull Request (PR):** solicitud para que revisen y unan los cambios de una rama.

**Push:** subir los commits del computador a GitHub.

**Release:** versión oficial publicada del software, por ejemplo v1.0.0.

**Semantic Versioning:** numeración MAYOR.MENOR.PARCHE según el tipo de cambio.

**Short-Lived Branches:** ramas que duran poco y se borran después del merge.

**Step:** tarea dentro de un job. Puede usar una acción (`uses`) o un comando (`run`).

**Tag:** etiqueta que marca un commit como versión, por ejemplo `v1.1.0`.

**Trigger (`on:`):** evento que activa un workflow, como un push, un PR o un release.

**Trunk-Based Development:** estrategia de cambios pequeños y frecuentes unidos rápido a la rama principal.

**Workflow:** archivo YAML que define un pipeline en GitHub Actions.
