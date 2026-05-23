# TOP DOWN DESK — Europe Risk Proxy Fix

## Objectif
Compléter l’extension Europe du TOP DOWN DESK pour France, Allemagne, Italie et Espagne sans inventer de score et sans fallback caché.

## Fichiers modifiés
- `backend/app/services/market_temperature_service.py`
- `backend/app/services/institutional_desk_service.py`
- `frontend/modules/topdown/render.js`
- `tests/test_backend_minimal.py`
- `tests/test_institutional_advanced_desk.py`

## Logique implémentée
- Ajout d’une configuration Market Temperature dynamique pour France, Allemagne, Italie et Espagne.
- Ajout du traçage `proxy_components`, `risk_components_available`, `risk_components_missing`, `risk_confidence`.
- Le `risk_score` et le `risk_mode` ne sont calculés que si un proxy marché réel est disponible dans le flux existant.
- Si le proxy requis n’existe pas encore, le champ reste explicitement : `N/A — proxy non disponible`.
- Le frontend affiche un tooltip avec composants disponibles, composants manquants et confidence.

## Proxys configurés
- France : CAC 40, France 10Y, CPI France, PE/PER CAC si disponible dynamiquement.
- Allemagne : DAX, Germany 10Y, CPI Allemagne, PE/PER DAX si disponible dynamiquement.
- Italie : FTSE MIB, Italy 10Y, CPI Italie, PE/PER FTSE MIB si disponible dynamiquement.
- Espagne : IBEX 35, Spain 10Y, CPI Espagne, PE/PER IBEX si disponible dynamiquement.

## Champs volontairement N/A
- Italie : `N/A — proxy non disponible` si `FTSE MIB` n’est pas présent dans le flux marché existant.
- Espagne : `N/A — proxy non disponible` si `IBEX 35` n’est pas présent dans le flux marché existant.
- Tout autre pays sans proxy marché réel conserve `N/A — proxy non disponible`.

## Tests exécutés
```bash
PYTHONPATH=backend pytest tests/test_institutional_advanced_desk.py tests/test_backend_minimal.py::test_market_temperature_region_consistency_checks -q
```

Résultat : `4 passed`.

## Audit exécuté
```bash
PYTHONPATH=backend python tools/audit_project.py
```

Résultat :
- `missing_required_files: []`
- `temporary_artifacts: []`
- `hardcoded_value_hits: []`

## Note importante
La suite `tests/test_backend_minimal.py` complète conserve un échec préexistant non lié à ce correctif : chemin encodé `rÃ©fÃ©rence/Synthese.html` dans `test_official_synthesis_html_endpoint`.

## Confirmations
- Aucun score Europe codé en dur.
- Aucun fallback caché.
- Aucune donnée inventée.
- Aucune source parallèle créée.
- Pas de modification du layout global.
