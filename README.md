# mi-helm-repo

Repositorio público de Helm Charts publicado con GitHub Pages.

## Uso

helm repo add reto-estudiante https://valeriaherrerarodriguez.github.io/mi-helm-repo/
helm repo update
helm search repo reto-estudiante
helm install mi-prueba reto-estudiante/teemii-chart

## Charts disponibles

| Chart | Descripción |
|---|---|
| teemii-chart | Teemii (lector de manga): frontend, backend y PostgreSQL |

## Parámetros de teemii-chart (values.yaml)

| Parámetro | Descripción | Valor por defecto |
|---|---|---|
| `frontend.replicas` | Réplicas del frontend | `1` |
| `frontend.image.repository` | Imagen del frontend | `dokkaner/teemii-frontend` |
| `frontend.image.tag` | Tag de la imagen del frontend | `latest` |
| `frontend.containerPort` | Puerto del contenedor del frontend | `80` |
| `frontend.service.type` | Tipo de Service del frontend | `NodePort` |
| `frontend.service.port` | Puerto del Service del frontend | `8080` |
| `frontend.service.nodePort` | NodePort del frontend | `30080` |
| `frontend.customNginx.enabled` | Montar configuración de nginx generada por Helm | `false` |
| `backend.serviceName` | Nombre del Service del backend | `teemii-backend` |
| `backend.url` | URL que usa el frontend para el backend | `http://teemii-backend:3000` |
| `backend.replicas` | Réplicas del backend | `1` |
| `backend.image.repository` | Imagen del backend | `dokkaner/teemii-backend` |
| `backend.image.tag` | Tag de la imagen del backend | `latest` |
| `backend.port` | Puerto del backend | `3000` |
| `backend.env` | Variables de entorno extra del backend | `{NODE_ENV: production}` |
| `backend.persistence.size` | Tamaño del PVC de /data | `2Gi` |
| `backend.persistence.storageClass` | StorageClass (vacío = por defecto) | `""` |
| `database.enabled` | Desplegar PostgreSQL | `true` |
| `database.image.tag` | Versión de PostgreSQL | `16-alpine` |
| `database.name` | Nombre de la base | `teemii` |
| `database.user` | Usuario de la base | `teemii` |
| `database.password` | Contraseña (vacío = se genera aleatoria y se conserva en upgrades) | `""` |
| `database.persistence.size` | Tamaño del PVC de PostgreSQL | `1Gi` |
| `ingress.enabled` | Crear Ingress | `false` |
| `ingress.className` | IngressClass | `nginx` |
| `ingress.host` | Host del Ingress | `teemii.local` |

Ejemplo:
helm install mi-prueba reto-estudiante/teemii-chart --set frontend.replicas=2

## Publicar una nueva versión
1. Cambiar el chart en charts/teemii-chart y subir `version` en Chart.yaml (ej. 0.1.0 -> 0.1.1).
2. git push a main: el workflow de GitHub Actions empaqueta el chart y actualiza index.yaml.