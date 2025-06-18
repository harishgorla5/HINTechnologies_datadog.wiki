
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

* Deploy Project 4 for Monitoring 
```
kubectl apply -f https://raw.githubusercontent.com/harishgorla5/Project04/refs/heads/project4/project04.yaml  
```
```bash
kubectl get pods -n default
```

You should see pods like:

 
![image](https://github.com/user-attachments/assets/6b1fda22-246c-40c4-9664-0a7fe0bb0aa8)


---

## 🔍 Step 6: Check Logs & Status

```bash
kubectl logs 
```
![image](https://github.com/user-attachments/assets/670199eb-dd4e-4030-b20b-f7f3761b877c)

```
kubectl exec -it <datadog-agent-pod> -- agent status
```
![image](https://github.com/user-attachments/assets/397479be-eb54-4186-ae8f-733ec2e00e88)

---

## 📊 Step 7: View Metrics in Datadog

1. Go to [Datadog UI](https://app.datadoghq.com/)
2. Navigate to:
   - **Infrastructure → Containers**
   - **Kubernetes → Cluster Explorer**
   - **APM → Services**
   - **Logs → Live Tail**

3. Host Level
![image](https://github.com/user-attachments/assets/ca62af39-f22f-4f81-85d1-560c748970c7)
4. Container Level
![image](https://github.com/user-attachments/assets/d5d178a3-58aa-4565-8450-5a0671f6aa32)


---

## 📊 Step 8: Alert Setup 

1. Go back to **Monitors → New Monitor → Logs**.
2. Define the **Search Query**
```
service:project4 source:nginx status:404
```
3. Set Alert Conditions
* Alert type: Log alert
* Trigger: When **count is above 5 over the last 5 minutes** (or your preference)
* Evaluation window: 5 minutes

4. Set Notification Message
```
🚨 [NGINX 404 Error] Alert: {{value}} 404 errors detected in project4!

Service: project4  
Source: nginx  
Host: {{host.name}}  
Timestamp: {{timestamp}}

@hintechnologies.ittrainings@gmail.com
@harishgorla5@gmail.com
@slack-yourchannel
```
5. Save the Monitor
 * Give it a name like: **NGINX 404 Error Monitor - project4**
 * Set priority and tags (e.g., project4, nginx, log-alerts)
6. Below are the references 
![image](https://github.com/user-attachments/assets/714579ac-b4d6-4817-aeef-8d22cdea16c4)

![image](https://github.com/user-attachments/assets/e5704639-95f3-49aa-8ae4-599786aea48d)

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
