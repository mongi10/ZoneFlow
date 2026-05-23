# ZoneFlow — Europe Monitor / Risk Integration Fix

## Objectif
Finaliser l'intégration Europe/Pays sans casser les moteurs existants : Monitor, Market Temperature, Top Down Desk, Source Control et audit projet.

## Fichiers modifiés
- `backend/app/services/market_temperature_service.py`
- `backend/app/services/market_data_service.py`
- `backend/app/services/central_data_provider.py`
- `backend/app/config.py`
- `backend/app/services/data_feed_service.py`
- `backend/app/services/project_audit_service.py`
- `tests/test_institutional_advanced_desk.py`

## Fichiers / dossiers ajoutés ou normalisés
- `reference/`
- `rÃ©fÃ©rence/` conservé comme compatibilité de tests existants
- Suppression des dossiers de référence encodés cassés `r#U...`

## Mapping Monitor appliqué
La carte `Europe` affiche maintenant uniquement les métriques agrégées :
- `STOXX 600`
- `PER STOXX 600`
- `CPI zone euro`

Les métriques pays sont portées par leur carte :
- France : `CAC 40`, `PER CAC 40`, `CPI France`, `France 10Y`
- Allemagne : `DAX`, `PER DAX`, `CPI Allemagne`, `Germany 10Y`
- Italie : `FTSE MIB`, `CPI Italie`, `Italy 10Y` si disponibles dynamiquement
- Espagne : `IBEX 35`, `CPI Espagne`, `Spain 10Y` si disponibles dynamiquement

## Proxys dynamiques ajoutés
- `FTSE MIB` via ticker Yahoo `FTSEMIB.MI`
- `IBEX 35` via ticker Yahoo `^IBEX`
- `Spain 10Y` ajouté au registre de métriques central

Les taux France/Allemagne/Italie/Espagne restent consommés depuis le flux macro/provider déjà existant.

## Risk engine Europe/Pays
Ajout d'un contrat de traçabilité :
- `risk_components_available`
- `risk_components_missing`
- `risk_confidence`
- `risk_score_source`
- `risk_score_status`
- `risk_error_reason`

Si le proxy marché local critique est absent, le score pays reste :
`N/A — proxy non disponible`

## Legacy moteur marché
Le fichier `Market_Regime_Engine_V4_6_7_13_FULL_STOXX600_SMART_CACHE_AUTO_UPDATE.py` n'est pas supprimé.
Il est maintenant marqué comme :
`Legacy audit stub — not runtime calculation source`

Source Control / audit exposent les vrais modules actifs :
- `market_temperature_service.py`
- `institutional_desk_service.py`
- `macro_service.py`
- `valuation_service.py`
- `market_data_service.py`

Conclusion : suppression directe non recommandée tant que les tests historiques et références UI attendent encore une compatibilité.

## Tests exécutés
```text
pytest -q tests/test_institutional_advanced_desk.py
4 passed

pytest -q tests/test_institutional_advanced_desk.py tests/test_backend_minimal.py::test_market_temperature_service_reuses_official_formula tests/test_backend_minimal.py::test_market_temperature_region_consistency_checks tests/test_backend_minimal.py::test_project_audit_endpoint tests/test_backend_minimal.py::test_data_feeds_status_endpoint tests/test_backend_minimal.py::test_official_synthesis_html_endpoint
8 passed

python tools/audit_project.py
missing_required_files: []
temporary_artifacts: []
hardcoded_value_hits: []
```

## Limitations restantes
- Les PER Italie / Espagne restent `N/A — proxy non disponible` tant qu'aucune source dynamique fiable n'est validée.
- Le breadth CAC / DAX dédié n'est pas implémenté dans ce patch ; il doit venir d'un moteur breadth régional dédié.
- La compatibilité `rÃ©fÃ©rence/` est conservée pour éviter de casser les tests existants.

## Confirmations
- Aucun hardcoding métier ajouté.
- Aucun score inventé.
- Aucun fallback caché ajouté.
- Aucune source parallèle non déclarée.
- Aucune refonte brutale du Top Down Desk.
