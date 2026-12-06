# ngelab k3s

### server1 (linux ubuntu)

1. buat token dengan perintah

```
openssl rand -hex 32
```

2. install k3s dengan token tadi

```
sudo apt update && sudo apt install curl -y
curl -sfL https://get.k3s.io | K3S_TOKEN=<TOKEN> sh -s - server --cluster-init
```

3. 
