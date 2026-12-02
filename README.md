# Kubernetes SRE Monitoring Lab – Prometheus & Grafana on K3d

## 1. Project Overview

This project demonstrates the implementation of a Kubernetes monitoring environment using **K3d, Prometheus, Node Exporter, Kube State Metrics, and Grafana**.

The objective is to build a lightweight, hands-on SRE monitoring lab using GitHub Codespaces and a Kubernetes cluster powered by K3d.

Prometheus is used to collect and store metrics from the Kubernetes environment, while Grafana provides visualization and monitoring by querying the collected metrics.

The lab focuses on understanding the fundamental monitoring workflow used in Kubernetes environments.

### Project Objectives

- Create a lightweight Kubernetes cluster using K3d.
- Deploy Prometheus using Helm.
- Configure Node Exporter to expose node-level metrics.
- Configure Kube State Metrics to expose Kubernetes object metrics.
- Deploy Grafana using Helm.
- Integrate Grafana with Prometheus as its data source.
- Validate metric collection using PromQL queries through Grafana.
- Understand the basic monitoring architecture and component interactions.

## 2. Architecture

The monitoring environment consists of the following components:

| Component | Responsibility |
|---|---|
| K3d | Creates and manages the lightweight Kubernetes cluster |
| K3s | Lightweight Kubernetes distribution running inside K3d |
| Prometheus | Collects and stores time-series metrics |
| Node Exporter | Exposes host-level metrics such as CPU, memory and disk |
| Kube State Metrics | Exposes Kubernetes object-state metrics |
| Grafana | Queries and visualizes metrics collected by Prometheus |
| Helm | Manages Kubernetes application deployments using charts |

### Architecture Diagram

```mermaid
flowchart TB
    subgraph K3d["K3d Kubernetes Cluster"]
        subgraph Monitoring["Monitoring Namespace"]
            NE["Node Exporter"]
            KSM["Kube State Metrics"]
            P["Prometheus Server"]
            G["Grafana"]
        end
    end

    NE -->|"Node metrics"| P
    KSM -->|"Kubernetes object metrics"| P
    P -->|"PromQL queries"| G

    U["User / Browser"] -->|"Port Forwarding"| G
```

### Monitoring Workflow

1. Node Exporter exposes host-level metrics.
2. Kube State Metrics exposes information about Kubernetes resources, including pods and deployments.
3. Prometheus periodically scrapes metrics from configured targets.
4. Prometheus stores the collected metrics as time-series data.
5. Grafana connects to Prometheus using its internal Kubernetes service DNS.
6. Users query and visualize the collected metrics through Grafana.

## 3. Environment and Prerequisites

The lab was implemented using GitHub Codespaces.

| Requirement | Configuration |
|---|---|
| Development environment | GitHub Codespaces |
| Codespace resources | 4 GB |
| Repository | k3d-sre-monitoring-lab |
| Version control | Git / GitHub |
| Container runtime | Docker |
| Kubernetes distribution | K3s |
| Kubernetes cluster manager | K3d |
| Kubernetes CLI | kubectl |
| Package manager | Helm |
| Monitoring tool | Prometheus |
| Visualization tool | Grafana |

<img width="975" height="477" alt="image" src="https://github.com/user-attachments/assets/6c9d24ba-fc66-43e9-a1d9-14c09a8ad1e5" />


<img width="975" height="357" alt="image" src="https://github.com/user-attachments/assets/5af2b47b-fbfd-43f7-90f7-ae883e028a9c" />



The following tools were available in the Codespaces environment:

```bash
docker version
docker ps
kubectl version --client
helm version --short
```

## 4. K3d Installation and Kubernetes Cluster Setup

### Step 1: Install K3d

K3d is a lightweight tool used to run K3s Kubernetes clusters inside Docker containers.

Installation command:

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
```

Verify the installation:

```bash
k3d version
```

### Step 2: Create the Kubernetes Cluster

Create a cluster with one server node and no additional agent nodes.

```bash
k3d cluster create k3d-sre-lab \
  --servers 1 \
  --agents 0 \
  --k3s-arg "--disable=traefik@server:0"
