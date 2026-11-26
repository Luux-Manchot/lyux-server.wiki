# 💾 Stockage NAS multi-années & contrôle des sessions

Architecture de gestion des utilisateurs (`prenom.nom` via Samba-AD), stockage NAS sur **plusieurs années scolaires** (redoublements inclus), synchronisation différentielle entre postes et politique de sessions simultanées par rôle.

> **Code concerné** : `lyux-server-api/src/sessions.py` · `src/rbac.py` (permission `sessions.multi`) · `src/admin_routes.py` (`/api/v1/sessions/login-check`, `/logout`)
> **Côté poste** : `lyux-desktop/applications/enrollment/src/session_sync.py`, `pam_auth_hook.py`

---

## 1. 🗂️ Structure du stockage NAS (`/srv/samba/`)

**Règle d'or** : les dossiers personnels ne sont **jamais** rangés par classe ni par année de promotion. Un élève qui redouble ou change de filière conserve son espace intact, sans déplacement de données.

```text
/srv/samba/
├── homes/
│   └── <uid_immuable>/          # Dossier personnel permanent (toute la scolarité)
│       ├── Documents/
│       ├── Bureau/
│       └── Projets/
├── classes/
│   └── <annee_scolaire>/        # Ex : 2026-2027
│       └── <classe>/            # Ex : 1G1, T-NSI
│           ├── Cours/           # Profs R/W, Élèves R
│           └── Devoirs/         # Boîte de dépôt étanche
├── commun/                      # Ressources partagées établissement
└── archives/
    └── <annee_depart>/          # Comptes archivés (lecture seule avant purge RGPD)
        └── <uid_immuable>/
```

### 🔄 Transitions annuelles (redoublement, changement de classe, départ)

- **Passage en classe supérieure ou redoublement** : le compte reste `active`, `/srv/samba/homes/<uid>/` **ne change jamais** ; seul le groupe de classe (`memberOf`) est mis à jour.
- **Départ / fin de scolarité** : passage en statut `archived`, transfert en lecture seule vers `/srv/samba/archives/<annee>/<uid>/` pour une période de grâce (ex. 6 mois) avant suppression conforme RGPD.

---

## 1bis. 📁 Quotas & partages pédagogiques

Dès l'ouverture de session, les dossiers réseau sont montés de façon transparente par le module PAM **`pam_mount`** :

| Dossier | Contenu | Quota / droits |
|---|---|---|
| `~/Espace_Personnel` | Dossier personnel privé, identique sur tous les postes | **5 Go** élèves · **20 Go** profs |
| `~/Partages_Classes/<Classe>/Distribution/` | Sujets de TP distribués par le prof | **Lecture** élèves · **Écriture** prof |
| `~/Partages_Classes/<Classe>/Depot_Devoirs/` | Boîte de dépôt des devoirs | ACL POSIX + **sticky bit `1773`** : un élève dépose son devoir sans voir ni modifier celui des autres |
| `~/Partages_Classes/<Classe>/Cours/` | Cours partagés | Montage SMB3 direct (pas de copie locale) |

---

## 2. 🔄 Synchronisation différentielle (connexion / déconnexion)

1. **Vérification serveur** — `POST /api/v1/sessions/login-check` :
   - le poste vérifie que l'utilisateur existe, contrôle la politique de session du rôle,
   - et récupère le chemin NAS (`/srv/samba/homes/<uid>`), `last_machine` et `last_sync_at`.
2. **Récupération au login (delta uniquement)** :
   - si l'utilisateur s'est connecté ailleurs la dernière fois (`last_machine != hostname`) ou n'a pas ses derniers fichiers en local, seuls les fichiers **absents ou plus récents** sont rapatriés (`rsync -av --update`) ;
   - les dossiers communs (`Cours`, `Devoirs`) restent montés directement en **SMB3** via `pam_mount`, sans copie locale.
3. **Envoi au logout** — `POST /api/v1/sessions/logout` :
   - seuls les fichiers créés/modifiés localement sont poussés vers le NAS ; le serveur met à jour `last_machine` et `last_sync_at`.

---

## 3. 🚦 Contrôle des sessions simultanées selon le rôle

La permission RBAC **`sessions.multi`** (matrice *Rôles & Permissions*) détermine si un compte peut ouvrir plusieurs sessions simultanées :

| Rôle | `sessions.multi` par défaut | Comportement si déjà connecté ailleurs |
|---|:---:|---|
| Élève (`eleve`) | `false` | Connexion refusée (`409`) : *« Utilisateur déjà connecté sur le poste `<hostname>` »* |
| Professeur (`enseignant`) | `true` | Sessions multiples autorisées |
| Vie scolaire (`viesco`) | `false` | Configurable dans la matrice RBAC |
| Direction (`direction`) | `true` | Sessions multiples autorisées |
| Technicien (`technicien`) | `true` | Sessions multiples autorisées |
| Administrateur (`admin`) | `true` | Sessions multiples autorisées |

---

## 4. ✅ Critères de validation

1. Un élève connecté sur `PC-A` reçoit un refus explicite sur `PC-B`.
2. Un prof / technicien / admin peut se connecter sur plusieurs postes si `sessions.multi` est actif.
3. À la connexion sur un nouveau poste, seuls les fichiers absents ou modifiés depuis la dernière session sont synchronisés.
4. Un changement de classe ou un redoublement ne modifie **jamais** le chemin `/srv/samba/homes/<uid>`.

---

## 🔗 Voir aussi

- [Schéma du manifeste de profil](Schema-manifeste-profil)
- [Dépôts applicatifs signés](Depots-applicatifs-signes)
- [Wiki `lyux-desktop`](https://github.com/Luux-Manchot/lyux-desktop/wiki) *(côté poste : `session_sync.py`, `pam_auth_hook.py`)*
