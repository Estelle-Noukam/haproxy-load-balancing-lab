# TP HAProxy – Load Balancing avec Node.js

## Description

Ce projet démontre les principes fondamentaux du **load balancing (répartition de charge)** en utilisant **HAProxy** sur un système Ubuntu.

L’objectif est de distribuer les requêtes HTTP entrantes entre deux serveurs web Node.js afin d'améliorer la disponibilité et la performance du service.

---

## Architecture

Client → HAProxy → Serveur Node.js 1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;→ Serveur Node.js 2

Ports utilisés :

- **3000** : Serveur Node.js 1
- **3001** : Serveur Node.js 2
- **8080** : HAProxy (load balancer)
- **8404** : Page de statistiques HAProxy

---

## Technologies utilisées

- Ubuntu 22.04
- Node.js
- HAProxy
- Git

---

## Installation

### Installer Node.js

```bash
sudo apt install nodejs npm
