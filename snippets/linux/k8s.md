# K8S

### Just the workloads
```
kubectl get deploy,sts,ds -n default
```

### Pods with node and IP
```
kubectl get pods -n default -o wide
```

### Everything, including configmaps, secrets, ingresses, PVCs (all namespaced resource types)
```
kubectl api-resources --verbs=list --namespaced -o name \
  | xargs -n1 kubectl get -n default --ignore-not-found --show-kind
```

# Flux
```
flux get kustomizations
```

```
flux recconcile kustomization flux-system --with-source
```