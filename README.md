# ngelab k3s multi-node

<img width="781" height="169" alt="image" src="https://github.com/user-attachments/assets/2b3f4865-b294-4391-9a12-064afb43140d" />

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

hapus peringatan ketika menggunakan kubectl tanpa sudo

```
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml .kube/config.yaml
sudo chown $(id -u):$(id -g) .kube/config.yaml
echo 'export KUBECONFIG=~/.kube/config.yaml' >> ~/.bashrc
export KUBECONFIG=~/.kube/config.yaml
```

untuk cek node setelah installasi control-plane(server)

```
kubectl get node
```

### node2 worker (linux ubuntu)

1. install worker dengan token dan tambahkan alamat ip server control-plane di `<IP-NODE1>`

```
sudo apt update && sudo apt install curl -y

curl -sfL https://get.k3s.io | K3S_TOKEN=<TOKEN> sh -s - agent --server https://<IP-NODE1>:6443
```

setelah selesai installasi worker, cek node di server

```
kubectl get node
```

### label node (di node1)

1. cek nama node kubernetes

```
kubectl get nodes -o wide
```

nama node biasanya berbentuk `ip-172-31-x-x`, bukan tag Name di console aws. cocokkan lewat kolom INTERNAL-IP.

2. beri label ke kedua node

```
kubectl label node <NAMA-NODE1> role=control
kubectl label node <NAMA-NODE2> role=worker
```

3. cek labelnya

```
kubectl get nodes -L role
```

kolom ROLE (dari `-L role`) akan menampilkan `control` dan `worker`.

### deploy 5 replika khusus worker

1. buat file `nginx.yaml`

```
nano nginx.yaml
```

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 5
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      nodeSelector:
        role: worker
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
```

2. terapkan dan cek sebarannya

```
kubectl apply -f nginx.yaml
kubectl get pods -o wide
```

kolom NODE untuk kelima pod harus berisi node2 (worker). node1 tidak menerima satu pun.

### ekspos dengan nodeport (akses via ip)

```
kubectl expose deployment nginx --type=NodePort --port=80
kubectl get svc nginx
```

catat port di kolom PORT(S), contoh `80:31444/TCP` berarti nodeport 31444.

akses di browser:

```
http://<IP-PUBLIK-NODE2>:<NODEPORT>
http://<IP-PUBLIK-NODE1>:<NODEPORT>
```

keduanya berhasil, termasuk lewat node1 yang tidak punya pod nginx, karena nodeport terbuka di semua node dan meneruskan ke pod di node2.

### catatan label

- `nodeSelector` hanya mengatur deployment ini. pod lain tanpa nodeSelector masih bisa mendarat di node1.
- hapus label: `kubectl label node <NAMA-NODE> role-`
- kalau tidak ada node yang berlabel `role=worker`, pod baru berstatus `Pending`.
- hanya ada 1 worker, jadi jika node2 mati kelima replika ikut mati. replika baru tersebar antar worker kalau worker-nya bertambah.

# langkah lanjutan (HA)

<img width="788" height="282" alt="image" src="https://github.com/user-attachments/assets/e8696c41-75ec-4c73-b924-d9f80dbc12f0" />

### menambahkan 2 node baru ke role server (total 3 server)

jumlah server harus ganjil. dengan 3 server, klaster tetap jalan walau 1 server mati. jangan berhenti di 2 server.

syarat:
- node1 dipasang dengan `--cluster-init`
- token sama dengan node1
- hostname tiap node unik (cek dengan `hostname`)
- kalau node1 memakai flag tambahan selain `--cluster-init`, pasang juga di server baru

jalankan di node3 dan node4 (tanpa `--cluster-init`):

```
sudo apt update && sudo apt install curl -y

curl -sfL https://get.k3s.io | K3S_TOKEN=<TOKEN> sh -s - server --server https://<IP-NODE1>:6443
```

beri label di node1 untuk kedua server baru:

```
kubectl label node <NAMA-NODE3> <NAMA-NODE4> role=control
```

cek label server:

```
kubectl get nodes -L role
```

kolom ROLES server tampil `control-plane,etcd`.

### uji ketahanan control plane

1. di node1: `sudo systemctl stop k3s`
2. di node3, tunggu sekitar satu menit lalu jalankan:

```
sudo kubectl get nodes
```

node1 tampil `NotReady`, tapi perintah tetap berhasil. pakai `sudo` karena kubeconfig hanya disiapkan di node1.

3. nyalakan lagi di node1: `sudo systemctl start k3s`

jangan matikan 2 server sekaligus. quorum hilang dan kubectl berhenti.

### menambahkan node baru ke role worker

```
curl -sfL https://get.k3s.io | K3S_TOKEN=<TOKEN> sh -s - agent --server https://<IP-NODE1>:6443
```

```
kubectl label node <NAMA-NODE> role=worker
kubectl get nodes -L role
```

pod lama tidak pindah sendiri. supaya pod ikut memakai worker baru:

```
kubectl rollout restart deployment nginx
kubectl get pods -o wide
```

### catatan HA

- 3 server: 1 mati aman, 2 mati kubectl berhenti.
- server: setelah bergabung, alamat `--server` diabaikan karena datanya sudah ada di etcd lokal.
- agent: alamat `--server` menjadi alamat awal, lalu agent mempelajari server lain dan menjaga koneksi ke semuanya.
- untuk node baru, gunakan IP server mana pun yang sedang hidup.
- alamat tetap yang tahan gangguan (misalnya untuk agent baru) butuh load balancer di depan server, di luar cakupan modul ini.

### bersihkan

```
kubectl delete svc nginx
kubectl delete deployment nginx

# di node worker
sudo /usr/local/bin/k3s-agent-uninstall.sh

# di node server
sudo /usr/local/bin/k3s-uninstall.sh
```

uninstall menghapus data klaster, jadi pastikan tidak ada data penting.



