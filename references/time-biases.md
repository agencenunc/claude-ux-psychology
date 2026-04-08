# ⏰ Time — Biais liés au temps et à l'action

Les utilisateurs sont occupés, cherchent des raccourcis et sautent aux conclusions rapidement. Cette catégorie couvre les biais qui affectent *quand* et *comment* les utilisateurs décident d'agir.

---

## Biais avec contenu détaillé

### 1. Labor Illusion (🧗‍♂️)
**Principe** : Montrer le travail en cours (même artificiellement) augmente la valeur perçue du résultat. Aussi appelé "KAYAK Effect". Les utilisateurs apprécient davantage les résultats quand ils ont vu l'effort derrière.

**Application UX** :
- Afficher ce qui se passe pendant un chargement ("Recherche parmi 500 hôtels...")
- Animation de traitement plutôt qu'un simple spinner
- Si le résultat arrive trop vite, l'utilisateur peut douter de sa qualité

**Exemples** : Tinder (résultats de matching trop rapides → doute sur la qualité), KAYAK (délai volontaire sur les résultats de recherche pour montrer le travail).

---

### 2. Default Bias (🚶‍♂️)
**Principe** : Les utilisateurs tendent à ne pas changer les paramètres par défaut. L'option pré-sélectionnée est celle qui sera choisie dans la majorité des cas.

**Application UX** :
- Pré-sélectionner l'option qui sert le mieux l'utilisateur (pas juste le business)
- Les opt-in/opt-out par défaut ont un impact massif
- Configuration initiale : les valeurs par défaut sont souvent les valeurs finales

**Attention éthique** : Pré-cocher "Recevoir nos newsletters" ou "Activer le renouvellement automatique" relève du dark pattern si c'est fait dans l'intérêt exclusif du business.

---

### 3. Investment Loops (🏦)
**Principe** : Quand les utilisateurs investissent du temps, de l'effort ou des données dans un produit, ils reviennent plus facilement. Chaque investissement augmente la valeur du produit pour l'utilisateur.

**Application UX** :
- Encourager la personnalisation (profil, préférences, playlists)
- Chaque donnée ajoutée rend le produit plus utile (et le départ plus coûteux)
- Historique, favoris, collections = investissements qui créent de la rétention

---

### 4. Loss Aversion (🕯)
**Principe** : Les gens préfèrent éviter une perte plutôt que réaliser un gain équivalent. La douleur de perdre est psychologiquement environ deux fois plus puissante que le plaisir de gagner.

