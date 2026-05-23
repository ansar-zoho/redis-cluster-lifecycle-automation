# Redis Cluster Lifecycle Automation Tool

## Project Overview

This project automates provisioning and lifecycle management of a Redis Cluster using:

- Docker
- Ubuntu Containers
- SSH
- Ansible
- Redis Cluster
- Bash Automation

The project simulates enterprise Redis lifecycle operations including:

- Cluster provisioning
- Configuration automation
- Data seeding
- Cluster verification
- Rolling upgrades
- Health validation

---

# Architecture

## Infrastructure

- 6 Ubuntu containers
- Docker bridge networking
- Static IP addressing
- SSH-enabled managed nodes

## Redis Cluster Topology

| Node | Role | IP |
|------|------|------|
| redis-node-1 | Master | 10.10.0.11 |
| redis-node-2 | Master | 10.10.0.12 |
| redis-node-3 | Master | 10.10.0.13 |
| redis-node-4 | Replica | 10.10.0.14 |
| redis-node-5 | Replica | 10.10.0.15 |
| redis-node-6 | Replica | 10.10.0.16 |

---

# Project Structure

```text
zoho-project/
├── ansible/
├── infra/
├── docs/
├── screenshots/
├── scripts/
│   └── redis-tool
