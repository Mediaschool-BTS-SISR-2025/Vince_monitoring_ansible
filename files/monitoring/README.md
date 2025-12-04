# Configuration de l'écosystème de serveurs de métriques

Ce fichier docker-compose.yml configure un écosystème de serveurs de métriques utilisant Docker Compose. L'écosystème se compose des services suivants :

## 1. cAdvisor

- **Hostname:** cadvisor
- **Image:** gcr.io/cadvisor/cadvisor:latest
- **Volumes:**
  - /:/rootfs:ro
  - /var/run:/var/run:rw
  - /sys:/sys:ro
  - /home/debian/docker:/var/lib/docker:ro
- **Command:**
  - --docker_only=true
  - --housekeeping_interval=1s
- **Networks:**
  - internal (IPv4 address: 10.14.7.10)
- **Restart:** always

## 2. Node Exporter

- **Hostname:** nodeexporter
- **Image:** prom/node-exporter:latest
- **Volumes:**
  - /proc:/host/proc:ro
  - /sys:/host/sys:ro
  - /:/rootfs:ro
- **Command:**
  - --path.procfs=/host/proc
  - --path.rootfs=/rootfs
  - --path.sysfs=/host/sys
  - --collector.filesystem.ignored-mount-points=^/(sys|proc|dev|host|etc)($$|/)
- **Networks:**
  - internal (IPv4 address: 10.14.7.20)
- **Restart:** always

## 3. Prometheus

- **Image:** prom/prometheus
- **Volumes:** ./prometheus/:/etc/prometheus/
- **Labels:** (Traefik configuration for reverse proxy)
- **Networks:**
  - internal (IPv4 address: 10.14.7.30)
- **Restart:** always

## 4. Grafana

- **Image:** grafana/grafana
- **Volumes:**
  - grafana-storage:/var/lib/grafana
  - grafana-conf:/usr/share/grafana
- **Depends on:** prometheus
- **Labels:** (Traefik configuration for reverse proxy)
- **Networks:**
  - internal (IPv4 address: 10.14.7.40)
- **Restart:** unless-stopped

## 5. Loki

- **Hostname:** loki
- **Image:** grafana/loki:2.6.1
- **Volumes:** ./config/:/etc/config/
- **Entrypoint:**
  - /usr/bin/loki
  - -config.file=/etc/config/loki.yaml
- **Networks:**
  - internal (IPv4 address: 10.14.7.50)
- **Restart:** unless-stopped

## 6. Promtail

- **Hostname:** promtail
- **Image:** grafana/promtail:2.6.1
- **Volumes:** /var/log:/var/log
- **Command:** -config.file=/etc/promtail/config.yml
- **Networks:**
  - internal (IPv4 address: 10.14.7.60)

## 7. Blackbox Exporter

- **Hostname:** blackbox
- **Image:** bitnami/blackbox-exporter
- **Volumes:**
  - /etc/localtime:/etc/localtime:ro
  - ./blackbox/config.yml:/opt/bitnami/blackbox-exporter/blackbox.yml
- **Labels:** (Traefik configuration for reverse proxy)
- **Networks:**
  - internal (IPv4 address: 10.14.7.70)
- **Restart:** always

## Volumes

- grafana-storage: External volume
- grafana-conf: Local bind mount to /home/debian/container/metric/grafana

## Networks

- internal: IPAM configuration with subnet "10.14.7.0/24"
