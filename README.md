# Portfolio universitaire de Moumine Issa Abou

Projet de première année de BUT Réseaux & Télécommunications à l’IUT de Châlons-en-Champagne. Le portfolio réunit le parcours de l’étudiant, sa carte mentale en anglais et deux emplacements pour le travail oral de français.

## Consulter le site

Le portfolio est publié sur GitHub Pages. [Version française](https://an0nym026.github.io/portfolio-sae14/) · [English version](https://an0nym026.github.io/portfolio-sae14/en/index.html)

Ouvrir `index.html` dans un navigateur. Le bouton EN ouvre la version anglaise. Les deux pages et le texte de la carte se consultent également hors ligne. Pour lire la carte originale sur Bubbl.us, une connexion est nécessaire.

| Fichier | Rôle |
| --- | --- |
| `index.html` | Présentation française |
| `en/index.html` | Présentation anglaise |
| `css/style.css` | Mise en page commune et adaptations mobiles |
| `assets/images/ondes.png` | Illustration de courbes sinusoïdales déphasées |
| `assets/videos/` | Dossier des futurs MP4 et sous-titres |
| `.github/workflows/deploy.yml` | Publication automatique sur GitHub Pages |

## Personnaliser le portfolio

### Présentation et portrait

Modifier le paragraphe `class="intro"` et la section `id="about"` dans les deux pages. Le texte sur les matières étudiées, les travaux pratiques, les sites et les bots Discord provient de la carte personnelle. Conserver des descriptions fidèles lors des mises à jour.

Pour ajouter un portrait, déposer la photo dans `assets/images/`. Dans la section d’accueil, remplacer le contenu de `<figure class="signal">` par une image et, si souhaité, une légende. Utiliser par exemple `<img class="portrait" src="assets/images/portrait.jpg" alt="Portrait de Moumine Issa Abou">`, puis ajouter `.portrait { display: block; width: 100%; height: auto; }` dans le CSS. Dans la page anglaise, ajouter `../` devant le chemin et traduire le texte alternatif.

### Carte mentale

La section `id="mind-map"` propose une transcription dépliable des six branches et de leurs sous-branches. Elle reprend la carte publique en anglais dans les deux langues du site. Il s’agit d’une copie locale à actualiser si la carte change. Le lien sous les branches conduit à l’original. [Carte sur Bubbl.us](https://go.bubbl.us/f4a2ee/cac5?/Moumine-Issa-Abou)

1. Depuis le compte propriétaire, ouvrir la carte dans Bubbl.us, puis **Share > Embed**. Copier la balise complète fournie par le service, de `<iframe` à `</iframe>`.
2. Dans chaque page, coller la balise à la place du commentaire **BUBBL.US EMBED**. Conserver son `src` officiel. Donner à l’iframe le titre `title="Carte mentale en anglais de Moumine Issa Abou"` en français et `title="Moumine Issa Abou’s mind map in English"` en anglais. On peut ajouter `loading="lazy"`. Si le code contient des dimensions en style en ligne, les retirer pour laisser agir la règle `.map-section iframe`.
3. Garder la version textuelle pour la lecture au clavier. En cas de changement d’adresse publique, modifier aussi le `href` du lien « Ouvrir la carte mentale » dans les deux pages.
4. Sur le site publié, ouvrir une fenêtre privée, vérifier que les bulles apparaissent dans la page et qu’on peut explorer la carte sans se connecter. Vérifier le lien de secours et la largeur du cadre sur téléphone.

### Vidéos, sous-titres et transcriptions

| Emplacement | Fichier à déposer dans `assets/videos/` |
| --- | --- |
| Présentation personnelle | `presentation.mp4` |
| Retour sur la réalisation | `retour-experience.mp4` |

Pour chaque vidéo disponible, dans **les deux pages**, enlever les délimiteurs du commentaire entourant son bloc `<video>…</video>` ainsi que la consigne à l’intérieur du commentaire. Supprimer le statut « À venir » ou « Coming soon » de cette seule carte. Les chemins du modèle tiennent déjà compte du dossier `en/`. Adapter la description au contenu final, puis vérifier lecture, pause, son et navigation temporelle.

Si des sous-titres synchronisés en français sont fournis, déposer le fichier WebVTT correspondant dans `assets/videos/` et ajouter, après `<source>`, par exemple `<track kind="captions" src="assets/videos/presentation-fr.vtt" srclang="fr" label="Français">`. Adapter le chemin sur la page anglaise. Indiquer la langue réelle de chaque piste. Une transcription fournie peut être placée après le lecteur dans un élément `<details>` avec un `<summary>Transcription</summary>`. Préciser la langue du texte avec `lang`.

## Publier et mettre à jour

Le dépôt prévu est [An0nym026/portfolio-sae14](https://github.com/An0nym026/portfolio-sae14). Dans **Settings > Pages > Build and deployment**, choisir **GitHub Actions**. La branche de publication est `main`.

Une modification enregistrée sur `main` lance le workflow **Publier le portfolio**. Depuis un clone du dépôt, ces commandes publient par exemple une mise à jour des textes et du style.

```sh
git add index.html en/index.html css/style.css
git commit -m "Actualiser la présentation bilingue"
git push origin main
```

Ajouter également les nouveaux médias au commit avec `git add assets/`. L’onglet **Actions** montre le résultat de chaque étape. Pour relancer manuellement, sélectionner le workflow puis **Run workflow** sur `main`. L’environnement **github-pages** indique l’adresse du déploiement réussi.

## Repères pour la soutenance

| Notion | Exemple à montrer pendant la démonstration |
| --- | --- |
| HTML sémantique | `header` contient l’en-tête, `nav` regroupe les liens, `main` délimite le contenu principal. Un `h1` présente l’étudiant, les `h2` nomment les sections et chaque vidéo occupe un `article`. |
| Classes CSS | Les deux articles portent la classe `film`. Modifier la règle `.film` actualise leur présentation dans les deux langues. Les variables de `:root` centralisent les couleurs. |
| Flexbox | `.header-row` aligne la signature, les liens et les langues sur une ligne. Sur téléphone, la navigation passe à la ligne suivante avec `flex-wrap`. |
| Grid | `.hero-grid` répartit le texte et l’illustration sur deux colonnes. Les cartes vidéo utilisent une autre grille à deux colonnes. |
| Media queries | Réduire la fenêtre sous `42rem` pour voir ces grilles passer à une colonne. La préférence système `prefers-reduced-motion` désactive le défilement doux et les transitions. |
| Bilinguisme | FR et EN sont des liens vers deux documents. `lang` donne la langue du texte aux lecteurs d’écran, `hreflang` annonce celle de la destination. Depuis `en/`, `../` remonte à la racine du projet. |
| Carte et iframe | `details` et `summary` ouvrent les branches locales au clic ou au clavier. Une iframe affiche une autre page dans un cadre. Son adresse officielle vient du fournisseur et le lien public permet d’ouvrir l’original. |
| Vidéo native | `controls` affiche les commandes du navigateur. `preload="metadata"` permet de connaître les caractéristiques du fichier avant la lecture. Le visiteur choisit quand la lancer. |
| Workflow YAML | `on` définit les déclencheurs. Le runner récupère le dépôt, configure Pages, copie les fichiers publics dans `site/`, transmet cette archive puis la déploie. Le HTML et le CSS sont publiés directement. |

Pour la démonstration, passer de FR à EN, parcourir les liens avec Tab, ouvrir une branche avec Entrée, réduire la fenêtre et retrouver dans Actions le commit correspondant à la version en ligne. [Documentation GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
