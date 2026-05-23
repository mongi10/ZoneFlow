# CPI Manual Modal Memory Fix

## Objectif
Les valeurs saisies dans la fenêtre de saisie manuelle CPI doivent rester mémorisées dans cette fenêtre, même si l'utilisateur ferme/réouvre la modale ou si le chargement API échoue temporairement.

## Fichiers modifiés
- `frontend/assets/app.js`
- `tests/test_institutional_architecture_v2.py`

## Logique appliquée
- Ajout d'une mémoire locale UI via `localStorage` sous la clé `zoneflow.manualCpi.draft.v1`.
- Les champs saisis dans la fenêtre CPI sont mémorisés à chaque modification.
- À l'ouverture de la fenêtre, les données API `/api/manual-cpi` sont fusionnées avec le brouillon local si présent.
- Si l'API est indisponible mais qu'un brouillon local existe, la fenêtre restaure les dernières valeurs saisies localement.
- Après enregistrement réussi, le brouillon local est nettoyé et les valeurs sauvegardées côté backend restent affichées.

## Périmètre non modifié
- Le moteur CPI dynamique n'a pas été modifié.
- Le mode CPI manuel temporaire comme source prioritaire n'a pas été modifié.
- Aucun calcul macro/monitor/breadth/chart n'a été modifié.

## Tests exécutés
```text
python -m pytest tests/test_institutional_architecture_v2.py::test_manual_cpi_requires_explicit_override \
  tests/test_institutional_architecture_v2.py::test_macro_provider_uses_manual_cpi_as_temporary_primary_source \
  tests/test_institutional_architecture_v2.py::test_macro_provider_returns_na_when_temporary_manual_cpi_missing \
  tests/test_institutional_architecture_v2.py::test_manual_cpi_modal_remembers_entered_values_in_window -q
```

Résultat :
```text
4 passed
```

## Confirmations
- Aucun CPI codé en dur ajouté.
- Aucun fallback dynamique ajouté.
- Aucune donnée fake ajoutée.
- Aucune régression volontaire hors module CPI manuel UI.