```

Explanation:

- `--servers 1`: Creates one Kubernetes server/control-plane node.
- `--agents 0`: Does not create additional worker agent nodes.
- `--disable=traefik@server:0`: Disables the default Traefik ingress controller on the server node.

### Step 3: Verify the Cluster

Check the cluster:

```bash
k3d cluster list
```

Check Kubernetes nodes:

```bash
kubectl get nodes -o wide
```

Verify the cluster system pods:

```bash
kubectl get pods -A
```

Wait until the required Kubernetes system pods reach the Running state.

## 5. Helm Repository Configuration

Helm is a Kubernetes package manager that simplifies application deployment through reusable charts and configurable values files.

### Step 1: Add the Prometheus Community Repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

### Step 2: Add the Grafana Repository

```bash
helm repo add grafana https://grafana.github.io/helm-charts
```

### Step 3: Update Helm Repositories

```bash
helm repo update
```

Verify the repositories:

```bash
helm repo list
```

### Step 4: Create the Monitoring Namespace

Create a dedicated namespace to organize monitoring resources.

```bash
kubectl create namespace monitoring
```

Verify:

```bash
kubectl get namespaces
```

## 6. Prometheus Deployment

Prometheus is an open-source monitoring and alerting toolkit that collects and stores metrics as time-series data.

For this lab, Prometheus is deployed using the Prometheus Community Helm chart.

### Step 1: Create the Prometheus Configuration File

A custom Helm values file named `prometheus-values.yaml` was created in the project repository to maintain the Prometheus deployment configuration separately from the installation command.

This file customizes the default Helm chart settings, allowing us to enable or disable specific components and configure the Prometheus service.

The configuration file is passed to Helm during installation using the `--values` option.

### Step 2: Prometheus Configuration

The final configuration in `prometheus-values.yaml` is:

```yaml
# Prometheus configuration

alertmanager:
  enabled: false

prometheus-pushgateway:
  enabled: false

kube-state-metrics:
  enabled: true

prometheus-node-exporter:
  enabled: true

server:
  persistentVolume:
    enabled: false

  service:
    type: ClusterIP
```

Configuration explanation:

| Setting | Purpose |
|---|---|
| `alertmanager.enabled: false` | Disables Alertmanager for this lab |
| `prometheus-pushgateway.enabled: false` | Disables Pushgateway |
| `kube-state-metrics.enabled: true` | Enables Kubernetes object metrics |
| `prometheus-node-exporter.enabled: true` | Enables node-level metrics |
| `server.persistentVolume.enabled: false` | Disables persistent storage for Prometheus |
| `server.service.type: ClusterIP` | Exposes Prometheus internally within the cluster |

### Step 3: Install Prometheus Using Helm

```bash
helm upgrade --install prometheus prometheus-community/prometheus \
  --namespace monitoring \
  --values prometheus-values.yaml
```

Explanation:

- `upgrade --install`: Installs the release if it does not exist or upgrades it if it already exists.
- `prometheus`: Helm release name.
- `prometheus-community/prometheus`: Helm chart reference.
- `--namespace monitoring`: Deploys resources in the monitoring namespace.
- `--values`: Applies the custom configuration.


<img width="975" height="349" alt="image" src="https://github.com/user-attachments/assets/377aa922-865b-4cf3-bb1a-f1bf40c5df1f" />




### Step 4: Verify Prometheus Pods

```bash
kubectl get pods -n monitoring
```

The expected components include:

- Prometheus Server
- Prometheus Node Exporter
- Kube State Metrics

### Step 5: Verify Kubernetes Services

```bash
kubectl get svc -n monitoring
```

The Prometheus server service is exposed internally using ClusterIP on port 80.

<img width="975" height="399" alt="image" src="https://github.com/user-attachments/assets/a8f4843c-8b8f-4c22-88cd-21049a619ec8" />



### Step 6: Verify Deployments and DaemonSets

Check deployments:

```bash
kubectl get deployments -n monitoring
```

Node Exporter is deployed as a DaemonSet rather than a Deployment.

Verify it using:

```bash
kubectl get daemonsets -n monitoring
```

<img width="975" height="146" alt="image" src="https://github.com/user-attachments/assets/b479759b-535a-4f87-8188-b5103cd0958c" />



## 7. Understanding Node Exporter and Kube State Metrics

These components provide different categories of metrics to Prometheus.

### Node Exporter

Node Exporter exposes hardware and operating-system-level metrics.

Examples include:

- CPU usage and CPU time.
- Memory-related metrics.
- Filesystem usage.
- Disk and network statistics.

Prometheus scrapes these metrics from the Node Exporter endpoint.

### Kube State Metrics

Kube State Metrics exposes metrics based on the state of Kubernetes objects.

Examples include:

- Pod information and status.
- Deployment replica information.
- Node conditions.
- Kubernetes resource states.

It does not collect operating-system CPU and memory utilization in the same way Node Exporter does. Instead, it exposes Kubernetes API object information as metrics.

### Difference Between Node Exporter and Kube State Metrics

| Feature | Node Exporter | Kube State Metrics |
|---|---|---|
| Main purpose | Host-level monitoring | Kubernetes object-state monitoring |
| Data source | Operating system | Kubernetes API objects |
| Example metrics | `node_cpu_seconds_total` | `kube_pod_info` |
| Monitors | CPU, memory, disk, network | Pods, deployments, nodes and other objects |

## 8. Grafana Deployment

Grafana is an open-source visualization and monitoring platform.

It connects to data sources such as Prometheus and allows users to query, visualize and monitor collected metrics.

### Step 1: Create the Grafana Configuration File

A custom Helm values file named `grafana-values.yaml` was created in the project repository to maintain Grafana deployment settings separately from the installation command.

This file customizes the Grafana Helm chart settings, including administrator credentials, service configuration, persistence settings and automatic Prometheus data source configuration.

The configuration file is passed to Helm during installation using the `--values` option.

### Step 2: Grafana Configuration

The final configuration in `grafana-values.yaml` is:

```yaml
# Grafana configuration

