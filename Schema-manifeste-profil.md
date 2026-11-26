# 🧾 Schéma du manifeste de profil & chaîne de confiance Ed25519

Contrat d'échange entre le **serveur** (émetteur signé) et le **poste client** (vérificateur).

> **Code concerné** : `lyux-server-api/src/profile_trust.py` · `release_registry.py` · endpoints `GET /api/v1/client/profile-manifest`, `GET /api/v1/client/public-keys`
> **Côté poste** : `lyux-desktop/applications/enrollment/src/profile_manifest.py` (`verify` + `rollback_profile`), `profile_applier.py`

---

## 1. 📄 Schéma JSON (`lyux-profile-manifest`, v1)

```json
{
  "schema": "lyux-profile-manifest",
  "schema_version": 1,
  "profile_id": "nsi",
  "profile_version": "2026.11.1",
  "issued_at": "2026-11-25T12:00:00+00:00",
  "expires_at": "2026-12-25T12:00:00+00:00",
  "scope": {
    "building_id": "BAT-C",
    "room_id": "C14",
    "role": "eleve"
  },
  "artifacts": [
    {
      "id": "lyux-profile-nsi",
      "type": "config",
      "name": "lyux-nsi-config.json",
      "url": "https://github.com/Luux-Manchot/lyux-desktop/releases/download/v1.0.0/lyux-nsi-config.json",
      "sha256": "<64-hex-lowercase>",
      "size": 1024
    }
  ],
  "compatibility": {
    "debian": "13",
    "desktop": "plasma6-x11",
    "lyux_client_min": "1.0.0"
  },
  "signature": "<base64url-ed25519-detached-signature>"
}
```

---

## 2. ✅ Règles de validation

- `schema` = `lyux-profile-manifest` et `schema_version` = `1`.
- `profile_id` appartient au catalogue stable (`standard`, `nsi`, `sciences`, `multimedia`, `atelier`, `prof`, `eleve`).
- `issued_at <= now` (tolérance 60 s) **et** `expires_at > now`.
- `scope` (`building_id`, `room_id`, `role`) doit correspondre à l'affectation du poste.
- Chaque artefact : `type` autorisé (`deb`, `flatpak`, `theme`, `config`, `ansible`), URL issue d'une source approuvée, `sha256` (64 hex minuscules), taille strictement positive.
- La signature **Ed25519** est calculée sur la représentation JSON canonique (`sort_keys=True`, sans le champ `signature`).

---

## 3. 🔐 Gestion des clés Ed25519

- Les clés **privées** sont générées et stockées **hors dépôt Git** (`LYUX_KEYS_DIR`, côté serveur uniquement) — avec rotation et clé de secours.
- Les postes ne reçoivent **jamais** de clé privée : seule la clé publique active (et la clé de secours pendant une rotation) est exposée via `GET /api/v1/client/public-keys` ou embarquée dans l'ISO.
- Publication bloquée côté serveur si le manifeste n'est **pas signé** (registre des releases + audit).

---

## 🔗 Voir aussi

- [Dépôts applicatifs signés](Depots-applicatifs-signes)
- [Stockage NAS & sessions](Stockage-NAS-et-sessions)
- Côté poste : [Wiki `lyux-desktop`](https://github.com/Luux-Manchot/lyux-desktop/wiki)
