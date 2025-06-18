
# 🐶 Datadog Setup on Amazon EKS (Elastic Kubernetes Service)

This guide walks you through the **step-by-step setup** of **Datadog** monitoring on an **Amazon EKS** cluster using the **Datadog Helm chart**.

---
## Fallow the below to setup EKS 
[EKS Setup](https://github.com/harishgorla5/Project04/wiki/05_EKS-Setup)
## 🧰 Prerequisites

Before you begin, make sure you have:

- ✅ An EKS Cluster running (1+ master & worker nodes)
- ✅ `kubectl` configured to access your EKS cluster
- ✅ Helm v3+ installed
- ✅ A [Datadog API Key](https://app.datadoghq.com/organization-settings/api-keys)
- ✅ Access to create namespaces and install charts in your cluster

---

## 📦 Step 1: Add the Datadog Helm Repository

```bash
helm repo add datadog https://helm.datadoghq.com
helm repo update
```

---

## 🗂️ Step 2: Create the Namespace (optional) 

```bash
kubectl create namespace <datadog>
```

---

## 🔐 Step 3: Create a Kubernetes Secret for the API Key

```bash
kubectl create secret generic datadog-secret \
  --from-literal api-key=<YOUR_DATADOG_API_KEY> \
  --namespace default
```

Replace `<YOUR_DATADOG_API_KEY>` with your real Datadog API key.

---

## ⚙️ Step 4: Install the Datadog Agent via Helm

- ✅ The Datadog Agent is a lightweight daemon that runs on each node in your cluster. Its main job is to collect and report metrics, logs, traces, and other telemetry data to Datadog.
- ✅ Without the Datadog Agent, your EKS cluster and apps remain invisible to Datadog — no metrics, no logs, no APM, no monitoring.
- ✅ [Read More About Datadog Agent](https://github.com/harishgorla5/datadog/wiki/Why-do-we-need-datadog-Agent-%3F)
```bash
helm install datadog-agent datadog/datadog -f https://raw.githubusercontent.com/harishgorla5/datadog/refs/heads/main/datadog-default.yaml --namespace default
```

---

## ✅ Step 5: Verify the Installation

```bash
kubectl get pods -n default
```

You should see pods like:

 ![image](https://github.com/user-attachments/assets/c619c517-5f66-4d58-8f4e-01bf1c529351)

---

## 🔍 Step 6: Check Logs & Status

```bash
kubectl logs -n datadog -l app=datadog-agent
kubectl exec -it <datadog-agent-pod> -n datadog -- agent status
```

---

## 📊 Step 7: View Metrics in Datadog

1. Go to [Datadog UI](https://app.datadoghq.com/)
2. Navigate to:
   - **Infrastructure → Containers**
   - **Kubernetes → Cluster Explorer**
   - **APM → Services**
   - **Logs → Live Tail**

---

## 🧪 Optional Configurations

- Enable **Auto-discovery** for containers:
```yaml
--set datadog.confd.useConfigMap=true
```

- Customize tags:
```yaml
--set datadog.tags="{env:prod,team:devops}"
```

- Enable additional logging levels for troubleshooting:
```yaml
--set datadog.logLevel=DEBUG
```

---

## 🧹 Uninstall Datadog from EKS

```bash
helm uninstall datadog-agent -n datadog
kubectl delete namespace datadog
```

---

## 📎 Resources

- [Official Helm Chart Docs](https://github.com/DataDog/helm-charts)
- [EKS Setup Guide (AWS)](https://docs.aws.amazon.com/eks/)
- [Datadog Kubernetes Integration](https://docs.datadoghq.com/containers/kubernetes/)
