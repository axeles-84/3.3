# 📘 Домашнее задание 3.3 — Сетевая политика в Kubernetes

> **Задача:** обеспечить доступ `frontend → backend → cache`, остальные подключения запретить.  
> **Среда:** Kubernetes с CNI, поддерживающим NetworkPolicy (Calico / Cilium / Weave).

---

## 🗂 Структура репозитория

| Файл | Назначение |
|---|---|
| `namespace.yaml` | Namespace `app` |
| `deployments.yaml` | Deployment'ы `frontend`, `backend`, `cache` (образ `wbitt/network-multitool:latest`) |
| `services.yaml` | Service'ы `frontend-svc`, `backend-svc`, `cache-svc` |
| `netpol.yaml` | 6 NetworkPolicy (default-deny + allow DNS + цепочка frontend → backend → cache) |
| `1.PNG` | Скриншот демонстрации |

---

## 🚀 Применение

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployments.yaml
kubectl apply -f services.yaml
kubectl apply -f netpol.yaml
