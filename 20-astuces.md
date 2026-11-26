---
layout: page
title: Astuces
---

Quelques trucs et astuces pour Framer.

## Redéfinir la fonte avec un peu de CSS

Comment forcer la redéfinition de la fonte avec du CSS?

Voici comment faire pour appliquer `Courier / monospace`:

Dans **Settings > Site > Code**, ajouter un script avec les options suivantes:

- **Placement** : End of Head.
- **Page** : All
- **Run** : On every page visit.

Contenu du code:

```html
<style>
* {
  --framer-font-family: "Courier", monospace !important;
}
</style>
```

Idem, pour utiliser Helvetica (la police système):

```html
<style>
* {
  --framer-font-family: "Helvetica Neue LT Pro", "Helvetica Neue", "Helvetica", sans-serif !important;
}
</style>
```

Une autre option, pour avoir Helvetica, serait d'uploader "[Tex Gyre Heros](https://open-foundry.com/fonts/tex-gyre-heros)", un clone open-source.

## Limiter et centrer le contenu

Pour limiter le contenu (p.ex. à 1440px) et le centrer, voici un autre style CSS à appliquer:

```html
<style>
#main {
    max-width: 1440px;
    margin-left: auto;
    margin-right: auto;
}
</style>
```

## Copier-coller

Quand on copie un élément dans Framer, on ne peut le coller que dans Framer. Le contenu est pourtant bien dans le presse-papiers, caché sous un format que les autres logiciels ne lisent pas.

Cette petite page web permet :
– de voir ce qu'il y a dans une copie Framer (textes, images, icônes SVG) ;
– d'enregistrer des copies dans une bibliothèque, puis de les recoller dans Framer ;
– de les exporter dans un petit fichier, à envoyer à quelqu'un d'autre.

Page pour utilisation directe: [https://cours-web.ch/framer-copypasta/](https://cours-web.ch/framer-copypasta/)