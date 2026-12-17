---
title: "Clay Map: a software method where agents draft and people shape"
url: "https://marmelab.com/blog/2026/12/14/clay-map-a-software-method-where-agents-draft-and-people-shape.html"
type: blog
authors: [François Zaninotto]
published: 2026-12-14
added: 2026-12-17
tags: [sdlc, agents, governance, codebase-mapping]
status: read
rating: null
tldr: "Marmelab propose Clay Map : des cycles de deux semaines où les agents produisent un V0 complet la nuit et où une équipe de deux à trois personnes le façonne, avec des cartes fonctionnelle et technique pour suivre ce qui a été compris et validé."
related: [what-makes-a-good-software-factory, the-ai-native-sdlc-playbook, proton-ai-manifesto-software-engineering]
tools: []
---

## En bref

Avec les agents de code, écrire du code ne coûte presque plus rien. Le goulot devient la compréhension humaine : des devs épuisés à relire, du code non vérifié en prod, des clients qui attendent des résultats immédiats. Marmelab en tire une méthode, Clay Map, où les agents produisent un brouillon complet et où les humains le modèlent comme de l'argile. L'unité de mesure n'est plus la vitesse de livraison mais la part du produit que l'équipe a réellement comprise et validée. Méthode en cours d'expérimentation, sans résultats publiés.

## Points clés

- Les approches précédentes ont été essayées puis écartées. Les user stories agiles passent l'essentiel de leur vie dans des files d'attente, Shape Up optimise le temps de dev plutôt que la compréhension, BMAD et Spec Kit génèrent trop de Markdown à relire.
- Le manifeste compte 6 valeurs et 12 principes. Quatre sont développés : le rythme humain prime sur le débit des agents, montrer l'incertitude plutôt que l'avancement, moins d'interruptions pour de meilleures décisions, et un apprentissage validé accessible aux agents (règles métier, exigences, règles UI, tests et code dans le repo git, seule source de vérité).
- Équipe minimale : un product engineer (alignement fonctionnel), un développeur (alignement technique, revue du code critique, entretien du harness des agents) et le PO côté client (métier, priorités, recette). Au-delà de trois personnes, l'auteur juge l'équipe presque impossible à piloter.
- Cycle de deux semaines (pas un sprint). Jour 1 : cadrage, liste de features, ce qu'on sacrifie en premier, date de fin fixe. La nuit, les agents construisent un V0 complet accompagné de la liste des questions et hypothèses qu'ils ont dû trancher.
- L'équipe teste le V0, le retouche en direct avec les agents et envoie les changements plus lourds dans une punch list traitée la nuit suivante.
- Quand le dev trouve une faille, il la fait corriger par un agent avec un test, puis met à jour le harness pour que l'erreur ne se reproduise pas.
- Push direct sur la branche principale, sans pull request. Les questions ouvertes remontent au PO.
- « Explain-back » : chacun réexplique une feature de mémoire face à un agent. Un trou sur un cas limite révèle une logique que personne n'avait validée.
- Un bloc est prêt quand l'engineer et le dev l'ont validé. Fin de cycle : rétrospective, une journée de cooldown, puis recette du PO pendant le cycle suivant (dans l'exemple, une feature refusée, le reste livré).
- Deux cartes remplacent backlog, burndown et Gantt. La carte fonctionnelle regroupe les features en zones : la taille reflète la profondeur de revue, la couleur l'état (à valider, en revue, validé). La carte technique applique la même logique aux fichiers et dossiers.
- Les cartes sont générées à partir de tags posés dans le code, que les agents écrivent et interprètent. Toute modification passe par un agent qui committe. Une alerte de dérive se déclenche quand un changement touche une zone déjà validée.
- Tests d'acceptance et user stories vivent dans la documentation du code, pas sur les cartes.

## À ne pas faire

- Livrer du code dont personne ne s'est porté garant → un attaquant peut casser la prod, et la seule réponse restante est de rappeler des agents.
- Découper le travail en petites stories et en rôles spécialisés → temps d'attente entre les files et interruptions qui dégradent les décisions.
- Figer le périmètre en amont dans un contexte incertain → le scope ne tient pas.
- Adopter des frameworks de spec qui produisent beaucoup de Markdown (BMAD, Spec Kit) → encore plus de texte à relire, alors que la relecture est déjà le goulot.
- Faire de la vitesse l'objectif → selon l'auteur, elle n'a plus de vraie valeur quand le code est quasi gratuit.

## Ce que j'en retiens

Proposition : le morceau le plus réutilisable est la carte fonctionnelle générée depuis des tags dans le code, avec alerte de dérive sur les zones validées. Ça se teste seul sur un brownfield, sans adopter tout le cycle, et ça rejoint les outils de cartographie de codebase déjà repérés.

Le push direct sur main sans PR et l'équipe de trois personnes max se discutent dans un contexte où plusieurs équipes touchent le même SI. À voir comment Marmelab gère la sécurité et la traçabilité quand les cycles s'enchaînent.

La méthode est publiée sous licence MIT et l'auteur dit lui-même qu'il est trop tôt pour conclure : à lire comme un design, pas comme un retour d'expérience.

## Pour aller plus loin

- Repo de la méthode (principes, rôles, process, cartes, questions ouvertes) : https://github.com/marmelab/clay-map
- Ward Cunningham, « Working the Program », à l'origine de la métaphore de l'argile : https://www.artima.com/articles/working-the-program
