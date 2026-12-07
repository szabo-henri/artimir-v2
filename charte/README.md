# charte/

Charte graphique d'Artimir, côté code.

- `artimir.css` : toutes les couleurs, polices, tailles, espacements et durées en variables CSS. À charger dans chaque écran de la borne.
- `tokens.json` : la même chose en données (source de vérité).
- `logos/` : logo officiel en SVG (écran, web) et PNG transparent (PowerPoint, Canva, vidéo). `-or` pour fond sombre, `-nuit` pour fond clair, `-blanc` pour photo.

La charte complète (règles, diapos, affiches, vidéo, Instagram, prompts d'images) est dans le wiki Notion, page « Charte graphique ». Fiche d'une page : `Artimir-charte-1-page.pdf`.

Règle : jamais de code couleur en dur dans l'interface, toujours `var(--accent)`, `var(--encre)`, etc.
