# 03 — Sauvegardes & Plan de Reprise d'Activité (PRA)

## 1. Approche & Dimensionnement (Contexte TPE / Démarrage)

L'entreprise étant en phase de lancement et n'ayant pas d'activité critique nécessitant une haute disponibilité temps réel (cluster actif/actif coûteux), la stratégie de résilience privilégie une **architecture simple, économique et fiable** :

- **Objectif de perte de données maximale admissible (RPO) :** **24 heures** (sauvegarde quotidienne automatique effectuée la nuit).
- **Objectif de temps de reprise (RTO) :** **Quelques heures (2h à 4h)** pour redéployer une instance et restaurer les données en cas d'incident majeur.
- **Principe clé :** Éviter toute perte définitive des données métiers (site web, bases de données, configurations, messagerie) grâce à des **sauvegardes externalisées et automatisées**, indépendantes du serveur principal.

---

## 2. Périmètre & Fréquence des Sauvegardes

| Composant | Données sauvegardées | Méthode & Destination | Fréquence & Rétention |
| --- | --- | --- | --- |
| **Serveur Web** | Fichiers du site (`/var/www`), dumps bases de données (`mysqldump`), configurations Nginx/Apache & certificats | Script automatisé (`cron`) + envoi chiffré vers un stockage externe (Object Storage / espace dédié isolé) | **Quotidienne** (nuit) — Rétention glissante de **7 à 14 jours** + 1 sauvegarde mensuelle |
| **Serveur Mail** | Boîtes aux lettres (`Maildir`), configurations Postfix/Dovecot, clés DKIM | Sauvegarde incrémentale chiffrée vers le stockage externe isolé | **Quotidienne** — Rétention de **14 jours** |
| **Instances Cloud** | Image complète de l'instance système | **Snapshots cloud automatisés** (avant mise à jour majeure ou hebdomadaire) | **Hebdomadaire** + snapshot manuel avant intervention critique |
| **Microsoft 365** | Boîtes Exchange Online, fichiers OneDrive & SharePoint | Rétention native Microsoft 365 (corbeille / historique de versions) et export périodique des données sensibles | **Continue** (historique de versions natif M365) |

---

## 3. Automatisation & Sécurisation des Sauvegardes

- **Externalisation obligatoire :** Les archives ne restent pas uniquement sur le disque local de l'instance (inutile en cas de corruption disque ou de compromission) ; elles sont transférées automatiquement vers un **stockage distant isolé**.
- **Intégrité & Chiffrement :** Les transferts s'effectuent via flux chiffré (`SFTP` / `HTTPS` / `Rclone`) et les archives sensibles sont protégées avant stockage.
- **Rotation automatique :** Purge automatique des sauvegardes expirées afin de maîtriser l'espace consommé et éviter tout dépassement de quota ou surcoût cloud.

---

## 4. Plan de Reprise d'Activité (PRA) & Tests de Restauration

En cas d'incident (erreur de manipulation, corruption logicielle, panne d'instance ou compromission), la reprise suit une procédure simple en 4 étapes :

1. **Diagnostic & Isolation :** Identifier l'origine de l'incident (service arrêté, base corrompue ou instance inaccessible) et isoler le serveur si un doute de sécurité existe.
2. **Provisionnement d'une instance propre :** Restaurer le dernier snapshot sain ou déployer une nouvelle instance Linux propre chez l'hébergeur cloud.
3. **Restauration des données :** Réimporter les fichiers web, restaurer la base de données (`mysql < backup.sql`), replacer les configurations des services et vérifier les certificats TLS.
4. **Bascule & Validation :** Mettre à jour l'enregistrement DNS (`A` / `MX`) si l'adresse IP publique a changé, puis tester l'accès HTTPS et l'envoi/réception d'e-mails.

### Contrôle périodique

- **Vérification des logs :** Contrôle régulier de la bonne exécution des tâches de sauvegarde nocturnes.
- **Test de restauration :** Réalisation d'un test concret de restauration (base de données et fichiers) sur un environnement temporaire après la mise en production initiale, puis ponctuellement, afin de s'assurer que les sauvegardes sont réellement exploitables.
