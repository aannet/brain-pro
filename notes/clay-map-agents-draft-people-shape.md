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
tldr: "Marmelab propose Clay Map : des cycles courts où les agents produisent un V0 complet la nuit, qu'un binôme façonne jusqu'à pouvoir s'en porter garant, suivi par deux cartes de compréhension calculées depuis Git."
related: [what-makes-a-good-software-factory, the-ai-native-sdlc-playbook, proton-ai-manifesto-software-engineering]
tools: []
---

## En bref

Avec les agents de code, écrire du code ne coûte presque plus rien. Le goulot devient la compréhension humaine : des devs épuisés à relire, du code non vérifié en prod, des clients qui attendent des résultats immédiats. Marmelab en tire une méthode, Clay Map, où les agents produisent un brouillon complet et où les humains le modèlent comme de l'argile. L'unité de mesure n'est plus ce qui est livré mais la part du produit que l'équipe a comprise et dont elle se porte garante. Méthode en cours de conception et de test, publiée sous MIT dans le repo `marmelab/clay-map` (11 chapitres de spec), sans résultats publiés.

## Points clés

### Diagnostic et valeurs

- Les approches précédentes ont été essayées puis écartées. Les user stories agiles passent l'essentiel de leur vie dans des files d'attente, Shape Up optimise le temps de dev plutôt que la compréhension, BMAD et Spec Kit demandent surtout aux humains d'approuver des documents.
- Le diagnostic du repo couvre six fronts : méthode, équipe, utilisateurs, métier d'ingénieur, code, sécurité. La vitesse étant à la portée de tous, elle ne différencie plus personne.
- Six valeurs, sur le modèle du manifeste agile : compréhension plutôt que génération, rythme humain plutôt que débit des agents, responsabilité personnelle plutôt qu'achèvement apparent, incertitude visible plutôt qu'avancement affiché, connaissance validée plutôt que logiciel qui marche, conversations plutôt qu'artefacts.
- Parmi les 12 principes : l'alignement est le but et la compréhension le moyen ; « done » veut dire « je me porte garant » ; construire d'abord ce qui est jetable, planifier d'abord ce qui doit durer ; ne découper en petites unités que si les agents échouent sur le tout ; répartir l'attention humaine selon la criticité (les couches basses d'abord) ; seule une personne valide.

### Rôles

- Binôme côté prestataire : un product engineer qui façonne le comportement sans lire le code (carte fonctionnelle) et un développeur qui façonne la construction et possède le harness agentique (carte technique). Côté client, le PO porte le métier, le périmètre et la recette.
- Les agents construisent, tiennent les cartes à jour, font remonter les hypothèses et challengent le travail. Une approbation d'agent ne remplace jamais une validation humaine. Spécialistes externes et utilisateurs finaux interviennent ponctuellement.

### Cycle

- Cycles fixes de deux ou trois semaines : cadrage, alignement, checkpoint, puis une journée de cooldown. Le temps est fixe, le périmètre est taillé à la capacité humaine et peut rétrécir, jamais grossir.
- Le V0, généré la nuit après le cadrage, contient une appli explorable sur fausses données, des tests auto (qui ne valent pas validation), la liste des questions et hypothèses taguées par zone, les deux cartes, une profondeur de revue proposée par zone, et idéalement plusieurs variantes pour ne pas ancrer la discussion sur le premier choix de l'agent. Le binôme décide de le garder, de le jeter ou de redécouper.
- Trois profondeurs de revue : légère (résumé préparé par l'agent plus échantillonnage), standard (chaque comportement parcouru), profonde (données, argent, droits, sécurité, infra, action irréversible, beaucoup de dépendants). Elle sert aussi de poids pour le capacity check et la prévision.
- Validation par « explain-back » : le propriétaire raconte la zone de mémoire, l'agent compare avec code, tests et décisions, signale les écarts, fait une passe adversariale et consigne les décisions révélées. La zone est validée quand plus aucun écart ne reste ouvert. Le récit s'allonge avec la profondeur.
- Le PO peut regarder à tout moment, mais ne s'engage qu'à la recette, par lots, pendant le cycle suivant. En prod, seules les features acceptées sont actives, par défaut via feature flags.

### Cartes de compréhension

- Les cartes remplacent le backlog et ne contiennent aucune spécification. Chaque zone porte un statut (à valider, en revue, validé) et une profondeur de revue. Rendu proposé : treemap où la surface vient de la profondeur et la couleur du statut.
- Tout vient de commentaires dans les fichiers : un tag fonctionnel exprimé comme un chemin dans l'arbre des features, un statut, une profondeur par carte, des dépendances non visibles dans les imports. La carte technique suit l'arborescence et n'a presque pas besoin de tags. Un script ou un agent régénère les deux cartes en quelques secondes.
- Personne n'édite une carte à la main : on dit à l'agent ce qui s'est passé, il met les tags à jour et committe au nom de la personne qui valide.
- La dérive d'une zone validée se calcule depuis l'historique Git (diff depuis le commit de validation, qui a changé quoi et pourquoi). La dérive fonctionnelle ne regarde que les tests de comportement et les règles métier. Les dépendances, issues du graphe d'imports, signalent aussi les zones affectées sans être modifiées. Une dérive n'annule jamais une validation : le propriétaire tranche.

### Coordination et suivi

- Push direct sur main sans PR, façon trunk-based. Un second avis passe par un spécialiste externe.
- Une question est un fichier tagué sur sa zone avec la personne attendue. Les vues « ce que j'attends » et « ce qu'on attend de moi » sont générées, et l'agent repère les attentes circulaires. Une demande bloque la validation d'une zone, pas une personne.
- Protection de l'attention : fenêtres de décision, blocs de focus, une zone en revue à la fois, briefing de reprise par l'agent. Seule l'urgence interrompt, définie par défaut comme un dommage irréversible si on attend la prochaine fenêtre.
- Avancement mesuré par le poids validé de chaque carte, sans suivi du temps passé. Le rôle le plus contraint limite ce qu'on prend au cycle suivant. Le client reçoit une fourchette de cycles, pas une date.
- Capital de connaissance : le code prime, la doc ne dit que ce que code et tests ne disent pas. Quand décisions, tests et code divergent, l'agent signale sans trancher. En cas de passation, le nouveau propriétaire ne réexplique que les zones profondes et celles qui bougent.

## À ne pas faire

- Livrer du code dont personne ne s'est porté garant → un attaquant peut casser la prod, et la seule réponse restante est de rappeler des agents.
- Valider sur un simple sentiment de confiance, ou avec une checklist → une personne fatiguée valide sans comprendre, et rien ne distingue cette validation d'une vraie.
- Laisser un agent modifier un test de comportement pour le faire passer → la règle qu'il exprimait disparaît sans que personne ne s'en aperçoive.
- Mesurer l'avancement au nombre de tests, au niveau de finition ou au volume de doc → fausse impression d'achèvement entretenue par les agents.
- Découper le travail en petites stories et en rôles spécialisés → temps d'attente entre les files et interruptions qui dégradent les décisions.
- Figer le périmètre en amont dans un contexte incertain → le scope ne tient pas.
- Paraphraser le code dans la documentation → doc pléthorique qui devient inutilisable.
- Coordonner par messages de chat au fil de la journée → ça interrompt comme une réunion et c'est aussi lent que l'écrit.
- Mettre en prod en continu → le logiciel change plusieurs fois par jour pour les utilisateurs, la recette par lots devient impossible et les régressions cassent le flow de l'équipe.

## Ce que j'en retiens

Proposition : le morceau le plus réutilisable est la carte fonctionnelle générée depuis des tags dans le code, avec calcul de dérive depuis Git. Ça se teste seul sur un brownfield, sans adopter tout le cycle, et ça rejoint les outils de cartographie de codebase déjà repérés. L'explain-back face à un agent se transpose aussi facilement comme rituel de validation.

Limite pour un brownfield : le repo ne fournit aucun générateur de cartes, seulement la spec des données attendues. La carte technique se calcule sur n'importe quel repo (arborescence et graphe d'imports), mais la carte fonctionnelle n'existe que si chaque fichier porte un tag fonctionnel, posé par les agents quand ils écrivent le V0. Rien n'est prévu pour reconstruire ces tags par rétro-ingénierie d'un code existant. Faire taguer un legacy par un agent reste possible mais hors méthode, et ça bute sur ses propres questions ouvertes (vocabulaire, fichiers partagés, fichiers sans commentaire, tags périmés). Toutes les zones partiraient en « à valider » : la carte ne vaudrait quelque chose qu'après un gros effort d'explain-back.

Le push sur main sans PR est assumé : feature flags, seules les features acceptées actives, avis externe sur les zones à risque. Reste à voir comment ça tient quand plusieurs équipes touchent le même SI, ce que la méthode ne traite pas (binôme unique).

Les questions ouvertes listées par le repo sont des points d'attention à garder en tête avant tout essai : vocabulaire et granularité des tags, bruit du graphe d'imports, sécurité propre aux agents (injection, dépendances inventées, permissions), boucle de recette d'environ huit semaines entre le travail et la correction en prod, place des juniors, fonctionnement après la première mise en prod.

À lire comme un design, pas comme un retour d'expérience : l'auteur dit lui-même qu'il est trop tôt pour conclure.

## Pour aller plus loin

- Repo de la méthode (diagnostic, principes, exemple de cycle, rôles, process, cartes, coordination, prévision, capital de connaissance, comparaison, questions ouvertes) : https://github.com/marmelab/clay-map
- Ward Cunningham, « Working the Program », à l'origine de la métaphore de l'argile : https://www.artima.com/articles/working-the-program
