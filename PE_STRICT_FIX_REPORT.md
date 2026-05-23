# ZoneFlow PE strict - correctif

## Règles appliquées

- Aucune valeur PE / PER / CAPE codée en dur.
- Aucun cache PE.
- Aucun fallback statique.
- Aucune ancienne valeur PE réutilisée.
- Si une source n'est pas lisible proprement : valeur `None` côté backend, affichage `Indisponible` côté interface.
- Les secteurs restent `Indisponible` tant qu'aucune source sectorielle robuste n'est branchée.

## Fichiers modifiés

- `backend/app/data_sources/pe_sources.py`
- `backend/app/services/valuation_service.py`

## Correction principale

L'ancien code contenait des valeurs PE codées en dur et/ou des parseurs trop génériques.
Le nouveau code lit chaque source avec un parser spécifique :

- Multpl : extraction stricte de la ligne `Current ... PE Ratio`.
- MacroMicro : extraction stricte d'une ligne `Latest Stats` avec date + valeur.
- Siblis : extraction stricte de la première ligne datée du tableau public.
- GuruFocus : extraction stricte du libellé indicateur `... : valeur (As of ...)` ou `... was valeur as of ...`.

## Valeurs volontairement non forcées

Si une source comme Yardeni, StarCapital, STOXX ou certaines pages ETF ne donne pas une valeur HTML clairement exploitable, le code renvoie `Indisponible` au lieu de prendre un faux nombre.

## Tests réalisés

- Compilation Python backend : OK.
- Tests unitaires manuels sur snippets Multpl, MacroMicro, Siblis, GuruFocus : OK.
- Recherche de `"value":` dans `pe_sources.py` : aucune valeur PE statique stockée.
