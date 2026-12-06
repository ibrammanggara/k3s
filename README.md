# ngelab k3s multi-node

### node1 control-plane (linux ubuntu)

1. buat token dengan perintah

```
openssl rand -hex 32
```
simpan kode token

2. install k3s dengan token tadi

```
sudo apt update && sudo apt install curl -y
curl -sfL https://get.k3s.io | K3S_TOKEN=<TOKEN> sh -s - server --cluster-init
```

### node2 worker (linux ubuntu)

1. install worker dengan token dan tambahkan alamat ip server control-plane di `<IP-NODE1>`

```
sudo apt update && sudo apt install curl -y

curl -sfL https://get.k3s.io | K3S_TOKEN=<TOKEN> sh -s - agent --server https://<IP-NODE1>:6443
```

