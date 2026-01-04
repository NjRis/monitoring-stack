📊 Monitoring Stack — Prometheus + Grafana + Node Exporter

Cette stack fournit un système complet de monitoring local pour Windows, basé sur **Docker**, **Prometheus**, **Grafana** et **Node Exporter**.  
Elle permet de surveiller ton PC comme un serveur professionnel : CPU, RAM, disque, réseau, processus, etc.

---

## 🚀 Fonctionnalités

- Monitoring système complet (CPU, RAM, disque, réseau)
- Dashboards Grafana prêts à l’emploi
- Collecte de métriques via Node Exporter
- Configuration Prometheus simple et extensible
- Déploiement rapide via Docker Compose
- Compatible Windows, Linux, WSL2

---

🌐 Accès aux interfaces
Prometheus	http://localhost:9090
Grafana	http://localhost:3000

## 📁 Structure du projet

monitoring-stack/
├── docker-compose.yml
├── prometheus.yml
└── README.md

## 🛠️ Installation

### 1. Cloner le projet

```bash
git clone https://github.com/<ton-user>/monitoring-stack
cd monitoring-stack
docker compose up -d
docker ps
