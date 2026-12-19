# QueenBee — Data Pipeline & API Polyglotte

Passerelle FastAPI et pipeline de données **QueenBee** combinant **PostgreSQL 16**, **MongoDB 7** et **Redis 7** pour le suivi apicole connecté (400 ruches · 8 sites · 3 pays · 115 200 mesures IoT).

## Groupe

- **AYADI** Firas
- **AHMED BACHA** Djamel Eddine
- **BENBRAHIM** Mohammed
- **YAYA** Mohamedhen

---

## Architecture polyglotte

| Base | Rôle | Données principales |
|---|---|---|
| **PostgreSQL 16** | Référentiel relationnel ACID | `sites`, `ruches`, `users`, `recoltes` |
| **MongoDB 7** | Stockage documentaire & fort volume IoT | `hives` (`2dsphere`), `inspections` (`(date, _id)` + `text`), `measures` (unique `(ruche_id, date)`), `rejets` |
| **Redis 7** | Temps réel, cache & sécurité | Cache-Aside (`synthese:<site>`, `mesure:derniere:<id>`), `Hash`, `Set`, `Sorted Set`, `List`, `Pub/Sub` (`alertes:<site>`), sessions, blocage login & rate limiting (Lua) |

---

## Démarrage rapide

```bash
cp .env.example .env
docker compose up --build -d
docker compose ps
docker logs -f queenbee-api
```

- **Swagger UI** : `http://127.0.0.1:8000/docs`
- **Commandes de test** : [docs/commandes_test_mac.md](docs/commandes_test_mac.md) (macOS / Linux) · [docs/commandes_test.md](docs/commandes_test.md) (Windows / PowerShell)
- **Benchmark cache Redis** : `uv run python scripts/benchmark_cache.py`

---

## Vérification environnement Jour 1 (`J1-01`)

Résultat `VERIFICATION REUSSIE` après démarrage Docker, importation et vérification des données MongoDB :

![Vérification des données](Screenshots/Verification_donnees.png)

---

## Livrables & structure du dépôt

- **API & services** : `app/` (`main.py`, `modeles.py`, `db/`, `routeurs/`, `services/coherence.py`)
- **Jeux de données** : `Data/` (`hives.json`, `inspections.json`, `measures.json`)
- **Scripts** : `scripts/` (`ingest_data.py`, `benchmark_cache.py`, `j1_crud.js`, `generate_measures.js`)
- **Requêtes & index MongoDB** : `mongo/` (`requetes_j1.js`, `index_j1.js`)
- **Documentation & gouvernance** :
  - [docs/gouvernance.md](docs/gouvernance.md)
  - [docs/Jour 1/Compte_Rendu_QueenBee.md](docs/Jour 1/Compte_Rendu_QueenBee.md)
  - [docs/Jour 1/J1-04_Architecture_Donnees.md](docs/Jour 1/J1-04_Architecture_Donnees.md)
  - [docs/Jour 1/J1-05_Modele_Documents.md](docs/Jour 1/J1-05_Modele_Documents.md)
  - [docs/Jour 1/rapport_index.md](docs/Jour 1/rapport_index.md)
  - [docs/Jour 1/dictionnaire.md](docs/Jour 1/dictionnaire.md)
- **Présentation** : `presentation/DATA PIPELINE - QUEENBEE (1).pptx`
