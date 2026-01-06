This page documents all available tools exposed by the kube-mcp MCP server for interacting with Kubernetes clusters.

> Most tools require Kubernetes API permissions, ensure RBAC access has been configured appropriately. See [RBAC](https://github.com/cturner8/kube-mcp/wiki/RBAC) and [Configuration Options](https://github.com/cturner8/kube-mcp/wiki/Configuration-Options) for additional info.

## get_config_map

Get a config map in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the config map
- `namespace` (string): The namespace of the config map

## get_deployment

Get a deployment in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the deployment
- `namespace` (string): The namespace of the deployment

## get_ingress

Get an ingress in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the ingress
- `namespace` (string): The namespace of the ingress

## get_namespace

Get a namespace in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the namespace

## get_node

Get a node in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the node

## get_persistent_volume

Get a persistent volume in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the persistent volume

## get_persistent_volume_claim

Get a persistent volume claim in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the pvc
- `namespace` (string): The namespace of the pvc

## get_pod

Get a pod in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the pod
- `namespace` (string): The namespace of the pod

## get_secret

Get a secret in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the secret
- `namespace` (string): The namespace of the secret

## get_server_version

Get the Kubernetes API server version details.

**Arguments:** None

## get_service

Get a service in the Kubernetes cluster.

**Arguments:**

- `name` (string): The name of the service
- `namespace` (string): The namespace of the service

## list_config_maps

List the config maps in the Kubernetes cluster.

**Arguments:**

- `namespace` (string, optional): The namespace of the config maps

## list_deployments

List the deployments in the Kubernetes cluster.

**Arguments:**

- `namespace` (string, optional): The namespace of the deployments

## list_events

List the events in the Kubernetes cluster.

**Arguments:**

- `namespace` (string, optional): The namespace of the events

## list_ingresses

List the ingresses in the Kubernetes cluster.

**Arguments:**

- `namespace` (string, optional): The namespace of the ingress(es)

## list_namespaces

List the namespaces in the Kubernetes cluster.

**Arguments:** None

## list_nodes

List the nodes in the Kubernetes cluster.

**Arguments:** None

## list_persistent_volume_claims

List the persistent volume claims in the Kubernetes cluster.

**Arguments:**

- `namespace` (string, optional): The namespace of the pvcs

## list_persistent_volumes

List the persistent volumes in the Kubernetes cluster.

**Arguments:** None

## list_pods

List the pods in the Kubernetes cluster.

**Arguments:**

- `namespace` (string, optional): The namespace of the pods

## list_secrets

List the secrets in the Kubernetes cluster.

**Arguments:**

- `namespace` (string, optional): The namespace of the secrets

## list_services

List the services in the Kubernetes cluster.

**Arguments:**

- `namespace` (string, optional): The namespace of the services
