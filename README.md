# SalónAPI — `ci-central`

Repositorio central de plantillas corporativas y acciones compuestas para estandarizar CI/CD y seguridad de contenedores.

## Repositorio consumidor asociado
- **Microservicio consumidor:** `https://github.com/Genepia/api-demo`

## Componentes principales
- **Composite Action (preparación de entorno):** Ubicada en un directorio dedicado con `action.yml`; realiza `checkout`, configura Node.js y aplica caché de dependencias (`actions/cache`) para acelerar builds.
- **Workflow reutilizable (`workflow_call`):** Recibe el nombre de la imagen de forma dinámica y ejecuta:
  1. Llamada a la Composite Action.
  2. Build local de Docker (`load: true`) y escaneo con Trivy abortando el pipeline (`exit-code: '1'`) ante vulnerabilidades `CRITICAL`.
  3. Publicación en GHCR etiquetada con el SHA de Git (evitando depender únicamente de `latest`).

## Criterios de gobernanza y auditoría
- Los repositorios consumidores mantienen el control de excepción puntual (`.trivyignore`) bajo revisión explícita, sin debilitar el umbral `CRITICAL` en la plantilla central.
- Los despliegues hacia `produccion` se gobiernan mediante GitHub Environments y revisión manual en el consumidor (`despliegue-simulado`).
