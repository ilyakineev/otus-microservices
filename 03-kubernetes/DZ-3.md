# ДЗ-3. Основы работы с Kubernetes

Минимальный сервис — **catalog** из учебного проекта BLT (порт 8000, `GET /health/` → `{"status":"OK"}`). Код и Dockerfile — в живом репозитории catalog и в [ДЗ-2](../02-docker-образ-приложения).

## Шаг 1. Сервис

Уже есть: `HealthController` отвечает на `/health` и `/health/`.

## Шаг 2. Образ linux/amd64 → Docker Hub

Публичный репозиторий, иначе проверяющий не стянет образ (в манифесте нет `imagePullSecrets`).

Из каталога `blt/catalog`:

```bash
docker build --platform linux/amd64 -t kineevdoker/blt-catalog:0.2.0 .
docker push kineevdoker/blt-catalog:0.2.0
```

## Шаг 3. Манифесты

Одна директория: [k8s/](k8s/). `kubectl apply -f k8s/` поднимает Deployment (2 реплики, пробы на `/health/`), Service и два Ingress.

- Хост: `arch.homework`
- `ingressClassName: nginx`
- `http://arch.homework/health` → catalog
- звёздочка: `http://arch.homework/otusapp/kineev/health` → rewrite на `/health`

Rewrite вынесен во второй Ingress (`catalog-otusapp`): аннотация `rewrite-target` действует на весь объект и иначе ломает `/health`.

Контроллер — Helm, не addon minikube. Values: [nginx-ingress.yaml](nginx-ingress.yaml).

```bash
kubectl create namespace m
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx/
helm repo update
helm install nginx ingress-nginx/ingress-nginx --namespace m -f nginx-ingress.yaml
```

`/etc/hosts` (рекомендация курса — IP minikube):

```bash
echo "$(minikube ip) arch.homework" | sudo tee -a /etc/hosts
```

На Mac с драйвером docker `minikube ip` часто недоступен с хоста. Тогда `127.0.0.1 arch.homework` и проброс порта контроллера на 80, как на живом стенде BLT:

```bash
sudo kubectl -n m port-forward svc/nginx-ingress-nginx-controller 80:80
```

Если рядом крутится BLT (`namespace blt`, Ingress `blt-ingress` на том же хосте) — пути `/health` пересекаются. Для сдачи проверяющий применяет только эти манифесты. Локально либо чистый minikube, либо временно `kubectl -n blt delete ingress blt-ingress`.

Применение:

```bash
kubectl apply -f k8s/
kubectl rollout status deploy/catalog
```

Проверка:

```bash
curl -s http://arch.homework/health
curl -s http://arch.homework/otusapp/kineev/health
newman run postman/hw3.postman_collection.json
```

Удаление:

```bash
kubectl delete -f k8s/
helm uninstall nginx -n m
kubectl delete namespace m
```

## Сдача

0. PR в GitHub: https://github.com/ilyakineev/otus-microservices — каталог `03-kubernetes/k8s/`.

1. URL:

   - http://arch.homework/health
   - http://arch.homework/otusapp/kineev/health
