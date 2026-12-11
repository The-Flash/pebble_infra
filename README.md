# Pebble infrastructure

Kubernetes configuration for [Pebble Notes](https://github.com/The-Flash/pebbles), with a base and a `black` environment overlay.

Render the configuration:

```sh
kubectl kustomize overlays/black
```

## Access the API

The `pebbles` ClusterIP Service routes HTTP traffic on port 80 to ready application Pods on port 8000. Within the `default` namespace, the API is available at `http://pebbles`; from another namespace, use `http://pebbles.default.svc.cluster.local`.

For local access, forward the Service port:

```sh
kubectl -n default port-forward service/pebbles 8000:80
```

Open <http://localhost:8000/docs> for Swagger UI or <http://localhost:8000/health> for the health check. Enter your API key using **Authorize** to call the notes endpoints. The Service is internal to the cluster; port forwarding makes it accessible on your local machine.

## API key Secret

The Deployment reads `API_KEY` from the `pebble-secrets` Kubernetes Secret. Create the Secret in the same namespace as the Deployment before deploying. With your chosen key exported as `API_KEY`:

```sh
kubectl create secret generic pebble-secrets --from-literal=API_KEY="$API_KEY"
kubectl apply -k overlays/black
```

The local `base/secrets.yaml` file is ignored by Git and is not included in the Kustomization. If you already maintain that file, you can create the Secret with `kubectl apply -f base/secrets.yaml` instead of the `kubectl create secret` command above. Keep the actual key out of Git; the Deployment's `secretKeyRef` is safe to commit.

After changing the Secret, restart the application to load the new environment variable:

```sh
kubectl rollout restart deployment/pebbles-data-service
```

The image `pebbles:0.2.0` must be available to your cluster. `kind-config.yaml` defines a local kind cluster; the base includes a hostPath PersistentVolume for local development.