**Application UX** :
- "Vous allez perdre votre progression" > "Continuez pour gagner des points"
- Essais gratuits qui expirent (perte de l'accès)
- "Ne manquez pas cette offre" plutôt que "Profitez de cette offre"
- Montrer ce que l'utilisateur va perdre en se désabonnant

---

### 5. Commitment & Consistency (👞)
**Principe** : Une fois qu'on a fait un premier pas (même petit), on tend à rester cohérent avec cette action. C'est la base de la technique du "foot-in-the-door".

**Application UX** :
- Commencer par une petite demande (email) avant une grande (achat)
- Micro-engagements progressifs dans l'onboarding
- Quiz ou assessment → les résultats créent un engagement vers l'action
- "Vous avez dit que X vous intéressait" → cohérence avec la déclaration

---

### 6. Sunk Cost Effect (🏝)
**Principe** : Les gens sont réticents à abandonner quelque chose dans lequel ils ont déjà investi (temps, argent, effort), même si continuer n'est pas rationnel. Devient un "fallacy" quand ça pousse à des choix qui ne rendent pas plus heureux.

**Application UX** :
- "Vous avez déjà complété 3 modules sur 5" → motivation à finir
- Gamification qui montre l'investissement accumulé (streaks, niveaux)
- Rappeler l'effort déjà investi pour prévenir le churn

**Attention éthique** : Exploiter le sunk cost pour retenir des utilisateurs malheureux est manipulatoire. Combiner avec des Exit Points.

---

### 7. Reactance (🌋)
**Principe** : Quand quelqu'un sent qu'on lui retire ses choix ou limite ses alternatives, il réagit en faisant l'opposé de ce qu'on voulait. Augmente la résistance à la persuasion.

**Application UX** :
- Ne jamais forcer ("Vous DEVEZ...") — toujours laisser le choix
- Les pop-ups agressifs de newsletter déclenchent la reactance
- "Non merci, je préfère payer plein pot" est un dark pattern (shame clicking)
- Proposer plutôt qu'imposer

---

### 8. Law of the Instrument (🔨)
**Principe** : Quand on acquiert un nouvel outil, on voit des opportunités de l'utiliser partout. "Si le seul outil que vous avez est un marteau, tout ressemble à un clou" (Maslow).

**Application UX** :
- Pertinent pour les équipes produit : ne pas appliquer la même solution à tous les problèmes
- Chaque feature request n'a pas besoin de la même réponse technique
- Diversifier les approches de résolution

---

### 9. Temptation Bundling (🍭)
**Principe** : On est plus enclin à faire les choses difficiles quand elles sont couplées à quelque chose de désirable. Combiner la corvée avec le plaisir.

**Application UX** :
- Compléter un profil ennuyeux + débloquer un badge/récompense
- Formation obligatoire + contenu exclusif en bonus
- Tâche administrative + gamification

---

### 10. Dunning-Kruger Effect (🎩)
**Principe** : Les personnes peu compétentes dans un domaine surestiment leurs compétences. Les experts, inversement, sous-estiment les leurs.

**Application UX** :
- Les débutants ont besoin de guidage qu'ils ne demanderont pas (ils pensent savoir)
- Les experts ont besoin de shortcuts qu'ils ne découvriront pas seuls (ils sous-estiment le produit)
- Adapter l'interface au niveau réel, pas au niveau perçu

---

### 11. Discoverability (🔍)
**Principe** : La facilité avec laquelle les utilisateurs peuvent découvrir les fonctionnalités du produit. Si une fonctionnalité géniale est introuvable, elle n'existe pas.

**Application UX** :
- Les fonctionnalités cachées derrière des gestes (swipe, long press) doivent être signalées
- Onboarding progressif pour révéler les fonctionnalités au bon moment
- Tooltips et coaches marks pour les nouvelles fonctionnalités

---

### 12. Second-Order Effect (🐍)
**Principe** : Les conséquences des conséquences. Toute action a des effets directs (1er ordre) et des effets indirects souvent imprévus (2e ordre).

**Application UX** :
- Ajouter un popup de newsletter (1er ordre : plus d'emails collectés) → 2e ordre : augmentation du taux de rebond, dégradation de l'image
- Simplifier l'inscription (1er ordre : plus d'inscriptions) → 2e ordre : comptes de mauvaise qualité, spam
- Toujours penser aux conséquences en chaîne

---

## Biais en résumé (définitions courtes)

### 13. Decision Fatigue (🌛)
Plus on prend de décisions, moins on est capable de décider rationnellement. Réduire le nombre de décisions demandées à l'utilisateur.

### 14. Observer-Expectancy Effect (🥽)
Les biais des chercheurs influencent inconsciemment les participants d'une expérience. Double-aveugle quand possible.

### 15. Weber's Law (🌱)
Les utilisateurs s'adaptent mieux aux petits changements incrémentaux qu'aux grandes ruptures. Refonte progressive > big bang.

### 16. Parkinson's Law (🎈)
Le temps nécessaire à une tâche s'étend pour remplir le temps disponible. Donner des deadlines courtes pour les formulaires et les workflows.

### 17. Affect Heuristic (🌤)
Les émotions actuelles obscurcissent le jugement. Concevoir pour l'état émotionnel probable de l'utilisateur à ce moment précis.

### 18. Hyperbolic Discounting (📉)
Les gens prioritisent les bénéfices immédiats au détriment de gains futurs plus importants. Rendre les bénéfices long terme tangibles maintenant.

### 19. Chronoception (⌚️)
La perception du temps est subjective. Un chargement avec animation semble plus court qu'un écran figé.

### 20. Cashless Effect (💳)
Les gens dépensent plus quand ils ne voient pas l'argent physiquement partir. Attention à la transparence des prix dans les achats digitaux.

### 21. Self-serving Bias (🌚)
Les gens s'attribuent le mérite des succès et blâment les autres pour les échecs. Implications pour les messages d'erreur et de succès.

### 22. Pareto Principle (🥬)
80% des effets viennent de 20% des causes. Identifier les 20% de fonctionnalités qui génèrent 80% de la valeur.

### 23. Backfire Effect (🔫)
Quand les convictions sont remises en question, elles se renforcent. Ne pas confronter directement les croyances de l'utilisateur.

### 24. False Consensus Effect (🌈)
Les gens surestiment le degré d'accord des autres avec eux. Danger pour les product teams qui projettent leurs propres besoins.

### 25. Bandwagon Effect (🚋)
Tendance à adopter des croyances en proportion du nombre de personnes qui les partagent. Amplificateur de la Social Proof.

### 26. Barnum-Forer Effect (🧙‍♂️)
Croire que des descriptions de personnalité génériques s'appliquent spécifiquement à soi. Base des quiz de personnalité et des recommandations "personnalisées".

### 27. IKEA Effect (🛋)
Quand les utilisateurs créent partiellement quelque chose, ils le valorisent bien plus. Personnalisation, customisation, co-création.

### 28. Planning Fallacy (🧚‍♂️)
Les gens sous-estiment systématiquement le temps nécessaire pour compléter une tâche. En tenir compte dans les estimations UX.
