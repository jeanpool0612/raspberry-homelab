# 🍓 Raspberry Pi Homelab: Pi-hole + Prometheus + Grafana

Homelab doméstico montado en una **Raspberry Pi 4** con **Docker Compose**. Hace dos cosas:

- 🛡️ **Bloquea anuncios y rastreadores** en la red local con **Pi-hole**, que funciona como servidor DNS.
- 📊 **Monitoriza la Raspberry en tiempo real** (CPU, RAM, disco, red y temperatura) con **Prometheus + Grafana**.

<p align="center">
  <img src="screenshots/IMG_5634.jpg" alt="Raspberry Pi 4 en su caja" width="48%">
  <img src="screenshots/IMG_5636.jpg" alt="Raspberry Pi 4 por dentro" width="48%">
</p>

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

**Los 4 contenedores funcionando** (`docker ps`)

<p align="center"><img src="screenshots/Captura%20desde%202026-12-19%2018-44-07.png" alt="docker ps" width="100%"></p>

**Grafana: monitorización de la Raspberry** (dashboard Node Exporter Full)

<p align="center"><img src="screenshots/7.png" alt="Grafana dashboard" width="100%"></p>

**Pi-hole: panel de control con tráfico real**

<p align="center"><img src="screenshots/8.png" alt="Pi-hole dashboard" width="100%"></p>

**Pi-hole: dominios de publicidad bloqueados**

<p align="center"><img src="screenshots/9.png" alt="Pi-hole query log" width="100%"></p>

<details>
<summary>Más capturas del proceso</summary>

<table>
<tr>
<td align="center"><img src="screenshots/2.png" alt="SSH" width="420"><br><sub>Conexión por SSH</sub></td>
<td align="center"><img src="screenshots/1.png" alt="Docker hello-world" width="420"><br><sub>Docker funcionando</sub></td>
</tr>
<tr>
<td align="center"><img src="screenshots/4.png" alt="Pi-hole login" width="420"><br><sub>Login de Pi-hole</sub></td>
<td align="center"><img src="screenshots/6.png" alt="Grafana login" width="420"><br><sub>Login de Grafana</sub></td>
</tr>
<tr>
<td align="center" colspan="2"><img src="screenshots/5.png" alt="Pi-hole recién instalado" width="420"><br><sub>Pi-hole recién instalado</sub></td>
</tr>
</table>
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
