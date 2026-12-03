# 01 — Architecture Cloud & Environnement Microsoft 365

## 1. Contexte & Besoins du Projet

Ce projet répond au besoin d'une jeune entreprise en phase de démarrage nécessitant un socle informatique complet, fiable et évolutif sans investissement matériel lourd sur site (*On-Premise*).

### Objectifs principaux
* **Visibilité & Présence en ligne :** Hébergement d'un serveur web performant et sécurisé (HTTPS).
* **Communication & Collaboration :** Mise en place de la messagerie professionnelle et des outils collaboratifs (articulation entre serveur mail dédié et **Microsoft 365**).
* **Protection des données :** Sauvegardes automatisées et externalisées des serveurs, bases de données et données critiques.
* **Sécurité & Maîtrise des coûts :** Architecture dimensionnée au plus juste pour une TPE/PME en lancement, avec durcissement système et filtrage réseau strict.

## 2. Vue d'Ensemble de l'Architecture

L'infrastructure repose sur une séparation claire entre les ressources hébergées sur le cloud (instances/VMs) et les services managés **Microsoft 365**, le tout orchestré par la zone DNS publique.

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 45, 'rankSpacing': 60, 'curve': 'basis'}}}%%
flowchart TB

    %% UTILISATEURS & CLIENTS
    subgraph USERS["UTILISATEURS & VISITEURS"]
        direction LR
        Visiteurs["🌍 Visiteurs Internet<br/>Navigation Web (HTTPS)"]
        Collab["💼 Collaborateurs Entreprise<br/>Postes / Mobiles"]
    end

    %% DNS & SÉCURITÉ PÉRIMÉTRIQUE
    DNS["🧭 Gestion DNS Publique<br/>Enregistrements A / MX / SPF / DKIM / DMARC"]

    Visiteurs -->|Requêtes Web| DNS
    Collab -->|Accès Mail & Outils| DNS

    %% INFRASTRUCTURE CLOUD (HÉBERGEMENT)
    subgraph CLOUD["INFRASTRUCTURE CLOUD (Instances & Stockage)"]
        direction LR
        FW["🔥 Pare-feu Cloud & OS<br/>Filtrage strict des ports"]
        WEB["🌐 Serveur Web<br/>Site Vitrine / Apps & TLS"]
        MAIL["✉️ Serveur Mail<br/>Relais SMTP / Services Mail"]
        BKP["💾 Stockage Sauvegarde<br/>Snapshots & Backups Isolés"]

        FW -->|80 / 443 TCP| WEB
        FW -->|25 / 465 / 587 / 993| MAIL
        WEB -.->|Sauvegarde fichiers & BDD| BKP
        MAIL -.->|Sauvegarde boîtes & conf| BKP
    end

    %% ÉCOSYSTÈME MICROSOFT 365
    subgraph M365["ENVIRONNEMENT MICROSOFT 365"]
        direction LR
        EXO["📧 Exchange Online<br/>Messagerie Collaborative"]
        OD["☁️ OneDrive & SharePoint<br/>Stockage & Partage Fichiers"]
        ENTRA["🔐 Entra ID (Azure AD)<br/>Gestion Identités & MFA"]
    end

    DNS -->|Routage Web & Mail| FW
    DNS -->|Enregistrements MX / Autodiscover| EXO
    MAIL <-->|Relais / Flux hybrides ou applicatifs| EXO

    %% STYLES CONTRASTÉS
    style USERS fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#f8fafc
    style DNS fill:#0f766e,stroke:#ccfbf1,stroke-width:2px,color:#ffffff
    style CLOUD fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style M365 fill:#1e293b,stroke:#f59e0b,stroke-width:2px,color:#f8fafc

    style Visiteurs fill:#334155,stroke:#cbd5e1,stroke-width:1.5px,color:#ffffff
    style Collab fill:#334155,stroke:#cbd5e1,stroke-width:1.5px,color:#ffffff

    style FW fill:#991b1b,stroke:#fecaca,stroke-width:1.5px,color:#ffffff
    style WEB fill:#0284c7,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style MAIL fill:#0369a1,stroke:#e0f2fe,stroke-width:1.5px,color:#ffffff
    style BKP fill:#6d28d9,stroke:#ede9fe,stroke-width:1.5px,color:#ffffff

    style EXO fill:#d97706,stroke:#fef3c7,stroke-width:1.5px,color:#ffffff
    style OD fill:#b45309,stroke:#fef3c7,stroke-width:1.5px,color:#ffffff
    style ENTRA fill:#92400e,stroke:#fef3c7,stroke-width:1.5px,color:#ffffff
```

## 3. Répartition des Briques & Rôles

| Composant | Environnement | Rôle & Responsabilités |
|---|---|---|
| Zone DNS | Hébergeur / Registrar | Résolution des noms de domaine (@, www), routage mail (MX), authentification et réputation mail (SPF, DKIM, DMARC) |
| Serveur Web | Instance Cloud Linux | Hébergement du site internet et des applications web de l'entreprise, chiffrement SSL/TLS automatique (Let's Encrypt) |
| Serveur Mail | Instance Cloud Linux | Gestion des flux de messagerie dédiés / relais applicatif et boîtes spécifiques selon l'architecture retenue |
| Microsoft 365 | Cloud SaaS Microsoft | Suite collaborative (Exchange Online, Teams, OneDrive, SharePoint) et gestion centralisée des comptes utilisateurs (Entra ID) |
| Sauvegardes | Stockage Cloud Isolé | Snapshots d'instances et sauvegardes planifiées externalisées (fichiers web, bases de données, configurations) |
4. Choix d'Architecture & Sécurité Initiale
 * Segmentation & Filtrage : Utilisation combinée du pare-feu réseau de l'hébergeur cloud et du pare-feu local de chaque instance (UFW / iptables) afin de n'ouvrir que les ports strictement nécessaires (80, 443, ports mail sécurisés, SSH restreint).
 * Authentification & Identité : Activation de l'authentification multifacteur (MFA) sur les comptes d'administration cloud et sur les comptes utilisateurs Microsoft 365 dès la mise en service.
 * Évolutivité : Dimensionnement initial léger permettant d'augmenter rapidement les ressources (vCPU, RAM, stockage) à mesure que l'activité de l'entreprise se développe.
<FollowUp label="On passe maintenant à la rédaction du fichier 02-deploiement-et-services.md ?" query="Oui, 01-architecture-cloud.md est bon. Rédige maintenant le contenu complet pour 02-deploiement-et-services.md."/>

