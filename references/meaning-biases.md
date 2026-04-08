# 🔮 Meaning — Biais de construction de sens

Quand les utilisateurs essaient de donner du sens à l'information, ils inventent des histoires et font des hypothèses pour combler les trous. Cette catégorie couvre les biais qui affectent comment les utilisateurs *interprètent* ce qu'ils perçoivent.

---

## Biais avec contenu détaillé

### 1. Social Proof (👥)
**Principe** : Les utilisateurs adaptent leur comportement en fonction de ce que font les autres. Un des leviers de persuasion les plus puissants.

**Application UX** :
- Afficher le nombre d'utilisateurs, d'avis, de téléchargements
- Montrer le choix le plus populaire ("Most popular", "Best seller")
- Témoignages clients avec nom, photo, poste
- "X personnes regardent ce produit en ce moment"

**Attention** : L'absence de social proof peut nuire (ex: podcast sans indicateur de popularité, l'utilisateur ne sait pas si ça vaut le coup).

**Exemples** : Tinder (choix des utilisateurs précédents), Amazon (choix les plus populaires), Airbnb (filtres populaires par destination), Spotify podcasts (absence de social proof = problème).

---

### 2. Scarcity (🦄)
**Principe** : Les gens valorisent davantage ce qui est en quantité limitée. La rareté augmente la valeur perçue et l'urgence d'agir.

**Application UX** :
- "Plus que 3 en stock"
- "Offre valable jusqu'à dimanche"
- Places limitées, éditions limitées
- Compteur de temps réel

**Attention éthique** : La fausse rareté (stock artificiellement limité, compteur bidon) est un dark pattern. La rareté doit être réelle pour être éthique.

---

### 3. Curiosity Gap (💭)
**Principe** : L'écart entre ce qu'on sait et ce qu'on veut savoir crée un désir irrésistible de chercher l'information manquante. Base du clickbait, mais utilisable éthiquement.

**Application UX** :
- Teasers qui révèlent partiellement une info ("Découvrez pourquoi...")
- Notifications qui donnent juste assez d'info pour donner envie de cliquer
- Previews partielles de contenu premium

**Attention éthique** : Si le contenu ne livre pas sur la promesse du teaser, c'est du clickbait trompeur. Le Curiosity Gap doit mener à une vraie valeur.

---

### 4. Mental Model (🖲)
**Principe** : Les utilisateurs ont une représentation préconçue du fonctionnement des choses. Si le produit casse ce modèle mental, il y aura friction et confusion.

**Application UX** :
- Respecter les conventions d'interface (logo en haut à gauche, panier en haut à droite)
- Si on innove, accompagner le changement (onboarding, tooltips)
- Tester avec de vrais utilisateurs pour découvrir leurs modèles mentaux
- Les modèles mentaux varient selon l'âge, la culture, l'expertise

---

### 5. Familiarity Bias (👨‍👩‍👧‍👦)
**Principe** : Préférence innée pour ce qui est familier. Plus on est exposé à quelque chose, plus on l'apprécie. Utiliser des patterns communs quand on crée de nouvelles expériences.

**Application UX** :
- Utiliser des patterns d'interface que les utilisateurs connaissent déjà
- Introduire les nouveautés par petites touches
- Mere Exposure Effect : la répétition augmente l'appréciation

---

