---
layout: page
title: Serveur NAS d'auto-hébergement (PiNAS)
description: Conception matérielle et logicielle d'un NAS et homelab auto-hébergé sur Raspberry Pi 5 avec grappe RAID 5 de SSD, Docker, reverse proxy TLS et authentification centralisée
importance: 1
category: /perso
related_publications: false
mermaid:
  enabled: true
  zoomable: true
---

Projet personnel né du besoin de disposer d'un stockage réseau local fiable à partir de composants compacts et de récupération, puis progressivement enrichi en un véritable **homelab d'auto-hébergement** permettant d'exploiter une suite complète de services cloud privés tout en maîtrisant de bout en bout l'infrastructure matérielle, système et réseau.

- **Contexte :** Projet personnel continu (depuis 2025).
- **Matériel :** Raspberry Pi 5 (8 Go), carte d'extension PCIe Radxa Penta SATA HAT, 4 SSD SATA III (250 Go) de récupération, alimentation 12 V (≥ 4–5 A).
- **Stack logicielle :** Linux (Raspberry Pi OS Lite), OpenMediaVault, RAID 5 logiciel (`mdadm`), Docker & Docker Compose, Portainer, SWAG (Nginx + Let's Encrypt), Authelia, WireGuard.

<div class="row mt-3">
    <div class="col-sm-6 mt-3 mt-md-0 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/pinas-assembled.jpg" title="PiNAS assemblé et en fonctionnement" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Le serveur PiNAS assemblé et en fonctionnement : Raspberry Pi 5, carte Radxa Penta SATA HAT et 4 SSD SATA 2,5" maintenus verticalement.
</div>

## 1. Conception matérielle et intégration

L'objectif matériel était d'obtenir un serveur silencieux, compact et sobre en énergie tout en réutilisant des disques SSD existants :

- **Calcul & bus de stockage :** un **Raspberry Pi 5 (8 Go de RAM)** couplé à un **Radxa Penta SATA HAT** relié au port **PCIe** via une nappe FPC, permettant de connecter jusqu'à 4 disques SATA 2,5" directement sur la carte.
- **Adaptation mécanique :** le dissipateur thermique du Raspberry Pi interférant avec le connecteur d'alimentation DC du HAT, trois ailettes ont été usinées/découpées proprement pour garantir un montage sans contrainte mécanique tout en conservant un refroidissement efficace.
- **Stockage redondant :** **4 SSD SATA III de 250 Go** récupérés et montés en grappe **RAID 5**, offrant une tolérance à la défaillance d'un disque, complétés par une stratégie de sauvegarde sur un support externe distinct (le RAID assurant la disponibilité, non la sauvegarde).
- **Dimensionnement électrique :** une alimentation **12 V / 4–5 A** unique alimente simultanément le HAT, le Raspberry Pi et les quatre SSD, avec une marge suffisante pour encaisser environ **30 W** en pleine charge.

<div class="row mt-3">
    <div class="col-sm-8 mt-3 mt-md-0 mx-auto">
        {% include figure.liquid loading="eager" path="assets/img/projects/pinas-hat-assembly.jpg" title="Assemblage Raspberry Pi 5 et Radxa Penta SATA HAT" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Intégration du Radxa Penta SATA HAT sur entretoises laiton avec sa liaison PCIe FPC et ses 4 ports SATA 2,5".
</div>

## 2. Architecture système, réseau et sécurité

Le serveur repose sur **Raspberry Pi OS Lite** complété par **OpenMediaVault (OMV)** pour l'administration bas niveau : gestion du RAID 5 logiciel, limitation des écritures sur la carte système (plugin *flashmemory*), suivi des températures CPU, gestion des sauvegardes USB et support VPN (**WireGuard**) pour l'administration distante sécurisée.

L'ensemble des applications est isolé dans des conteneurs **Docker** (administrés via **Portainer** par stacks Compose) connectés à un réseau Docker interne dédié. L'accès distant s'appuie sur une architecture cloisonnée en défense en profondeur :

- **Reverse proxy & chiffrement TLS :** **SWAG** (basé sur Nginx) constitue le point d'entrée unique pour le trafic HTTPS et automatise l'émission ainsi que le renouvellement des certificats TLS via Let's Encrypt.
- **Authentification centralisée :** **Authelia** est intégré au reverse proxy en tant que couche d'authentification (SSO / double facteur) afin de filtrer les requêtes en amont avant toute redirection vers les services protégés.
- **Veille de sécurité :** **Diun** surveille automatiquement la publication de nouvelles images Docker et envoie des alertes de mise à jour, permettant de maintenir la pile logicielle à jour rapidement.

```mermaid
flowchart LR
    User["Utilisateur (HTTPS)"] --> DNS["Résolution DNS"]
    DNS --> Proxy["Reverse Proxy (SWAG / Nginx + TLS)"]
    Proxy <--> Auth["Portail d'authentification (Authelia SSO / 2FA)"]
    subgraph DockerNet["Réseau Docker interne isolé"]
        NC["Nextcloud + Collabora"]
        Trilium["Trilium Notes"]
        AI["Open-WebUI"]
        Auto["n8n & utilitaires"]
    end
    Proxy --> NC
    Proxy --> Trilium
    Proxy --> AI
    Proxy --> Auto
```

## 3. Services auto-hébergés

De simple NAS domestique, la plateforme a évolué vers un écosystème complet de services personnels et d'expérimentation :

| Catégorie | Services | Usage principal |
| :--- | :--- | :--- |
| **Cloud & bureautique** | **Nextcloud + Collabora Online** | Alternative souveraine aux drives publics : stockage multi-utilisateurs, synchronisation, visualisation PDF/Markdown et édition collaborative de documents (texte, tableur, présentation). |
| **Gestion des connaissances** | **Trilium Notes** | Base de connaissances hiérarchique auto-hébergée, utilisée notamment pour documenter l'architecture, les procédures de déploiement et la maintenance du homelab. |
| **IA locale & automatisation** | **Open-WebUI**, **n8n** | Interface web d'accès à des modèles de langage hébergés localement (sur poste GPU dédié) enrichis par recherche web via API, et automatisation de workflows. |
| **Exploitation & outils** | **Portainer**, **Beszel Agent**, **Diun**, **Stirling-PDF** | Orchestration des conteneurs, supervision légère des ressources, alertes de mises à jour d'images Docker et boîte à outils PDF locale. |

## 4. Retour d'expérience, compromis et perspectives

La mise en place et l'exploitation quotidienne de cette infrastructure ont permis de confronter concrètement les bénéfices et les contraintes de l'auto-hébergement :

- **Points forts :** souveraineté complète sur les données personnelles, maîtrise du coût sur le long terme par rapport aux abonnements cloud, modularité totale et montée en compétences pratique en administration Linux, stockage RAID, conteneurisation Docker, reverse proxy TLS et sécurisation d'accès.
- **Contraintes assumées :** responsabilité intégrale de la disponibilité, de la politique de sauvegarde et du maintien en conditions de sécurité (mises à jour régulières, cloisonnement réseau), ainsi qu'une extension de capacité de stockage plus structurante que sur un service managé.
- **Piste d'évolution :** déploiement d'un **serveur de messagerie Matrix** auto-hébergé afin d'étendre l'autonomie numérique aux communications chiffrées de bout en bout.