replicas: 1

adminUser: admin
adminPassword: admin123

service:
  enabled: true
  type: ClusterIP
  port: 80

persistence:
  enabled: false

datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Prometheus
        type: prometheus
        access: proxy
        url: http://prometheus-server.monitoring.svc.cluster.local
        isDefault: true
```

Configuration explanation:

| Setting | Purpose |
|---|---|
| `replicas: 1` | Runs one Grafana replica |
| `adminUser` | Configures the Grafana administrator username |
| `adminPassword` | Configures the lab administrator password |
| `service.type: ClusterIP` | Exposes Grafana internally |
| `service.port: 80` | Configures the Grafana service port |
| `persistence.enabled: false` | Disables persistent storage |
| `datasources` | Configures Prometheus as a Grafana data source |

**Security note:** The credentials above are for this disposable learning lab only. They must not be reused in production. Hardcoded credentials should be replaced with Kubernetes Secrets or an appropriate secret-management solution in real environments. Do not commit real credentials to a public repository.

### Step 3: Install Grafana Using Helm

```bash
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  --values grafana-values.yaml
```

### Step 4: Verify Grafana Pods

```bash
kubectl get pods -n monitoring
```

Check that the Grafana pod reaches `1/1 Running`.

### Step 5: Verify Grafana Service

```bash
kubectl get svc -n monitoring
```

Grafana is exposed internally using a ClusterIP service on port 80.

<img width="975" height="337" alt="image" src="https://github.com/user-attachments/assets/749d1eba-8c9e-4e0a-803f-e314d1f04ef7" />




## 9. Grafana UI Access

Grafana is accessed using Kubernetes port forwarding.

### Step 1: Port Forward Grafana

```bash
kubectl port-forward -n monitoring svc/grafana 3000:80
```

This forwards local port 3000 to port 80 of the Grafana Kubernetes Service.

<img width="975" height="183" alt="image" src="https://github.com/user-attachments/assets/c8a5bbd3-f37d-4a1c-9a30-1c2e22948ec4" />



Open the forwarded port through the GitHub Codespaces Ports tab.

### Step 2: Log In to Grafana

Use the lab credentials configured in `grafana-values.yaml`.

| Field | Value |
|---|---|
| Username | admin |
| Password | admin123 |


<img width="975" height="494" alt="image" src="https://github.com/user-attachments/assets/1a7156d5-e1f8-4e30-8405-341043260343" />

<img width="975" height="456" alt="image" src="https://github.com/user-attachments/assets/58384867-aa36-425c-92d4-a4e5d8c04d4b" />



### Step 3: Verify the Prometheus Data Source

Grafana was configured to use Prometheus as its default data source through the Helm values file.

Navigate to:

**Connections → Data sources → Prometheus**

Verify the configured URL:

```text
http://prometheus-server.monitoring.svc.cluster.local
```

Click **Save & test** to verify connectivity.

The connection was successfully verified.

## 10. Metric Verification Using Grafana Explore

After configuring Prometheus as the Grafana data source, metric collection was verified through Grafana Explore.

The following PromQL queries were executed successfully.

### Query 1: Verify Scrape Target Availability

```promql
up
```

Purpose:

Checks whether Prometheus can successfully scrape its configured targets.

- `1`: Target scrape succeeded.
- `0`: Target scrape failed.

### Query 2: Verify Node Exporter Metrics

```promql
node_uname_info
```

<img width="975" height="346" alt="image" src="https://github.com/user-attachments/assets/10c4d0c1-9271-43ef-b4d1-c2f53d1a8ea2" />


<img width="975" height="147" alt="image" src="https://github.com/user-attachments/assets/2a667d8f-826d-4677-9439-91207aeca9de" />


Purpose:

Verifies that Node Exporter is exposing node information, including system and architecture details.

### Query 3: Verify Kube State Metrics

```promql
kube_pod_info
```

<img width="975" height="361" alt="image" src="https://github.com/user-attachments/assets/fa96f7a5-9132-47a6-bcba-b6aa767ac3e7" />


<img width="975" height="152" alt="image" src="https://github.com/user-attachments/assets/a285600b-d882-4783-92aa-8fcb0c0c620d" />


Purpose:

Verifies that Kube State Metrics is exposing Kubernetes pod information.

The results confirmed that:

- Prometheus was collecting metrics.
- Node Exporter metrics were available.
- Kubernetes pod information was available through Kube State Metrics.
- Grafana could successfully query Prometheus.

## 11. Troubleshooting and Issues Encountered

During implementation, a configuration issue was identified while disabling Prometheus Pushgateway.

### Issue: Pushgateway Was Deployed Even Though It Was Disabled in the Values File

Initially, the Prometheus configuration contained:

```yaml
pushgateway:
  enabled: false

