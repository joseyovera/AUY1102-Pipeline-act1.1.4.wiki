# 04 · Pipeline CI/CD con GitHub Actions

**Actividad 1.1.4** · Explorar los workflows del repositorio.

## Conceptos clave

**CI/CD** es la práctica de **integrar, probar y entregar** cada cambio en el código de forma **automática y frecuente**.

- **CI (Integración Continua):** cada cambio se revisa y prueba automáticamente **antes** de unirse a la rama principal. Responde: *¿el código está bien hecho?*
- **CD (Entrega o Despliegue Continuo):** si pasó las revisiones, se empaqueta y se publica. Responde: *¿cómo llega a los usuarios?*

El **pipeline** es la **secuencia de pasos automáticos** que hace realidad el CI/CD. En GitHub Actions se escribe en archivos YAML dentro de `.github/workflows/`.

**Analogía:** una fábrica de autos. CI/CD es la filosofía de la fábrica; el pipeline es la **línea de montaje**. Si un auto falla en la estación de frenos, **no pasa a la siguiente**.

## Anatomía de un workflow

```
Workflow (archivo .yml)   → el pedido completo
  └── on:                 → el disparador (trigger): cuándo se ejecuta
  └── jobs:               → los trabajadores, cada uno en su propio computador
        └── steps:        → las tareas de cada trabajador, en orden
```

- `runs-on: ubuntu-latest`: el job corre en un computador virtual con Linux.
- `uses:` usa una acción ya hecha por otros, como comprar una salsa preparada.
- `run:` ejecuta un comando propio, como preparar la salsa uno mismo.
- `needs:` hace que un job **espere** a otro.

## Los 5 workflows del repositorio

```mermaid
flowchart TB
    PR([Pull Request hacia master]) --> CI
    subgraph CI ["CI · rama master"]
        A["pull_request.yml<br/>lint + test en paralelo"]
        B["reusable-workflow.yml<br/>lint → test → seguridad"]
        C["codeql.yml<br/>seguridad, también cada lunes"]
    end
    CI --> REL([Se publica un release])
    REL --> CD
    subgraph CD ["CD · rama feat/act1.1.4"]
        D["docker-registry.yml<br/>sube imagen Docker a ghcr.io"]
        E["npm-registry.yml<br/>sube paquete npm"]
    end
    CD --> U([Usuarios reciben la app])
```

**pull_request.yml:** se activa con un PR a `master`. Ejecuta dos jobs **en paralelo**: `lint` (revisa el estilo) y `test` (ejecuta las pruebas unitarias).

**reusable-workflow.yml:** se activa con `workflow_call`, es decir, solo si otro workflow lo llama, y ninguno lo hace. Ejecuta `lint → test → Security` **en cadena** con `needs`.

**codeql.yml:** se activa con push, con PR y con `cron: '24 18 * * 1'`, que significa todos los lunes a las 18:24 UTC. Busca vulnerabilidades con CodeQL.

**docker-registry.yml** y **npm-registry.yml:** se activan al publicar un **release**. Construyen y publican la aplicación. Las claves se leen desde **GitHub Secrets** (`secrets.PAT_GITHUB_TOKEN`), no se escriben en el archivo.

## Problemas encontrados y mejoras propuestas

1. **`continue-on-error: true`** en lint y test hace que un error **no detenga** la cadena. El pipeline sale verde aunque haya fallas. Es como un detector de humo sin alarma.
2. **Node 14 y acciones `@v2`** están obsoletos. Conviene actualizar a Node 20 y a `@v4`.
3. **Token expuesto** en `credentials.yml` y `src/index.ts`. Debería estar en GitHub Secrets.
4. **Hooks de Husky comentados:** no revisan nada antes del commit.
5. **CD sin CI:** el release publica sin pasar lint ni tests.
6. **`npm install` y `npm ci` repetidos** en `npm-registry.yml`. Basta con `npm ci`.

## Lo aprendido

Primero se **revisa** (CI) y después se **entrega** (CD). Un error detectado temprano es más barato de corregir que uno que llega a producción.
