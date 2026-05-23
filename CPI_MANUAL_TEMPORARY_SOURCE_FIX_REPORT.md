# CPI Manual Temporary Source Fix

## Objectif

Le flux CPI dynamique est temporairement désactivé comme source runtime car il retourne des valeurs incorrectes. En attendant sa correction, le module de saisie manuelle CPI redevient la source prioritaire des CPI affichés dans ZoneFlow.

## Fichiers modifiés

- `backend/app/services/macro_data_provider_service.py`
- `tests/test_institutional_architecture_v2.py`

## Logique appliquée

- `_fetch_cpi_record()` ne tente plus d'utiliser le provider officiel dynamique pour alimenter les vues runtime.
- Le CPI est lu depuis `manual_cpi_service.get_manual_cpi_record(..., require_override_enabled=False)`.
- Les valeurs saisies dans `data/manual_cpi_values.json` alimentent donc les vues utilisant le flux macro central.
- Si une valeur CPI manuelle est absente, le résultat reste `N/A` avec raison explicite.
- Le provider dynamique officiel reste dans le codebase pour diagnostic/correction future, mais n'est plus prioritaire pour l'affichage runtime CPI.

## Statuts exposés

- CPI manuel disponible : `source_status = manual_primary_temporary`
- CPI manuel absent : `source_status = manual_cpi_missing_temporary_primary`

## Garanties

- Aucune valeur CPI nouvelle n'a été codée en dur dans le runtime.
- Aucun fallback caché n'a été ajouté.
- Aucune suppression du provider CPI dynamique : il reste disponible pour correction ultérieure.
- Les modules consommant le flux macro central continuent d'utiliser une chaîne unique.

## Tests exécutés

```text
python -m pytest tests/test_institutional_architecture_v2.py::test_macro_provider_uses_manual_cpi_as_temporary_primary_source tests/test_institutional_architecture_v2.py::test_macro_provider_returns_na_when_temporary_manual_cpi_missing -q
2 passed

python -m pytest tests/test_cpi_dynamic_official_flow.py -q
5 passed
```

## Note

La suite complète `tests/test_institutional_architecture_v2.py` n'a pas terminé dans le temps imparti dans cet environnement, mais les tests ciblés liés au patch CPI temporaire passent.
