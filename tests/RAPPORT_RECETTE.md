# Rapport de recette – flot_v

**Testeur :** KEUDJIO NAWA NELY  
**Date :** 03/12/2026  
**Commande :** `pytest -v` (base SQLite temporaire, aucun Docker requis)

## Résultat global
**69 tests réussis, 1 ignoré, 1 anomalie connue (xfail), 0 échec.**

| Fichier | Rôle | Résultat |
|---|---|---|
| `test_api.py`, `test_config.py`, `test_images.py`, `test_probe.py`, `test_ui_smoke.py` | Tests déjà présents dans le dépôt (API, réglages, photos, réseau, interface) | 41 réussis, 1 ignoré |
| `test_recette.py` | Tests de recette ajoutés : cas limites, validations, erreurs | 28 réussis, 1 xfail |

## Ce que `test_recette.py` ajoute
- **Comptes :** champs vides refusés à l'inscription (422), décision sur un utilisateur inexistant (404), un Administrateur ne peut pas valider les comptes (403), aucun hachage de mot de passe exposé.
- **Appareils :** un appareil qui se ré-enregistre est mis à jour, sans doublon.
- **Véhicules :** année hors bornes, kilométrage négatif, type ou statut inconnu, plaque ou modèle vide (tous refusés en 422), espaces retirés, modification et suppression d'un identifiant inconnu (404), suppression possible une fois l'historique supprimé.
- **Maintenance :** date invalide, type vide, statut inconnu (422), identifiants inconnus (404), terminer deux fois une maintenance sans effet indésirable.
- **Trajets :** origine ou destination vides, date au mauvais format, statut inconnu, distance négative (422), véhicule ou trajet inconnu (404).
- **Tableau de bord :** les statistiques suivent les ajouts et la fin d'une maintenance.

## Anomalie détectée
| Réf. | Description | Gravité | Test |
|---|---|---|---|
| A-01 | Un trajet peut être planifié pour un véhicule `EN_PANNE` : l'API ne refuse pas. | Moyenne | `test_journey_refused_for_a_broken_vehicle` (xfail) |

## Observations
- Planifier une maintenance ne change pas l'état du véhicule ; seule la fin d'une maintenance remet un véhicule `EN_MAINTENANCE` en service.
- Les tests de l'interface graphique (`test_ui_smoke.py`) tournent en mode sans affichage ; une vérification manuelle des écrans reste utile.

## Procédure pour rejouer
```
pip install -r requirements.txt pytest
pytest -v
```
