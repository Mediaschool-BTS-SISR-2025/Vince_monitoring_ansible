# Monitoring Stack - Ansible Deployment

## Description

Ce projet déploie une stack de monitoring complète avec Docker et Ansible.
Services inclus : Prometheus, Grafana, Loki, Alertmanager, Node Exporter, cAdvisor, Blackbox Exporter, Promtail.

---

## Structure du projet

```
monitoring-ansible/
├─ inventories/hosts.yml
├─ main.yml
├─ roles/
│  └─ monitoring/
│     ├─ tasks/main.yml
│     └─ files/monitoring/
│        ├─ prometheus/
│        │  └─ prometheus.yml
│        ├─ grafana-conf/
│        ├─ loki/
│        ├─ blackbox/
│        └─ alertmanager/
└─ README.md
```

---

## Variables

* `monitoring_dir`: répertoire cible sur le serveur pour copier les configs.
* `docker_network_name`: nom du réseau Docker interne.

---

## Inventaire Ansible (inventories/hosts.yml)

```yaml
all:
  hosts:
    monitoring-server:
      ansible_connection: local
      ansible_become: yes
      ansible_become_method: sudo
```

---

## Playbook Ansible (main.yml)

```yaml
- name: Deploy monitoring stack
  hosts: monitoring-server
  become: yes

  vars:
    monitoring_dir: /home/etykx/monitoring
    docker_network_name: monitoring-network

  roles:
    - monitoring
```

---

## Roles - Tasks (roles/monitoring/tasks/main.yml)

```yaml
- name: Create monitoring directory
  file:
    path: "{{ monitoring_dir }}"
    state: directory

- name: Create Docker network
  community.docker.docker_network:
    name: "{{ docker_network_name }}"
    state: present

- name: Copy local monitoring configuration
  ansible.posix.synchronize:
    src: "{{ playbook_dir }}/files/monitoring/"
    dest: "{{ monitoring_dir }}"
    recursive: yes
    delete: no

- name: Copy Alertmanager configuration
  copy:
    src: "{{ playbook_dir }}/files/monitoring/alertmanager/"
    dest: "{{ monitoring_dir }}/alertmanager/"
    owner: root
    group: root
    mode: '0755'

- name: Start Docker Compose stack
  community.docker.docker_compose_v2:
    project_src: "{{ monitoring_dir }}"
    state: present
```

---

## Docker Compose Services

* **cAdvisor**: `http://<host>:8080` → métriques Docker
* **Node Exporter**: `http://<host>:9100` → métriques système
* **Prometheus**: `http://<host>:9090` → collecte et visualisation des métriques
* **Grafana**: `http://<host>:3000` → dashboards
* **Loki**: `http://<host>:3100` → logs centralisés
* **Alertmanager**: `http://<host>:9093` → gestion des alertes
* **Blackbox Exporter**: `http://<host>:9115` → checks externes
* **Promtail**: collecte les logs système et les envoie à Loki

Chaque service est déployé sur un réseau interne Docker avec IP fixe :

| Service       | IP interne | Port exposé |
| ------------- | ---------- | ----------- |
| cAdvisor      | 10.14.7.10 | 8080        |
| Node Exporter | 10.14.7.20 | 9100        |
| Prometheus    | 10.14.7.30 | 9090        |
| Grafana       | 10.14.7.40 | 3000        |
| Loki          | 10.14.7.50 | 3100        |
| Promtail      | 10.14.7.60 | -           |
| Blackbox      | 10.14.7.70 | 9115        |
| Alertmanager  | 10.14.7.80 | 9093        |

---

## Installation

1. Installer Ansible et collections nécessaires :

```bash
sudo apt update
sudo apt install ansible python3-pip git -y
pip3 install ansible-core
ansible-galaxy collection install community.docker
```

2. Copier vos fichiers de configuration dans `roles/monitoring/files/monitoring/`
3. Définir l’inventaire et les variables.
4. Lancer le playbook :

```bash
ansible-playbook -i inventories/hosts.yml main.yml --ask-become-pass
```

5. Accéder aux interfaces via les ports indiqués.

---

## Notes

* Les secrets (tokens Grafana, mots de passe) **ne doivent pas être inclus dans le dépôt**. Utiliser `.gitignore` pour les protéger.
* Le réseau Docker interne est fixe pour faciliter les connections inter-services.
