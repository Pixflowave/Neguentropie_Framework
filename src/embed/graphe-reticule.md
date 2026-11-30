---
title: Graphe réticulé des bifurcations noétiques
sidebar: false
header: false
footer: false
toc: false
pager: false
---

<!-- Le graphe seul, sur toute la fenêtre : page ouverte par « Ouvrir le
graphique seul ↗ » sous le graphe de l'accueil de pixflowave.fr. -->

<style>
  #observablehq-center, #observablehq-main { margin: 0 !important; padding: 0 !important; max-width: none !important; }
  html, body { margin: 0; overflow: hidden; background: #0b0d14; }
</style>

```js
import {graphe} from "../graphiques/graphe.js";
display(await graphe({hauteur: "100vh"}));
```
