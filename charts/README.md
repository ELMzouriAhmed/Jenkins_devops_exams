# Movie Catalog Helm Chart

Ce chart Helm permet de déployer les microservices Movie Catalog.

## Microservices

- Movie Service
- Cast Service

## Configuration de l'image

Les paramètres de l'image sont définis dans values.yaml.

Pour déployer Movie Service :

helm upgrade --install movie-service ./charts \
  --namespace dev \
  --create-namespace \
  --set image.repository=elmzouri/movie-service \
  --set image.tag=1.0

Pour déployer Cast Service :

helm upgrade --install cast-service ./charts \
  --namespace dev \
  --create-namespace \
  --set image.repository=elmzouri/cast-service \
  --set image.tag=1.0
