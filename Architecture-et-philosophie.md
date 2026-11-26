# 🏛️ Architecture & philosophie du système

**LyuX** remplace les déploiements scolaires traditionnels par un écosystème Linux pérenne, robuste et sécurisé :

- **Centralisation totale** — utilisateurs, groupes et quotas gérés dans l'annuaire **Samba-AD / LDAP**. Aucun état critique n'est stocké localement sur les postes.
- **Expérience graphique moderne** — démarrage direct sur **KDE Plasma (X11)** avec thème sobre et gestionnaire de session **SDDM** (pas d'installateur textuel).
- **Zéro « fait-maison »** — assemblage strict d'outils éprouvés et maintenus par la communauté : Cockpit, Samba-AD, LDAP Account Manager, Veyon, GLPI, Uptime Kuma, Traefik.

```mermaid
flowchart TD
    subgraph SERVEUR ["🏛️ Serveur central LyuX (Docker & services réseau)"]
        AUTH["Annuaire Samba-AD / LDAP"]
        LAM_SRV["LDAP Account Manager"]
        COCKPIT_SRV["Cockpit Web Admin"]
        GLPI_SRV["GLPI Helpdesk"]
        KUMA_SRV["Uptime Kuma"]
        SHARES["Partages NFS / CIFS (//homes & //classes)"]
    end

    subgraph SALLE_B204 ["🏫 Salle B204 — NSI / Informatique"]
        PROF_B204["b204-prof (Veyon Master)"]
        PC1_B204["b204-pc01 (KDE + Veyon Service)"]
        PC2_B204["b204-pc02 (KDE + Veyon Service)"]
    end

    subgraph SALLE_S102 ["🔬 Salle S102 — Sciences / Physique-SVT"]
        PROF_S102["s102-prof (Veyon Master)"]
        PC1_S102["s102-pc01 (KDE + Veyon Service)"]
        PC2_S102["s102-pc02 (KDE + Veyon Service)"]
    end

    AUTH <-->|SSSD / Kerberos / SDDM| SALLE_B204 & SALLE_S102
    SHARES <-->|pam_mount auto à la session| SALLE_B204 & SALLE_S102
    PROF_B204 -.->|Supervision RSA| PC1_B204 & PC2_B204
    PROF_S102 -.->|Supervision RSA| PC1_S102 & PC2_S102
```

---

## 🔗 Voir aussi

- [Services web & accès directs](Services-web-et-acces)
- [Salles pilotes & profils](Salles-pilotes-et-profils)
- [Stockage NAS & sessions](Stockage-NAS-et-sessions)
