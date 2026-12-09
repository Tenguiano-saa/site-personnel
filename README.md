# Site Quarto personnel — Saa Moussa TENGUIANO

Site personnel réalisé pour STT-6230, à partir du gabarit du cours.

## Liens de remise

- Site publié : https://tenguiano-saa.github.io/site-personnel/
- Dépôt source : https://github.com/Tenguiano-saa/site-personnel
- Commit évalué : dernier commit de la branche `main` (identifiant indiqué dans la remise)
- Réalisation issue du portfolio : page [Réalisations](https://tenguiano-saa.github.io/site-personnel/realisations.html), section « Réalisation 1 » (fonction `premiers_entre_eux()`, semaine 09)
- Réalisation issue du projet d'équipe : page [Réalisations](https://tenguiano-saa.github.io/site-personnel/realisations.html), section « Réalisation 2 » (tutoriel interactif sur l'ACP)
- Justification technique (STT-6230) : page [Réalisations](https://tenguiano-saa.github.io/site-personnel/realisations.html), sections « Justification technique courte » et « Dimension avancée »
- Déclaration IA : page [Déclaration IA](https://tenguiano-saa.github.io/site-personnel/declaration-ia.html)

## Ouvrir et rendre

Ouvrez `site-personnel.Rproj` dans RStudio et lancez dans le terminal :

```bash
quarto render
```

Ouvrez ensuite `docs/index.html`. Pour voir le site pendant les modifications :

```bash
quarto preview
```

Le rendu ne publie rien. `_quarto.yml` et les sources restent à la racine ; `docs/` ne contient que les sorties générées.

## Publier

1. Rendre le site avec `quarto render` et vérifier `docs/index.html`.
2. Faire un commit des sources, de `.nojekyll` et de `docs/`, puis un push sur `main`.
3. GitHub Pages publie le dossier `/docs` de la branche `main`.

## Crédits

Apparence inspirée du modèle « Journey » (modèle N du projet *portfolio-markdown-templates* de Djamal Toé, licence MIT).

Consignes : https://aureliennicosiaulaval.github.io/programmation-pour-la-science-des-donnees/site-personnel.html
