# Kubernetes Operations

## Upgrading kubernetes version on GKE

1. Discover available versions
```
gcloud container get-server-config
```

2. Upgrade master
```
gcloud container clusters upgrade ci3-dev --master
```

3. Upgrade nodes
```
gcloud container clusters upgrade ci3-dev --cluster-version=x.y.z
```

### Resources

- https://cloud.google.com/container-engine/docs/clusters/upgrade
- https://groups.google.com/forum/#!forum/gke-release-notes
- https://cloud.google.com/container-engine/release-notes