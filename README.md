# 🍓 Raspberry Pi Homelab: Pi-hole + Prometheus + Grafana

Homelab doméstico montado en una **Raspberry Pi 4** con **Docker Compose**. Hace dos cosas:

- 🛡️ **Bloquea anuncios y rastreadores** en la red local con **Pi-hole**, que funciona como servidor DNS.
- 📊 **Monitoriza la Raspberry en tiempo real** (CPU, RAM, disco, red y temperatura) con **Prometheus + Grafana**.

![Raspberry Pi 4](screenshots/01-raspberry.jpg)

## 🧱 Arquitectura

```mermaid
flowchart LR
    PC[💻 PC / móvil] -- consultas DNS --> PH[Pi-hole :53]
    PH -- dominio de anuncios --> X[🚫 0.0.0.0]
    PH -- dominio normal --> UP[DNS externo]
    NE[Node Exporter :9100] -- métricas --> PR[Prometheus :9090]
    PR -- datos --> GR[Grafana :3000]
    subgraph RPi[Raspberry Pi 4 · Docker]
        PH
        NE
        PR
        GR
    end
```

| Servicio | Para qué sirve | Puerto |
|---|---|---|
| **Pi-hole** | DNS con bloqueo de anuncios | 53 (DNS), 8080 (web) |
| **Node Exporter** | Mide CPU, RAM, disco, red y temperatura | 9100 (interno) |
| **Prometheus** | Guarda las métricas cada 15 s | 9090 |
| **Grafana** | Muestra las métricas en paneles | 3000 |

## 🛠️ Hardware y software

- Raspberry Pi 4 (2 GB RAM) con microSD de 512 GB
- Raspberry Pi OS Lite 64-bit, conectada por cable al router
- IP fija reservada en el router (DHCP)
- Docker + Docker Compose

## 🚀 Instalación

```bash
# 1. Instalar Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER   # cerrar sesión y volver a entrar

# 2. Clonar el repo
git clone https://github.com/jeanpool0612/raspberry-homelab.git
cd raspberry-homelab

# 3. Configurar contraseñas
cp .env.example .env
nano .env

# 4. Arrancar
docker compose up -d
docker ps
```

| Panel | URL |
|---|---|
| Pi-hole | `http://IP_DE_LA_PI:8080/admin` |
| Grafana | `http://IP_DE_LA_PI:3000` (usuario `admin`) |
| Prometheus | `http://IP_DE_LA_PI:9090` |

**En Grafana:** *Connections → Data sources → Prometheus* con la URL `http://prometheus:9090`, y después *Dashboards → Import* con el ID **1860** (Node Exporter Full).

**Para usar Pi-hole:** pon la IP de la Raspberry como DNS en el dispositivo o en el router.

## 📸 Capturas

**Los 4 contenedores funcionando**
![docker ps](screenshots/04-docker-ps.png)

**Grafana: monitorización de la Raspberry**
![Grafana](screenshots/09-grafana-dashboard.png)

**Pi-hole: panel de control**
![Pi-hole](screenshots/06-pihole-dashboard.png)

**Pi-hole: dominios de publicidad bloqueados**
![Query log](screenshots/07-pihole-query-log.png)

<details>
<summary>Más capturas del proceso</summary>

![SSH](screenshots/02-ssh.png)
![Docker hello-world](screenshots/03-docker-hello-world.png)
![Pi-hole login](screenshots/05-pihole-login.png)
![Grafana login](screenshots/08-grafana-login.png)
</details>

## 🧠 Qué he aprendido

- Instalar y administrar un **servidor Linux headless** por **SSH**.
- **Docker y Docker Compose**: contenedores, volúmenes, redes internas y variables de entorno.
- **Gestión de secretos**: las contraseñas van en `.env`, fuera del repositorio.
- **DNS**: cómo resuelve nombres un equipo y cómo filtrarlos con Pi-hole.
- **Redes**: escaneo con `nmap` y reserva de IP por DHCP en el router.
- **Monitorización** con Prometheus (recogida de métricas) y Grafana (visualización).

## 🔮 Próximas mejoras

- [ ] Acceso remoto seguro con Tailscale
- [ ] Métricas de Pi-hole dentro de Grafana
- [ ] Alertas de temperatura

---

Proyecto de **Jeanpool Figueroa**, estudiante de ASIR (Administración de Sistemas Informáticos en Red).
