# TP4 – Observabilidad: GameCloud en Kubernetes

Stack de observabilidad sobre minikube para la API de ranking de GameCloud:
**Prometheus + Grafana** (kube-prometheus-stack), **Loki** y **Grafana Alloy**.

## Requisitos

- Docker, minikube, kubectl y Helm 3
- 4 CPU y ~6 GB de RAM libres para minikube

## Estructura

```
app/                                   API (provista por la cátedra)
charts/gamecloud-ranking/              Chart de la API (+ templates/servicemonitor.yaml)
observabilidad/values-*.yaml           Valores de kube-prometheus-stack, Loki y Alloy
dashboards/gamecloud-dashboard.json    Dashboard exportado de Grafana
escenarios/                            Scripts de fallas (provistos)
```

## Reproducción

### 1. Clúster, repositorios y namespaces

```bash
minikube start --cpus 4 --memory 6144 --driver docker

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

kubectl create namespace observabilidad
kubectl create namespace gamecloud
```

### 2. Stack de observabilidad

Se instala primero porque el chart de la API usa el CRD `ServiceMonitor`.

```bash
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --version 92.11.0 -n observabilidad -f observabilidad/values-kube-prometheus-stack.yaml

helm install loki grafana/loki \
  --version 7.5.0 -n observabilidad -f observabilidad/values-loki.yaml

helm install alloy grafana/alloy \
  --version 1.14.2 -n observabilidad -f observabilidad/values-alloy.yaml

kubectl get pods -n observabilidad   # esperar a que estén todos Running
```

### 3. API

```bash
minikube image build -t gamecloud-ranking:1.0 app/
helm install gamecloud-ranking charts/gamecloud-ranking -n gamecloud
kubectl get pods -n gamecloud
```

### 4. Acceso

```bash
kubectl port-forward -n observabilidad svc/kube-prometheus-stack-prometheus 9090:9090
kubectl port-forward -n observabilidad svc/kube-prometheus-stack-grafana 3000:80
```

- Prometheus: http://localhost:9090 — en *Status → Target health*, `serviceMonitor/gamecloud/gamecloud-ranking/0` debe figurar con 2/2 UP.
- Grafana: http://localhost:3000 — usuario `admin`, contraseña `admin123`.

### 5. Dashboard

En Grafana: *Dashboards → New → Import* y subir `dashboards/gamecloud-dashboard.json`.
Los datasources ya vienen configurados desde los values (Prometheus `uid: prometheus`, Loki `uid: loki`).

## Escenarios de falla

Ejecutar uno por vez, esperar 1–2 minutos y volver a la normalidad antes del siguiente:

```bash
./escenarios/1_errores.sh          # 20 % de respuestas 500
./escenarios/2_latencia.sh         # +2 s por pedido
./escenarios/3_crashloop.sh        # pods nuevos en CrashLoopBackOff
./escenarios/4_puerto_service.sh   # Service apuntando a un puerto incorrecto
./escenarios/normal.sh             # restaurar
```

## Limpieza

```bash
minikube delete
```
