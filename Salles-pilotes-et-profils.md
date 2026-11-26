# 🏫 Salles pilotes & profils pédagogiques

Deux profils de salles complets, adaptés aux matières enseignées. La **configuration exacte** (salles, bâtiments, profils) est déclarée côté serveur et affectée aux postes à l'enrôlement.

> **Code concerné** : catalogue des salles (`main.py` → `ROOM_CATALOG`), profils (`profiles.py`), affectation à l'enrôlement (`/api/v1/enroll/*`)

---

## 🖥️ Salle B204 — Informatique / NSI & Mathématiques

- **Poste enseignant** `b204-prof`
  - Supervision : **Veyon Master** (clé privée de contrôle de la salle).
  - Profils applicatifs : Python, VS Code, Thonny IDE, GeoGebra, LibreOffice.
- **Postes élèves** `b204-pc01`, `b204-pc02`
  - Réception : **Veyon Service** (daemon en arrière-plan).
  - Profils applicatifs : Thonny, VS Code, IDLE, Turtle, SQLite Browser, Firefox (marque-pages pédagogiques).

## 🔬 Salle S102 — Sciences / Physique-Chimie & SVT

- **Poste enseignant** `s102-prof`
  - Supervision : **Veyon Master**.
  - Profils applicatifs : Avogadro, Tracker, Audacity, LibreOffice Calc.
- **Postes élèves** `s102-pc01`, `s102-pc02`
  - Réception : **Veyon Service**.
  - Profils applicatifs : Avogadro, Tracker, Stellarium, PyMOL, GDM.

---

## 📦 En quoi consiste un « profil »

Un profil de salle regroupe : paquets approuvés, thème du bureau, verrouillage kiosk et affectation des dossiers de classe. Il est **signé (Ed25519)** puis appliqué par le poste → voir [Schéma du manifeste de profil](Schema-manifeste-profil) et [Dépôts applicatifs signés](Depots-applicatifs-signes).

---

## 🔗 Voir aussi

- [Stockage NAS & sessions](Stockage-NAS-et-sessions)
- Côté poste : [Guide utilisateur](https://github.com/Luux-Manchot/lyux-desktop/wiki/Guide-utilisateur-poste) · [Supervision Veyon](https://github.com/Luux-Manchot/lyux-desktop/wiki/Guide-utilisateur-poste#4--supervision-pédagogique-veyon)
