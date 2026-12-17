# Krkn-Visualize

This repo is very similar to [dittybopper](https://github.com/cloud-bulldozer/performance-dashboards/tree/master), this will be used to help users visualize their krkn runs as well as general data and performance of their clusters

# How to run 
```
cd krkn-visualize
export ES_URL=<elasticsearch url>
export ES_USERNAME=<elasticsearch username>
export ES_PASSWORD=<elasticsearch password>
```


NOTE: The deploy with the elastic search variables set will create the elasticsearch data sources but the index patterns 

On Kubernetes Cluster
```
./deploy.sh
```

On OpenShift Cluster
```
./deploy.sh -c oc
```

**Deploys a mutable Grafana pod with default dashboards for monitoring system submetrics during workload/benchmark runs.**

**Options:**
- `-c <kubectl_cmd>`: The command to use for k8s admin (defaults to `kubectl`).
- `-n <namespace>`: The namespace in which to deploy the Grafana instance (defaults to `krkn-visualize`).
- `-p <grafana_pass>`: The password to configure for the Grafana admin user (defaults to `admin`).
- `-i <dash_path>`: Import dashboard from given path. Using this flag will bypass the deployment process and only do the import to an already-running Grafana pod. Can be a local path or a remote URL beginning with http.
- `-d`: Delete an existing deployment (namespace and Grafana).
- `-t`: The (t)prometheus url to use for the Prometheus datasource (if openshift will use https://prometheus-k8s.openshift-monitoring.svc.cluster.local:9091, if kuberenetes will use prometheus url in pod: prometheus-operated in `monitoring` namespace)
- `b`: The (b)earer token to use for the Prometheus datasource (if openshift will auto create a new token, don't need for prometheus in kubernetes )
- `-h`: Show help message and exit.

**Example Usage:**
```sh
./deploy.sh                       # Deploy Grafana in 'krkn-visualize' namespace with default password
./deploy.sh -n myns -p secret     # Deploy in 'myns' namespace with custom password
./deploy.sh -i dashboard.json     # Import dashboard to running Grafana
./deploy.sh -d                    # Delete deployment and namespace
```


## Manual Prometheus Set up of Datasource
To manually set up a Prometheus datasource in Grafana using a Prometheus URL and bearer token from OpenShift:

1. **Retrieve Prometheus URL and Bearer Token from OpenShift:**
   - Get the Prometheus route URL (for OpenShift monitoring, often called `prometheus-k8s`):
     ```sh
     oc get route prometheus-k8s -n openshift-monitoring -o jsonpath="https://{.spec.host}{'\n'}"
     ```
   - Get the token for a user or service account with permission to access Prometheus:
     ```sh
     oc sa get-token prometheus-k8s -n openshift-monitoring
     ```
     Alternatively, log in as a user with sufficient rights and run:
     ```sh
     oc whoami --show-token
     ```

2. **Add Prometheus Data Source in Grafana:**
   1. Log into Grafana as an admin user.
   2. In the sidebar, hover over the gear icon (⚙️) and select **Data Sources**.
   3. Click **Add data source**.
   4. Select **Prometheus** as the data source type.
   5. In the **HTTP** section, set the **URL** to your OpenShift Prometheus URL (from step 1, including `https://`).
   6. In **Auth** section:
      - Enable **With Credentials**.
      - Set **Auth Type** to **Bearer Token** (if shown).
      - If no dedicated field:
        - Expand the **HTTP Headers** section.
        - Add a custom header:
          - Name: `Authorization`
          - Value: `Bearer <PASTE-YOUR-TOKEN-HERE>`
   7. (Optional, but recommended) Set **Skip TLS Verify** to `true` if using self-signed OpenShift certs, or add the OpenShift CA cert.
   8. Click **Save & Test** at the bottom of the page to verify the connection.

**Tip:**  
If Grafana is running as a pod in your OpenShift cluster, you can mount a service account token file into the container for automated rotation (advanced; see OpenShift docs).

**References:**
- [OpenShift documentation: Prometheus](https://docs.openshift.com/container-platform/latest/monitoring/configuring-the-monitoring-stack.html)
- [Grafana documentation: Add Prometheus data source](https://grafana.com/docs/grafana/latest/datasources/prometheus/)



## Manual Set Up for Krkn Dashboards
After the grafana dashboard has been created, you'll need to add in data sources to connect to your local elasic search 

You'll need to create 3 data sources connecting to krkn-telemetry, krkn-metrics and krkn-alerts indexes or the indexes you defined [here](https://github.com/krkn-chaos/krkn/blob/main/config/config.yaml#L75-L77)
1. Log in as admin user
2. Find Configuration tab and click Data Sources
3. Click new data source
4. Add a name for the data source, be sure the name contains "Telemetry", "Metrics", and "Alerts" for the corresponding indexes so our dashboards can properly find them
5. Add the URL of your elasticsearch
6. Add authentication into elastic search
7. Give the corresponding index name you're configuring under Elasticsearch details
8. Remove the @ from before the timestamp field (Alerts needs created_at)
9. Save & test
10. Repeat for each index

# Adding a New Dashboard
1. Create folder under assets 
2. Create panels.libsonnet, queries.libsonnet, and variables.libsonnet under the newly created folder
3. Create jsonnet file under General or if its specific to kubernetes, k8s
4. Run `make`

The **PVC Utilization** dashboard is available under General. Its PVC panels use Prometheus kubelet volume statistics (`kubelet_volume_stats_used_bytes`, `kubelet_volume_stats_capacity_bytes`, and `kubelet_volume_stats_available_bytes`) for live usage; namespace and PVC filters, claim counts, and requested capacity use kube-state-metrics. Raw block PVCs attached to a VMI are not visible to kubelet as filesystems, so their guest-side usage appears in a separate VMI section when KubeVirt guest filesystem metrics are exposed. That section requires a working guest agent and uses the VMI and guest mount point filters; it reports guest filesystem usage and does not automatically associate a mount point with a PVC. Choose a Prometheus datasource and Grafana refreshes the dashboard every 30 seconds by default.

## Running via Docker (Dockerfile.deploy)

`Dockerfile.deploy` packages `deploy.sh` into a container image, letting you deploy Grafana without installing any local dependencies. All `deploy.sh` CLI options are exposed as environment variables.

### Build the image

```sh
# Run `make build` first to generate the rendered dashboards, then build the image
make build
make build-deploy-image
```

### Environment variables

| Variable | deploy.sh flag | Default |
|---|---|---|
| `K8S_CMD` | `-c` | `kubectl` |
| `GRAFANA_PASSWORD` | `-p` | `admin` |
| `NAMESPACE` | `-n` | `krkn-visualize` |
| `DELETE` | `-d` | `false` |
| `PROMETHEUS_URL` | — | auto-detected |
| `PROMETHEUS_BEARER` | — | auto-fetched via oc |
| `ES_URL` | — | empty |
| `ES_USERNAME` | — | empty |
| `ES_PASSWORD` | — | empty |
| `GRAFANA_IMAGE` | — | `quay.io/krkn-chaos/visualize-grafana:opensearch-latest` |
| `GRAFANA_INSTALL_PLUGINS` | — | `grafana-opensearch-datasource` |
| `KUBECONFIG` | — | `/root/.kube/config` |

> **Note on the OpenSearch plugin:** Grafana 11.0 removed the OpenSearch
> datasource from core Grafana, so it must be provided as a plugin. The default
> `GRAFANA_IMAGE` (`quay.io/krkn-chaos/visualize-grafana:opensearch-latest`,
> built from `Dockerfile.grafana`) ships with the plugin pre-installed, which
> works on egress-restricted clusters. If you point `GRAFANA_IMAGE` at a stock
> `grafana/grafana` image, Grafana installs `GRAFANA_INSTALL_PLUGINS` at
> container startup instead — this requires the pod to reach grafana.com, and a
> failed download is the usual cause of "An error occurred within the plugin"
> on OpenSearch-backed panels.

### Kubeconfig options

Pick whichever approach fits your setup:

**1. Mount to the default path (no extra env var needed):**
```sh
docker run --rm -e K8S_CMD=oc \
  -v ~/.kube/config:/root/.kube/config:ro \
  krkn-visualize
```

**2. Mount a single kubeconfig file to a custom path:**
```sh
docker run --rm -e K8S_CMD=oc \
  -e KUBECONFIG=/kubeconfig \
  -v /path/to/my/kubeconfig:/kubeconfig:ro \
  krkn-visualize
```

**3. Mount your entire `.kube` directory (useful for multiple contexts):**
```sh
docker run --rm -e K8S_CMD=oc \
  -v ~/.kube:/root/.kube:ro \
  krkn-visualize
```

### Example usage

```sh
# Deploy on OpenShift, passing ES credentials from your local environment
# (-e VARNAME without a value reads the variable from your shell)
docker run --rm \
  -e K8S_CMD=oc \
  -e ES_URL \
  -e ES_USERNAME \
  -e ES_PASSWORD \
  -v ~/.kube/config:/root/.kube/config:ro \
  krkn-visualize

# Deploy on OpenShift with a custom password
docker run --rm \
  -e K8S_CMD=oc \
  -e GRAFANA_PASSWORD=secret \
  -v ~/.kube/config:/root/.kube/config:ro \
  krkn-visualize

# Delete an existing deployment
docker run --rm \
  -e K8S_CMD=oc \
  -e DELETE=true \
  -v ~/.kube/config:/root/.kube/config:ro \
  krkn-visualize

# Deploy on vanilla Kubernetes with a custom Prometheus URL
docker run --rm \
  -e PROMETHEUS_URL=http://prometheus.monitoring.svc:9090 \
  -v ~/.kube/config:/root/.kube/config:ro \
  krkn-visualize
```

## Import Dashboard After Grafana Creation
Edit import file to point to newly created rendered json. Note the grafana version needs to match the grafannot listed [here](https://github.com/krkn-chaos/visualize/blob/main/templates/jsonnetfile.lock.json#L18), will hit loading errors if not 
```sh
cd krkn-visualize
./import.sh -i ../rendered/<folder>/<dashboard_name>.json

```
**Options:**
- `-c <kubectl_cmd>`: The command to use for k8s admin (defaults to `kubectl`).
- `-n <namespace>`: The namespace in which to deploy the Grafana instance (defaults to `krkn-visualize`).
- `-p <grafana_pass>`: The password to configure for the Grafana admin user (defaults to `admin`).
- `-i <dash_path>`: Import dashboard from given path. Using this flag will bypass the deployment process and only do the import to an already-running Grafana pod.
- `-l <grafana_url>`: Local grafana url to use when importing the dashboards, won't execute kubernetes commands
- `-h`: Show help message and exit.