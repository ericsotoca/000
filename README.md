# Présentation immobilière — Riom

Site vitrine statique, en français, destiné à présenter progressivement une maison de village située à Riom.

## État actuel

- Première version de la page d'accueil : `index.html`.
- Mise en page responsive pour mobile et ordinateur.
- Aucun nom de particulier, nom d'agence, adresse précise ou prix affiché.
- Les photographies du bien sont volontairement remplacées par des emplacements réservés : aucune image d'illustration n'est présentée comme une photographie réelle du logement.
- Les surfaces et caractéristiques sont indiquées comme provisoires lorsqu'elles ne sont pas confirmées.

## Arborescence cible

```text
/
├── index.html              # Page de présentation
├── README.md               # Documentation du projet
├── assets/
│   ├── images/             # Photos authentiques du bien
│   ├── plans/              # Plans et schémas validés
│   └── icons/              # Icônes et éléments graphiques
├── pages/
│   ├── maison.html         # Description détaillée
│   ├── galerie.html        # Galerie photo
│   ├── environnement.html  # Ville et cadre de vie
│   └── informations.html   # Informations pratiques et contact
└── data/
    └── bien.json           # Données structurées à centraliser ultérieurement
```

Cette arborescence est une cible d'évolution : seuls les fichiers réellement nécessaires seront créés au fur et à mesure.

## Informations actuellement intégrées

- Maison de village à Riom.
- Surface habitable annoncée : environ 80 m² (à confirmer).
- Parcelle annoncée : environ 44 m² (à confirmer).
- Rez-de-chaussée : salon et cuisine, environ 25 m².
- Premier étage : deux chambres d'environ 12 m² chacune.
- Dernier niveau : mezzanine d'environ 25 m², fenêtre murale et fenêtre de toit.
- Ouvertures recensées dans les notes : cinq fenêtres côté rue et quatre côté ruelle.
- Une porte de cave est mentionnée ; la configuration de la cave reste à documenter.
- Aucun jardin supplémentaire n'est identifié dans les informations disponibles.

Les données de surface sont des indications de travail, non un métrage certifié. La surface annoncée totale et le détail des surfaces par niveau devront être rapprochés d'un relevé fiable.

## Éléments à compléter

1. Photographies réelles : façade, entrée, pièce de vie, cuisine, chambres, mezzanine, cave et détails.
2. Plans et métrage vérifié.
3. État général, travaux récents et travaux à prévoir.
4. Chauffage, eau chaude, ventilation, menuiseries et isolation.
5. Diagnostics immobiliers et classe énergétique.
6. Taxe foncière, charges éventuelles et informations administratives utiles.
7. Situation exacte, distances et accès, après décision sur le niveau de précision public.
8. Modalités de visite et contact public.
9. Prix et mentions de commercialisation, uniquement lorsque leur publication sera décidée.

## Règles éditoriales et confidentialité

- Ne publier aucun nom de particulier ni coordonnées personnelles.
- Ne pas afficher de prix tant que cela n'est pas demandé.
- Ne pas publier l'adresse exacte dans cette première version.
- Ne jamais inventer une caractéristique, une photographie, une distance ou un diagnostic.
- Séparer les données confirmées des estimations et des éléments à vérifier.
- Ne remplacer les emplacements photo qu'avec des visuels authentiques du bien ou des visuels explicitement présentés comme illustratifs.
- Garder le code et les médias du site dans ce dépôt GitHub.

## Sources de contexte

- Ville de Riom, histoire et patrimoine : https://www.ville-riom.fr/culture-loisirs-et-sport/histoire-et-patrimoine/histoire-de-la-ville/
- Ville de Riom, Plan de sauvegarde et de mise en valeur : https://www.ville-riom.fr/mon-quotidien/logement-et-urbanisme/plan-de-sauvegarde-et-de-mise-en-valeur/

Le contexte historique de la ville ne doit pas être interprété comme une affirmation sur le statut patrimonial ou les contraintes d'urbanisme propres à la maison. Ce point devra être vérifié à l'adresse exacte.

## Déploiement

Le dépôt est public. La publication du site via GitHub Pages reste à vérifier et à activer dans les paramètres du dépôt si nécessaire.
