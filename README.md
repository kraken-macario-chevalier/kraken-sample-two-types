# kraken-sample-two-types

Variante cassée : ce dépôt correspond à **deux** règles de détection (`python` et `dbt`). Il n'a pas de type unique.

Attendu dans la CI : `detect` échoue avec un message qui liste les types détectés, pas d'image publiée, pas de déploiement.

## Limites

Ce dépôt n'a pas de `Dockerfile` : il ne passe pas tel quel le workflow du Lab 3b. Il sert à la détection des types, aux tests du projet et à la soutenance.

## Branché sur Kraken

Ce dépôt appelle le workflow réutilisable de `kraken-macario-chevalier/kraken` (voir `.github/workflows/ci.yml`).
