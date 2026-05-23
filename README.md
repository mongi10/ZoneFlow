# ZoneFlow

ZoneFlow est une plateforme financiere locale de type terminal institutionnel.

Le runtime actif repose sur les services modulaires ZoneFlow. Le fichier legacy
`Market_Regime_Engine_V4_6_7_13_FULL_STOXX600_SMART_CACHE_AUTO_UPDATE.py`
reste conserve comme stub d'audit et de lineage, pas comme moteur runtime.

## Lancement backend

```powershell
cd D:\Finance\ZoneFlow\backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Interface:

- `http://127.0.0.1:8000`

Endpoints principaux:

- `http://127.0.0.1:8000/api/health`
- `http://127.0.0.1:8000/api/market/overview`
- `http://127.0.0.1:8000/api/regime/summary`
- `http://127.0.0.1:8000/api/synthesis/summary`
- `http://127.0.0.1:8000/api/synthesis/official`
- `http://127.0.0.1:8000/api/datahub/registry`
- `http://127.0.0.1:8000/api/datahub/source-control`
- `http://127.0.0.1:8000/api/intelligence/desk`
- `http://127.0.0.1:8000/api/intelligence/official-synthesis`
- `http://127.0.0.1:8000/api/intelligence/options-flow`
- `http://127.0.0.1:8000/api/charts/presets`
- `http://127.0.0.1:8000/api/charts/terminal`
- `http://127.0.0.1:8000/api/valuation/terminal`
- `http://127.0.0.1:8000/api/macro-regime/summary`

## Tests

```powershell
cd D:\Finance\ZoneFlow
python -m pytest tests
```

## Etat migration institutionnelle

Cette iteration livre:

- un Data Hub enrichi avec contrat analytique institutionnel
- un Source Control Center expose avec metadonnees source, fraicheur, lineage et qualite
- des CPI officiels dynamiques par defaut
- un override CPI manuel explicite seulement, jamais automatique
- un endpoint institutionnel `official-synthesis` sous `/api/intelligence/`
- un `options_flow_engine.py` strictement `N/A` tant qu'aucune source officielle n'est connectee
- un socle historique `timeseries/` avec snapshot et replay progressifs

Principes appliques:

- aucun hardcoding metier
- aucune donnee fake
- aucun fallback cache
- aucune regression volontaire sur les services existants
- evolution module par module en retrocompatibilite

## Limites de cette etape

- pas encore de Projection Engine probabiliste 3M branche a la synthese institutionnelle
- pas encore de connecteur officiel options flow
- pas encore de materialisation duckdb/parquet en production pour `timeseries/`
