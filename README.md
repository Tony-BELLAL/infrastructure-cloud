# Infrastructure Cloud — Hébergement Web, Messagerie, Microsoft 365 & Sauvegardes

![Environnement](https://img.shields.io/badge/Environnement-Cloud%20%26%20M365-blue)

![Services](https://img.shields.io/badge/Services-Web%20%7C%20Mail%20%7C%20Entra%20ID-green)

![Statut](https://img.shields.io/badge/Statut-En%20production-brightgreen)

## 1. Présentation du Projet

Ce dépôt documente la conception, le déploiement et l'exploitation d'une **infrastructure cloud complète** mise en place pour accompagner le démarrage d'une jeune entreprise.

L'architecture combine des **instances cloud Linux durcies** (hébergement web, serveur mail dédié et stockage de sauvegarde externalisé) avec l'écosystème collaboratif **Microsoft 365**, en privilégiant un dimensionnement réaliste, sécurisé et maîtrisé financièrement pour une TPE en lancement.

---

## 2. Sommaire de la Documentation

| Module | Contenu |
| --- | --- |
| **01-architecture-cloud.md** | Contexte du projet, schéma global d'architecture, routage DNS et répartition Cloud / Microsoft 365 |
| **02-deploiement-et-services.md** | Durcissement des instances Linux, serveur web HTTPS, serveur mail (SPF/DKIM/DMARC) et intégration Microsoft 365 |
| **03-sauvegardes-et-pra.md** | Stratégie de sauvegarde externalisée adaptée à une petite entreprise (RPO 24h / RTO 2–4h) et plan de reprise d'activité |
| **04-supervision-et-exploitation.md** | Surveillance de disponibilité, alertes (certificats TLS, disque, réputation mail) et routines de maintenance |

---

## 3. Périmètre Technique Déployé

- **Serveur Web :** Hébergement sécurisé (Nginx/Apache, base de données isolée, certificats SSL/TLS automatisés via Let's Encrypt, en-têtes de sécurité HTTP).
- **Serveur Mail & Délivrabilité :** Messagerie sécurisée (Postfix / Dovecot TLS), configuration complète de la zone DNS (`MX`, `PTR`, `SPF`, `DKIM`, `DMARC`) et protection anti-spam/anti-bruteforce.
- **Microsoft 365 :** Déploiement du tenant, gestion des identités et du MFA via **Entra ID**, messagerie **Exchange Online** et espaces collaboratifs **OneDrive / SharePoint**.
- **Sauvegardes & Résilience :** Sauvegardes nocturnes automatisées et externalisées vers un stockage isolé, complétées par des snapshots cloud réguliers.
- **Sécurité & Supervision :** Filtrage pare-feu strict (`UFW` + pare-feu cloud), accès SSH par clés uniquement, bannissement actif (**Fail2ban**) et suivi continu des services et certificats.
