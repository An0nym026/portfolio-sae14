# Site personnel — SAE 1.4

Site bilingue de Moumine Issa Abou, étudiant en première année de BUT Réseaux & Télécommunications à Châlons-en-Champagne.

Site publié : https://an0nym026.github.io/portfolio-sae14/

## Fichiers
- `index.html` : version française
- `en/index.html` : version anglaise
- `css/style.css` : styles communs et affichage mobile
- `assets/videos/` : fichiers MP4 des deux vidéos
- `.github/workflows/deploy.yml` : publication automatique

Le site utilise seulement HTML et CSS. Les langues sont de vrais liens entre deux pages, sans JavaScript.

## Carte mentale
Les liens du menu et de la section conduisent directement à :
https://go.bubbl.us/f4a2ee/cac5?/Moumine-Issa-Abou

## Vidéos
Les deux espaces sont intentionnellement vides tant que les vidéos ne sont pas prêtes. Aucun texte n'est affiché à l'intérieur.

Déposer :
- `assets/videos/presentation.mp4` : présentation de mes qualités et de mes talents ;
- `assets/videos/retour-experience.mp4` : retour sur la préparation et la réalisation de la première vidéo, pas seulement sur le site.

Dans les **deux pages** HTML, remplacer chaque `<div class="video-frame" ...></div>` par une balise `video` native avec `controls` et une source MP4, en conservant la classe extérieure. Exemple pour la première vidéo dans la page française :

```html
<div class="video-frame">
  <video controls preload="metadata" playsinline aria-label="Mes qualités et mes talents">
    <source src="assets/videos/presentation.mp4" type="video/mp4">
  </video>
</div>
```

Dans la page anglaise, ajouter `../` devant `assets/videos/`. Pour la deuxième, utiliser `retour-experience.mp4`. Tester la lecture, le son et les commandes.

## Déploiement
Un push sur la branche `main` lance GitHub Actions et publie le HTML/CSS directement sur GitHub Pages, sans compilation.

Pour l'oral : expliquer `header`, `nav`, `main`, `section`, `footer`, les media queries, Flexbox/Grid et les liens FR/EN.
