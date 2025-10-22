# 🧠 TP Réseau — Accès externe & Firewall Linux

## 👤 Auteur
- Nom : RENOU Baptiste

---

## 🎯 Objectifs
- Exposer un service d’une VM vers l’extérieur (port forwarding / NAT).
- Mettre en place un pare-feu Linux qui filtre et journalise le trafic.
- Comprendre la notion de DMZ et de routage entre hôte, VM et Internet.

---

## 🏗️ Architecture

| Machine       | Interface | Mode réseau      | IP            |
|--------------|-----------|------------------|--------------|
| Firewall     | enp0s3    | NAT              | 10.0.2.X     |
| Firewall     | enp0s8    | Réseau interne   | 10.0.0.1     |
| Serveur Web  | enp0s3    | Réseau interne   | 10.0.0.2     |

---

## ✅ Phase 1 : Préparation des VMs
### Configuration VirtualBox
- **Firewall** : 2 cartes (NAT + Réseau interne `intnet`)
- **Serveur Web** : 1 carte (Réseau interne `intnet`)

### Plan IP
- Firewall : NAT → DHCP (10.0.2.X), Interne → 10.0.0.1
- Serveur Web : Interne → 10.0.0.2

### Commandes de configuration IP
```bash
# Firewall
nmcli con mod "System enp0s3" ipv4.method auto
nmcli con mod "System enp0s8" ipv4.addresses 10.0.0.1/24 ipv4.method manual
nmcli con up "System enp0s3"
nmcli con up "System enp0s8"

# Serveur Web
nmcli con mod "System enp0s3" ipv4.addresses 10.0.0.2/24 ipv4.method manual
nmcli con mod "System enp0s3" ipv4.gateway 10.0.0.1
nmcli con up "System enp0s3"
```

routeur : ![ip a routeur](image-2.png)
serveur-web : ![ip a SW](image.png)

---

## ✅ Phase 2 : Routage et NAT
### Activer le routage IP
```bash
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### Configurer le NAT avec iptables
```bash
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
sudo iptables -A FORWARD -i enp0s8 -o enp0s3 -j ACCEPT
sudo iptables -A FORWARD -i enp0s3 -o enp0s8 -m state --state ESTABLISHED,RELATED -j ACCEPT
```
Ping vers internet depuis serveur web
![ping 8.8.8.8 depuis Serv-Web](image-1.png)

---

## ✅ Phase 3 : Service HTTP et DNAT
### Créer une page web simple
```bash
sudo mkdir -p /var/www/html
echo "<h1>Bienvenue sur mon serveur Rocky Linux</h1>" | sudo tee /var/www/html/index.html
```

### Lancer le serveur HTTP en arrière-plan
```bash
cd /var/www/html
nohup python3 -m http.server 80 &
```

### Configurer DNAT pour exposer le service
```bash
sudo iptables -t nat -A PREROUTING -i enp0s3 -p tcp --dport 8080 -j DNAT --to-destination 10.0.0.2:80
sudo iptables -A FORWARD -p tcp -d 10.0.0.2 --dport 80 -j ACCEPT
```
Depuis le pc hôte :
![alt text](image-3.png)

---

## ✅ Phase 4 : Filtrage et Logs
### Exemples de règles iptables
```bash
# Bloquer le ping
sudo iptables -A INPUT -p icmp -j DROP

# Bloquer SSH vers le serveur web
sudo iptables -A FORWARD -p tcp --dport 22 -j DROP

# Journaliser le trafic HTTP
sudo iptables -A FORWARD -p tcp --dport 80 -j LOG --log-prefix "HTTP_TRAFFIC: "
```

### Vérifier les logs
```bash
tail -f /var/log/messages
```