nodeExporter:
  enabled: true
```

However, the Pushgateway pod was still created.

### Root Cause

The configured keys did not match the actual keys expected by the Prometheus Community Helm chart.

Helm charts use specific values keys. Unrecognized keys may remain in the user-supplied values without changing the chart's actual default configuration.

### Troubleshooting Steps

First, inspect the values supplied to the Helm release:

```bash
helm get values prometheus -n monitoring
```

Inspect the computed chart values:

```bash
helm get values prometheus -n monitoring --all
```

The output showed that the chart's actual Pushgateway setting was still enabled.

### Resolution

The incorrect keys were replaced with the correct chart keys:

```yaml
prometheus-pushgateway:
  enabled: false

prometheus-node-exporter:
  enabled: true
```

The corrected configuration was committed to GitHub.

The Codespaces environment initially contained an older local version of the file. Therefore, the latest changes were pulled:

```bash
git pull origin main
```

The local file was verified:

```bash
cat prometheus-values.yaml
```

The Prometheus Helm release was upgraded again:

```bash
helm upgrade prometheus prometheus-community/prometheus \
  --namespace monitoring \
  --values prometheus-values.yaml
```

Finally, the effective Helm values were verified:

```bash
helm get values prometheus -n monitoring
```

The Pushgateway pod was removed, and the remaining Prometheus components reached their expected running and ready states.

### Key Learning

This troubleshooting exercise demonstrated the importance of:

- Understanding the values supported by a Helm chart.
- Verifying the configuration actually applied to a Helm release.
- Keeping local Codespaces files synchronized with GitHub.
- Comparing the desired configuration with the actual Kubernetes resources.
- Verifying the result after applying a configuration change.

## 12. Final Verification Checklist

The following checks were completed successfully.

| Verification | Result |
|---|---|
| K3d cluster created | Completed |
| Kubernetes node reached Ready state | Verified |
| Monitoring namespace created | Completed |
| Prometheus installed using Helm | Verified |
| Node Exporter pod running | Verified |
| Kube State Metrics pod running | Verified |
| Prometheus server running | Verified |
| Pushgateway disabled | Verified |
| Grafana installed using Helm | Verified |
| Grafana pod running | Verified |
| Grafana service accessible | Verified |
| Grafana UI accessed | Verified |
| Prometheus configured as Grafana data source | Verified |
| `up` PromQL query executed | Verified |
| `node_uname_info` query executed | Verified |
| `kube_pod_info` query executed | Verified |

## 13. Project Limitations and Future Improvements

This project focuses on the fundamental Prometheus and Grafana monitoring workflow.

The following features were intentionally not included in the current implementation:

- Alertmanager and alert notification configuration.
- Persistent storage for Prometheus and Grafana.
- Custom Grafana dashboards.
- Application-specific metrics and instrumentation.
- Log aggregation using Loki.
- Distributed tracing using Tempo or OpenTelemetry.
- Production-grade authentication, access control and secret management.

Possible future improvements include:

1. Configure persistent storage for monitoring data.
2. Create Kubernetes CPU, memory and pod-health dashboards.
3. Configure Prometheus alerting rules and Alertmanager.
4. Integrate application-level metrics.
5. Extend monitoring to logs and distributed tracing.

These are potential enhancements and are not part of the completed lab.

## 14. Conclusion

This lab successfully demonstrates how to build a lightweight Kubernetes monitoring environment using K3d, Prometheus, Node Exporter, Kube State Metrics and Grafana.

Prometheus was deployed using Helm and configured to collect node-level and Kubernetes object metrics.

Grafana was deployed separately and integrated with Prometheus using its internal Kubernetes service DNS.

Metric availability and connectivity were validated using PromQL queries through Grafana Explore.

The project also provided practical experience with Kubernetes deployments, services, DaemonSets, Helm chart configuration, port forwarding, Git synchronization and troubleshooting.

**The final outcome is a working Prometheus and Grafana monitoring environment running inside a K3d Kubernetes cluster.**

---

**Repository:** [k3d-sre-monitoring-lab](https://github.com/SaiKumar7596/k3d-sre-monitoring-lab)

**Tools:** K3d | K3s | Kubernetes | Helm | Prometheus | Node Exporter | Kube State Metrics | Grafana | GitHub Codespaces
