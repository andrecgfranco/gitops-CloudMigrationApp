# Scripts Repository

This repository contains the scripts used to run and maintain the GKE cluster.

## GitHub Actions

Whenever a change is pushed to the repository, the scripts are reapplied and any changes are applied to the cluster. If components are manually taken down (e.g. `kubectl delete deployments`), the "Rerun Jobs" action must be used to reapply the scripts.

## Services

All services include a ConfigMap, a Service (which exposes the services internally to one another), a Deployment (which configures the deployment itself), resource definitions, and probes. They also include a Secret (which configures credentials in the absence of a secrets manager) and an HPA, which configures application scaling.

## Database

The database scripts do not include a Secret or an HPA. They include a PVC, which configures the persistent volume in the cloud, a Service that exposes the database internally, and an importer to run the Python program that inserts dataset data into the database.

## Other Scripts

Other included services are the monitoring services for the Auth-Forum service, which include Prometheus and Grafana. The Location service also includes deployments and services for its cache-aside implementation.

Finally, Ingress handles public routes and expects Google Cloud to assign an external IP to the application.
