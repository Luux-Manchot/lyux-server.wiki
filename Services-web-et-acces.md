# 🌐 Services web, accès directs & incidents

Tous les services du serveur tournent en conteneurs **Docker** et sont routés par **Traefik**.

> ⚠️ **Aucun identifiant n'est documenté ici** : mots de passe et jetons vivent dans la configuration locale (`.env` / secrets hors dépôt Git) et dans l'annuaire. Ne jamais les commiter.

---

## 1. 🗂️ Tableau de bord des services

| Service | Rôle | Accès |
|---|---|---|
| 🌐 **LyuX Web Hub** | Portail d'accueil, simulation et enrôlement express | `:8000` *(API + hub)* |
| 👥 **LDAP Account Manager (LAM)** | Comptes élèves, profs, classes et quotas | `:8082` |
| 🎫 **GLPI Helpdesk & Parc** | Tickets d'incidents et inventaire matériel | `:8085` |
| 📈 **Uptime Kuma** | Supervision en temps réel des services | `:3001` |
| 🔀 **Traefik Proxy** | Reverse proxy central et routage des sous-domaines | port d'entrée web |
| 🎛️ **Cockpit Project** | Administration système (disques, logs, réseau) | `:9090` (hôte Linux) |
| 🔐 **LDAP / Kerberos / CIFS** | Annuaire, authentification, partages | `389`/`636`, `88`, `445` |

Ports complets et portées (admin / tous / domaine) : voir la matrice de ports du dépôt `lyux-server`.

---

## 2. 🎫 Gestion des incidents avec GLPI

Pour signaler une panne (écran cassé, clavier manquant, logiciel à mettre à jour) :

1. Sur le bureau KDE, chaque poste dispose du widget **« Signaler un problème »** → [Application Report](https://github.com/Luux-Manchot/lyux-desktop/wiki/Application-Report).
2. L'utilisateur décrit le problème et valide (capture d'écran optionnelle).
3. Le ticket est créé dans **GLPI** avec la machine, la salle et la session ouverte.
4. L'administrateur retrouve tous les tickets centralisés dans l'interface GLPI.

> 🔑 L'accès GLPI se fait avec **le compte administrateur de l'établissement** (annuaire), pas avec un identifiant par défaut.

---

## 🔗 Voir aussi

- [Architecture & philosophie](Architecture-et-philosophie)
- [Salles pilotes & profils](Salles-pilotes-et-profils)
- Côté poste : [Application Report](https://github.com/Luux-Manchot/lyux-desktop/wiki/Application-Report)
