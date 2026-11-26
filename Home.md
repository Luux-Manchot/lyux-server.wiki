# 🧰 Wiki LyuX Server

Bienvenue sur le wiki de **`lyux-server`** — l'**API**, l'**annuaire**, le **stockage** et l'**infrastructure** LyuX.

> 💡 Ce wiki documente tout ce qui concerne le **serveur** : comptes & rôles, sessions, NAS/Samba, profils & paquets, supervision.
> Le **poste client** (applications, UX, enrôlement, dépannage TTY) est sur [`lyux-desktop`](https://github.com/Luux-Manchot/lyux-desktop/wiki).
> La **build ISO / Ansible** vit dans les docs du repo [`lyux-os-builder/docs`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs) (pas de wiki dédié).
> L'ancien wiki `Luux-Manchot/LyuX` reste archivé comme index historique.

---

## 🗂️ Carte des sources (repo → wiki)

| Page wiki | Source principale |
|---|---|
| Architecture & philosophie | `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` §1 *(migré ici)* |
| Services web & accès directs | `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` §2 + §9 *(migré ici, identifiants retirés)* |
| Salles pilotes & profils | `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` §4 *(migré ici)* |
| Stockage NAS & sessions | `os-builder/docs/GUIDE_STOCKAGE_NAS_ET_SESSIONS.md` + `GUIDE_UTILISATEUR_COMPLET.md` §8 *(migrés ici)* |
| Schéma du manifeste de profil | `os-builder/docs/SCHEMA_MANIFESTE_PROFIL.md` *(migré ici)* |
| Dépôts applicatifs signés | `os-builder/docs/DEPOTS_APPLICATIFS_ETAPE_4.md` *(migré ici)* |
| Guide utilisateur poste (partie poste) | [`lyux-desktop` wiki](https://github.com/Luux-Manchot/lyux-desktop/wiki/Guide-utilisateur-poste) |

---

## 🔀 Docs restant à scinder

| Document | État |
|---|---|
| `.github/docs/GUIDE_UTILISATEUR_COMPLET.md` | ✅ **scindé** — parties serveur ici, parties poste sur [`lyux-desktop`](https://github.com/Luux-Manchot/lyux-desktop/wiki), §6 (environnement de test local) **non migré** (hors périmètre wiki), comptes de test **non reproduits** |
| `.github/docs/PROJECT.md`, `TEST_INFRA.md` | 🗃️ lus par les tests — restent dans le repo |

---

## 🔗 Écosystème LyuX

| Repo | Rôle | Doc |
|---|---|---|
| `lyux-server` | API, annuaire, NAS, profils, supervision | **Vous êtes ici** |
| `lyux-desktop` | Poste client, apps, UX KDE | [Wiki](https://github.com/Luux-Manchot/lyux-desktop/wiki) |
| `lyux-os-builder` | ISO, Ansible, déploiement | 📁 [`docs/`](https://github.com/Luux-Manchot/lyux-os-builder/tree/master/docs) |
| `LyuX` *(archivé)* | Ancien monorepo / index historique | [Wiki](https://github.com/Luux-Manchot/LyuX/wiki) |
