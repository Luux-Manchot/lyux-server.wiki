# 📦 Dépôts applicatifs signés & application des profils

> **Code concerné** : `lyux-server-api/src/apt_repo.py` · `profile_trust.py`
> **Côté poste** : `lyux-desktop/applications/enrollment/src/profile_applier.py`

---

## 1. 🏗️ Architecture retenue

- **Dépôt APT pilote signé** : `apt_repo.py` construit des paquets `.deb` LyuX (ex. `lyux-profile-standard_1.0.0_all.deb`) et génère `Packages`, `Packages.gz`, `Release` et `Release.ed25519` sous `/api/v1/apt-repo/...`.
- **Autorité de signature** : manifestes de profils et `Release` signés en **Ed25519** (`profile_trust.py`). `apt-cacher-ng` reste un **cache optionnel** et n'est jamais considéré comme un dépôt signé.
- **Catalogue strict** : seuls les paquets Debian (`APPROVED_DEBIAN_PACKAGES`) et Flatpak (`APPROVED_FLATPAKS`) du catalogue sont acceptés. Aucun champ `command`, `script` ou URL hors sources approuvées n'est toléré.

---

## 2. 💻 Application côté client

1. `profile_applier.py` récupère le manifeste signé via `GET /api/v1/client/profile-manifest`.
2. Vérifie la **signature Ed25519**, télécharge dans un répertoire temporaire sécurisé, contrôle **taille + SHA-256**.
3. Installe les `.deb` approuvés (`dpkg -i`).
4. Applique la configuration KDE/X11 (`DisplayServer=x11`, Wayland non activé).
5. Rapporte l'état et les versions installées via `POST /api/v1/client/profile-report`.

> 🛡️ En cas d'échec de téléchargement ou d'installation, `rollback_profile()` restaure le dernier profil valide et signale `rolling_back` au serveur.

---

## 🔗 Voir aussi

- [Schéma du manifeste de profil](Schema-manifeste-profil)
- [Stockage NAS & sessions](Stockage-NAS-et-sessions)
- [Wiki `lyux-desktop`](https://github.com/Luux-Manchot/lyux-desktop/wiki)
