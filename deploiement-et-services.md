# 02 — Déploiement & Mise en Service (Web, Mail & Microsoft 365)

## 1. Provisionnement & Durcissement Initial des Instances Cloud

Avant l'installation des services applicatifs, chaque instance cloud (Linux) suit un socle commun de configuration et de sécurité :

- **Système & Mises à jour :** Déploiement d'une image Linux minimale (Debian / Ubuntu Server), configuration du fuseau horaire (`Europe/Paris`) et mise à jour complète des paquets système.
- **Sécurisation des accès SSH :**
    - Création d'un compte d'administration dédié avec privilèges `sudo`.
    - Désactivation de la connexion directe `root` (`PermitRootLogin no`) et de l'authentification par mot de passe au profit des clés SSH (`Ed25519`).
- **Filtrage & Protection active :**
    - Activation du pare-feu local (`UFW`) avec politique par défaut `deny incoming`.
    - Installation et configuration de **Fail2ban** pour bannir automatiquement les tentatives d'intrusion (SSH, Web, Mail).

## 2. Déploiement du Serveur Web (HTTPS & Sécurité Applicative)

Le serveur web assure la présence en ligne de l'entreprise (site vitrine) :

- **Stack Web :** Serveur web (**Apache**), moteur **PHP-FPM** et base de données (**MariaDB** / **MySQL**) isolée en écoute locale (`127.0.0.1`).
- **Chiffrement TLS automatique :** Génération et renouvellement automatique des certificats SSL/TLS via **Certbot (Let's Encrypt)** avec redirection forcée de `HTTP (80)` vers `HTTPS (443)`.
- **Durcissement HTTP :**
    - Masquage de la version du serveur web (`server_tokens off`).
    - Ajout des en-têtes de sécurité (`HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`).
    - Gestion fine des permissions fichiers et isolation des répertoires web.

## 3. Mise en Place du Serveur Mail & Délivrabilité

La messagerie constitue un service critique pour le démarrage d'une entreprise : elle nécessite une configuration rigoureuse pour garantir que les e-mails légitimes arrivent en boîte de réception et non en spam.

- **Architecture Mail :**
    - **MTA (Postfix)** pour le routage et l'envoi sécurisé des messages (TLS obligatoire sur les soumissions `465`/`587`).
    - **MDA (Dovecot)** pour l'accès aux boîtes aux lettres via **IMAPS (`993`)** avec chiffrement TLS.
    - Protection anti-spam et filtrage des connexions abusives (**Rspamd** / **Fail2ban**).

## 4. Déploiement & Intégration de Microsoft 365

En complément avec l'infrastructure cloud, l'environnement **Microsoft 365** a été configuré pour doter l'entreprise d'outils collaboratifs complets :

1. **Création du Tenant & Ajout du Domaine :** Rattachement du nom de domaine de l'entreprise dans le centre d'administration Microsoft 365 et validation via enregistrement DNS `TXT`.
2. **Configuration DNS & Flux de Messagerie :**
    - Paramétrage des enregistrements `MX`, `CNAME` (*Autodiscover*, *Teams*, *MDM*) et inclusion des serveurs Microsoft dans l'enregistrement `SPF` (`include:spf.protection.outlook.com`) ainsi que l'activation de **DKIM** et **DMARC** côté Exchange Online.
    - Configuration éventuelle d'un **connecteur SMTP / relais applicatif** permettant au serveur web ou au serveur mail cloud d'envoyer des notifications métiers de manière authentifiée.
3. **Gestion des Identités & Sécurité (Entra ID) :**
    - Création des comptes utilisateurs, boîtes partagées (`contact@`, `facturation@`) et groupes de distribution.
    - Activation obligatoire de l'authentification multifacteur (**MFA**) pour les administrateurs et les collaborateurs.
    - Structuration des espaces collaboratifs **OneDrive** et **SharePoint** avec gestion des droits d'accès.
