# ZoneFlow — Economic Regime Matrix CPI Fix

## Périmètre appliqué

Correctif limité à l'onglet TOP-DOWN DESK / Economic Regime Matrix et aux tests associés.

## Fichiers modifiés

- `backend/app/services/institutional_desk_service.py`
- `frontend/modules/topdown/render.js`
- `tests/test_institutional_advanced_desk.py`

## Logique corrigée

Avant, `inflation_direction` était calculé comme une simple direction de score composite.

Après correctif :

- `inflation_score` reste exposé comme score composite macro.
- `inflation_direction` est calculé séparément depuis les champs CPI dynamiques déjà présents dans les lignes Macro/Monitor :
  - `cpi_yoy`
  - `cpi_previous_yoy`
  - `cpi_trend_mom`
  - `source`
  - `observation_date`
  - `fetched_at`
- Si le CPI courant est absent : `inflation_direction = N/A` avec erreur explicite.
- Si le CPI précédent est absent : classification par niveau + `inflation_source_status = trend_unavailable`.
- La matrice expose aussi :
  - `inflation_momentum`
  - `inflation_regime`
  - `inflation_source_status`
  - `inflation_current`
  - `inflation_previous`
  - `inflation_delta`
  - `inflation_source`
  - `inflation_observation_date`
  - `inflation_fetched_at`
  - `inflation_error`

## Extension Europe TOP-DOWN DESK

Ajout des pays suivants dans les lignes TOP-DOWN DESK :

- France
- Allemagne
- Italie
- Espagne

Ils réutilisent les lignes macro déjà produites par `macro_service.py` via le même `snapshot.bundle.macro.regions`, sans source CPI parallèle.

## Frontend

La colonne Inflation de l'Economic Regime Matrix conserve le layout existant et ajoute un tooltip avec :

- source CPI,
- date d'observation,
- statut/fraîcheur,
- momentum,
- régime inflation,
- erreur éventuelle.

## Tests exécutés

```bash
pytest -q tests/test_institutional_advanced_desk.py
```

Résultat :

```text
2 passed
```

Audit projet :

```bash
python tools/audit_project.py
```

Résultat :

```json
{
  "missing_required_files": [],
  "temporary_artifacts": [],
  "hardcoded_value_hits": [],
  "datahub_present": true
}
```

## Note sur la suite complète de tests

La suite complète a été lancée avec `pytest -q -x`. Elle s'arrête sur un échec préexistant non lié au correctif :

- `tests/test_backend_minimal.py::test_official_synthesis_html_endpoint`
- Cause : chemin de référence encodé attendu par le test : `rÃ©fÃ©rence/Synthese.html`, absent dans le ZIP extrait.

Ce correctif n'a pas modifié ce périmètre.

## Confirmations

- Aucun CPI codé en dur dans le code applicatif modifié.
- Aucune source CPI parallèle créée.
- Aucun fallback CPI caché ajouté.
- Aucun remplacement silencieux.
- Le TOP-DOWN DESK consomme les CPI des mêmes lignes Macro/Monitor déjà présentes dans `snapshot.bundle.macro.regions`.