### 6. Skeuomorphism (🕹)
**Principe** : Les interfaces qui imitent des objets du monde réel facilitent l'adoption. Repose sur le Familiarity Bias et le concept d'affordance (les actions que l'utilisateur considère possibles).

**Application UX** :
- Icône de poubelle pour supprimer, enveloppe pour email
- Boutons avec relief/ombre qui "demandent" à être cliqués
- Glisser-déposer qui imite la manipulation physique
- Le skeuomorphisme n'est pas forcément visuel — il peut être comportemental

---

### 7. Reciprocity (🎁)
**Principe** : Norme sociale de répondre à une action positive par une autre action positive. Dans le digital, offrir de la valeur d'abord augmente la confiance et l'engagement.

**Application UX** :
- Offrir du contenu gratuit avant de demander un email
- Essai gratuit avant abonnement
- Aide gratuite, valeur immédiate → l'utilisateur se sent redevable
- Personnalisation et attention aux détails = réciprocité émotionnelle

---

### 8. Singularity Effect (🤝)
**Principe** : Les utilisateurs se soucient disproportionnellement d'un individu par rapport à un groupe. Une histoire personnelle touche plus qu'une statistique.

**Application UX** :
- Un témoignage détaillé > "10 000 clients satisfaits"
- Humaniser avec des visages, des prénoms, des histoires
- "Marie a économisé 2h/semaine" > "Nos clients économisent en moyenne 2h/semaine"

---

### 9. Variable Reward (🎰)
**Principe** : Les récompenses variables et inattendues créent plus d'engagement que les récompenses prévisibles. Le cerveau libère plus de dopamine quand la récompense est imprévisible.

**Application UX** :
- Scroll infini avec contenu varié (feeds sociaux)
- Notifications à intervalles variables
- Gamification avec récompenses surprise
- Rotation de contenus/offres

**Attention éthique** : Ce mécanisme est le même que celui des machines à sous. L'utiliser de façon responsable implique de ne pas créer de dépendance et de respecter les exit points.

---

### 10. Aha! Moment (🎉)
**Principe** : Le moment où un nouvel utilisateur réalise pour la première fois la valeur du produit. Moment crucial pour la rétention — s'il n'arrive jamais, l'utilisateur churn.

**Application UX** :
- Identifier quel est le Aha! Moment de votre produit
- Concevoir l'onboarding pour y arriver le plus vite possible
- Réduire le temps entre inscription et première valeur reçue
- Exemples célèbres : Facebook (7 amis en 10 jours), Slack (2000 messages échangés)

---

### 11. Goal Gradient Effect (🥅)
**Principe** : La motivation augmente à mesure qu'on se rapproche de l'objectif. Les gens accélèrent quand la fin est en vue.

**Application UX** :
- Barres de progression qui montrent l'avancement
- "Plus que 2 étapes !" dans un formulaire
- Cartes de fidélité pré-tamponnées (illusion de progression)
- Profils "à 80% complétés"

---

### 12. Occam's Razor (💈)
**Principe** : Les solutions simples sont souvent meilleures que les solutions complexes. Quand deux designs accomplissent le même objectif, préférer le plus simple.

**Application UX** :
- Quel est le minimum d'information nécessaire pour accomplir la tâche ?
- Quelqu'un sans mes connaissances trouverait-il ça confus ?
- Comment réduire l'effort de moitié ?

---

### 13. Noble Edge Effect (🎗)
**Principe** : Les utilisateurs préfèrent les entreprises socialement responsables, à condition que l'engagement soit perçu comme sincère.

**Application UX** :
- Afficher les actions RSE de façon authentique
- Ne pas en faire trop — le greenwashing se retourne contre vous
- Montrer l'impact réel plutôt que des promesses vagues

---

### 14. Hawthorne Effect (🧿)
**Principe** : Les gens changent de comportement quand ils savent qu'ils sont observés. Implication majeure pour les tests utilisateurs.

**Application UX** :
- Les résultats de tests utilisateurs supervisés peuvent être biaisés
- Les analytics "en conditions réelles" sont souvent plus fiables
- Compenser en variant les méthodes (tests modérés + analytics + A/B tests)

---

## Biais en résumé (définitions courtes)

### 15. Halo Effect (👼)
Les gens jugent un produit/personne en se basant sur leur ressenti envers un seul trait. Un beau design → "ce produit doit être fiable".

### 16. Miller's Law (☎️)
La mémoire de travail ne peut contenir que 7±2 éléments simultanément. Limiter les groupes d'options à cette taille.

### 17. Unit Bias (🍱)
Une unité de quelque chose semble la quantité optimale. Présenter le contenu en unités naturelles (1 article, 1 leçon, 1 module).

### 18. Flow State (🌊)
État d'immersion totale dans une tâche. L'interface doit minimiser les interruptions pour préserver le flow.

### 19. Authority Bias (👑)
Plus d'importance accordée aux opinions des figures d'autorité. Labels "recommandé par...", endorsements d'experts.

### 20. Pseudo-Set Framing (🏺)
Les tâches qui font partie d'un groupe sont plus tentantes à compléter. Créer des ensembles (collections, séries, parcours).

### 21. Group Attractiveness Effect (🎊)
Les éléments individuels semblent plus attractifs quand présentés en groupe.

### 22. Curse of Knowledge (🚰)
Ne pas réaliser que les autres n'ont pas le même niveau de connaissance. Écrire pour le niveau de l'utilisateur, pas le sien.

### 23. Self-Initiated Triggers (📮)
Les utilisateurs interagissent plus avec les prompts qu'ils ont configurés eux-mêmes (alertes personnalisées, rappels choisis).

### 24. Survey Bias (✏️)
Les réponses aux enquêtes sont biaisées vers le socialement acceptable. Les gens disent ce qu'ils pensent qu'on veut entendre.

### 25. Cognitive Dissonance (🎭)
La douleur de tenir deux idées opposées en même temps. Réduire les contradictions dans l'interface et le messaging.

### 26. Feedforward (💫)
Quand les utilisateurs savent à quoi s'attendre avant d'agir. Previews, aperçus, descriptions de résultat.

### 27. Hindsight Bias (🏒)
Les gens surestiment leur capacité à prédire les résultats après les faits. Implication pour les post-mortems et l'analyse de données.

### 28. Law of Similarity (🎏)
Les utilisateurs perçoivent une relation entre les éléments qui se ressemblent visuellement (Gestalt).

### 29. Law of Prägnanz (🌓)
Les utilisateurs interprètent les images ambiguës de la façon la plus simple et complète possible (Gestalt).

### 30. Streisand Effect (🐘)
Tenter de censurer une information finit par augmenter sa visibilité. Pertinent pour la gestion de crise et les messages d'erreur.

### 31. Spotlight Effect (🔦)
Les gens croient qu'ils sont plus remarqués qu'ils ne le sont réellement. Les utilisateurs hésitent à agir par peur du jugement.

### 32. Fresh Start Effect (🗓)
Les utilisateurs sont plus enclins à agir quand il y a un sentiment de nouveau départ (lundi, 1er janvier, nouvelle saison, après une mise à jour).
