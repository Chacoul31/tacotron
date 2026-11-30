# tacotron

Interface web statique accompagnée d'un index TF-IDF.

## Aperçu

Ce dépôt contient une application HTML utilisant un index de recherche précalculé. Il peut être exécuté directement via un serveur HTTP local.

## Contenu

- `index.html` : interface principale
- `tfidf-index.json` : index de recherche TF-IDF
- `bad/` : ressources ou données annexes

## Utilisation locale

```bash
python -m http.server 8000
```

Puis ouvrez `http://localhost:8000`.
