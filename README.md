# 📘 ДЗ 3.3 — Сетевая политика в Kubernetes

**Задача:** разрешить `frontend → backend → cache`, остальное запретить.

## 📂 Файлы

| Файл | Назначение |
|---|---|
| `namespace.yaml` | Namespace `app` |
| `deployments.yaml` | Deployment'ы `frontend`, `backend`, `cache` (образ `wbitt/network-multitool:latest`) |
| `services.yaml` | Service'ы `frontend-svc`, `backend-svc`, `cache-svc` |
| `netpol.yaml` | 6 NetworkPolicy (default-deny + DNS + цепочка) |
| `1.PNG` | Скриншот демонстрации |

## 🚀 Применение

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployments.yaml
kubectl apply -f services.yaml
kubectl apply -f netpol.yaml
kubectl get pods,svc,netpol -n app
```

## ✅ Разрешено

```bash
kubectl exec -n app deploy/frontend -- curl -s -o /dev/null -w "%{http_code}\n" http://backend-svc
# 200
kubectl exec -n app deploy/backend -- curl -s -o /dev/null -w "%{http_code}\n" http://cache-svc
# 200
```

## ❌ Запрещено

```bash
kubectl exec -n app deploy/frontend -- curl -s --connect-timeout 3 http://cache-svc
# таймаут
kubectl exec -n app deploy/backend -- curl -s --connect-timeout 3 http://frontend-svc
# таймаут
```

## 📊 Матрица доступа

| Источник → Назначение | frontend | backend | cache |
|---|---|---|---|
| **frontend** | ❌ | ✅ | ❌ |
| **backend** | ❌ | ❌ | ✅ |
| **cache** | ❌ | ❌ | ❌ |
| **tester** | ❌ | ❌ | ❌ |
| **DNS** | ✅ | ✅ | ✅ |

![Скриншот](1.PNG)
