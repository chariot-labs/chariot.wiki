Welcome to the chariot wiki!

# Install

```
git clone https://github.com/bk201/chariot.git
cd chariot/deploy/charts
helm install --create-namespace --namespace rook-ceph chariot ./chariot
cd rook-ceph-cluster
helm install --namespace rook-ceph rook-ceph-cluster rook-ceph-cluster-v1.9.6.tgz -f values-override.yaml
```

# Install NDM
```
helm repo add chariot https://chariot-labs.github.io/charts
helm repo update
helm install --namespace rook-ceph ndm chariot/node-disk-manager
```