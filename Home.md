# AUY1102 – Ciclo de Vida del Software

Bitácora paso a paso de las actividades prácticas de las **Experiencias de Aprendizaje 1 y 2 (EA1 y EA2)**, trabajadas sobre un fork del repositorio [AUY1102-Pipeline](https://github.com/Fundacion-Instituto-Profesional-Duoc-UC/AUY1102-Pipeline) de Duoc UC.

**Autor:** José Yovera · Duoc UC

## Índice

### EA1 · Ciclo de vida, Git y CI/CD

0. [00 · Entregables del ciclo de vida del software](00-Entregables-del-SDLC) (actividad 1.1.2)
1. [01 · Preparación del entorno](01-Preparacion-del-entorno)
2. [02 · Fork y clonación](02-Fork-y-clonacion)
3. [03 · Ramas: GitHub Flow y GitFlow](03-Ramas-GitHub-Flow-y-GitFlow)
4. [04 · Pipeline CI/CD con GitHub Actions](04-Pipeline-CI-CD) (actividad 1.1.4)
5. [05 · Probar el pipeline: rama, commit, push y PR](05-Probar-el-pipeline) (actividad 1.1.4)
6. [06 · Semantic Versioning y merge](06-Semantic-Versioning-y-merge) (actividad 1.2.2)
7. [07 · Auditoría del historial](07-Auditoria-del-historial) (actividad 1.3.2)
8. [08 · Estrategias de versionamiento en la práctica](08-Estrategias-de-versionamiento) (actividad 1.4.2)

### EA2 · Calidad del software

9. [09 · Pruebas unitarias con Jest](09-Pruebas-unitarias) (actividad 2.1.2)
10. [10 · Cobertura y análisis estático](10-Cobertura-y-analisis-estatico) (actividad 2.1.4)
11. [11 · TDD, BDD y ATDD](11-TDD-BDD-ATDD) (actividad 2.2.2)
12. [12 · Seguridad del código](12-Seguridad-del-codigo) (actividad 2.2.4)

### Referencia

- [Glosario](Glosario)

## El flujo completo en una imagen

```mermaid
flowchart LR
    A[Fork] --> B[Clone]
    B --> C[Branch]
    C --> D[Commit]
    D --> E[Push]
    E --> F[Pull Request]
    F --> G[Pipeline CI]
    G --> H[Merge]
    H --> I[Nueva versión]
    I --> J[Borrar rama]
```

Cada página explica **qué se hizo**, **los comandos usados**, **una analogía** para entenderlo y **lo aprendido**.
