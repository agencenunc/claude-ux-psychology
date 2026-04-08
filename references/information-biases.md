# 🙈 Information — Biais de filtrage

Les utilisateurs filtrent une grande partie de l'information qu'ils reçoivent, même quand elle est importante. Cette catégorie couvre les biais qui affectent ce que les utilisateurs *voient* et *traitent*.

---

## Biais avec contenu détaillé

### 1. Hick's Law (👀)
**Principe** : Le temps et l'effort nécessaires pour prendre une décision augmentent avec le nombre d'options. Plus de choix = plus de temps = plus de friction.

**Application UX** :
- Réduire le nombre d'options visibles simultanément
- Cacher les options secondaires (progressive disclosure)
- Si impossible de réduire, rendre la liste facilement scannable avec des éléments familiers
- Trop d'options peut paralyser (paradoxe du choix)

**Checklist** :
- Identifier les zones avec trop d'options ou de répétitions
- Toutes les options doivent-elles être affichées en même temps ?
- Les options sont-elles dans un ordre facilement scannable ?
- Les éléments sont-ils familiers pour l'utilisateur ?

**Exemples** : Duolingo (onboarding submergé d'options), Zapier (trop de liens de navigation pendant le checkout, distrait des étapes cruciales).

---

### 2. Confirmation Bias (💼)
**Principe** : Les gens cherchent, interprètent et mémorisent l'information de façon à renforcer leurs croyances existantes.

**Application UX** :
- Les dashboards et feeds algorithmiques créent des "filter bubbles"
- En temps de crise, les utilisateurs cherchent ce qu'ils veulent croire
- Attention aux interfaces qui renforcent les biais existants sans le vouloir

**Exemples** : Coronavirus Dashboard (données interprétées selon les croyances), Facebook (feed optimisé pour ce que l'utilisateur veut voir, créant des bulles de filtre).

---

### 3. Priming (👁)
**Principe** : Des suggestions visuelles ou verbales subtiles aident les utilisateurs à rappeler des informations spécifiques, influençant leurs réponses. Le priming active une association en mémoire à court terme juste avant un autre stimulus.

**Application UX** :
- Les images, couleurs et mots choisis avant une action influencent cette action
- Le priming positif peut augmenter la confiance et l'engagement
- Un anti-priming (images négatives ou anxiogènes) peut nuire à l'expérience

**Exemples** : Hopper (paysage aéroport pour faire rêver du voyage), Superhuman (priming sur les emails utiles du CEO), Brave (priming sur la vie privée pour orienter vers DuckDuckGo au lieu de Google), Tinder (opportunité de priming manquée pendant l'onboarding).

---

### 4. Cognitive Load (🚛)
**Principe** : Effort mental total requis pour accomplir une tâche. C'est la "puissance de traitement" nécessaire. Si l'info dépasse la capacité de traitement, la charge cognitive est trop élevée et l'utilisateur décroche.

**Application UX** :
- Réduire le nombre d'éléments à traiter simultanément
- Regrouper l'information (chunking)
- Utiliser des patterns familiers pour réduire l'effort d'apprentissage
- Éliminer les éléments non essentiels

**Exemples** : Hopper (interface minimale), Snapchat Discover (surcharge cognitive par excès de stimuli).

---

### 5. Anchoring Bias (⚓️)
**Principe** : Les utilisateurs s'appuient fortement sur la première information rencontrée (l'ancre) pour prendre leurs décisions suivantes, même si cette ancre n'a aucun rapport logique.

**Application UX** :
- Afficher le prix barré avant le prix promotionnel
- Présenter l'option la plus chère en premier sur une page pricing
- Montrer la valeur totale avant de demander le paiement
- Utiliser des chiffres élevés comme ancre (nombre d'utilisateurs, d'avis)

**Exemples** : Pages pricing avec prix barré, premières options affichées comme ancres.

---

### 6. Nudge (👉)
**Principe** : Des indices subtils dans l'environnement qui peuvent affecter les décisions sans restreindre les options. La différence fondamentale avec la manipulation : le nudge préserve la liberté de choix.

**Application UX** :
- Pré-sélectionner l'option recommandée (sans empêcher les autres)
- Mettre en avant visuellement le choix préféré
- Utiliser des rappels bienveillants (streaks, progression)
- Ne jamais forcer — si l'utilisateur ne peut pas facilement faire autrement, c'est un dark pattern

**Exemples** : Duolingo (rappels de streaks), Amazon (mise en avant de l'abonnement).

---

### 7. Progressive Disclosure (🍰)
**Principe** : Les utilisateurs sont moins submergés quand les fonctions complexes apparaissent progressivement plutôt que toutes en même temps.

**Application UX** :
- Montrer les fonctions basiques d'abord, avancées ensuite
- Onboarding par étapes plutôt qu'un tutoriel exhaustif
- Menus dépliables pour les options secondaires
- "Afficher plus" plutôt que tout afficher

**Exemples** : Tinder (onboarding progressif — un des meilleurs exemples observés), Hopper (fonctions minimales au départ).

---

### 8. Fitts's Law (🎯)
**Principe** : Le temps pour atteindre une cible est fonction de la distance et de la taille de la cible. Plus c'est grand et proche, plus c'est facile et rapide à cliquer/taper.

**Application UX** :
- Les CTA principaux doivent être grands et proches du regard
- Les actions secondaires peuvent être plus petites et éloignées
- Sur mobile, les éléments cliquables doivent être dans la zone de pouce
- Attention aux petits boutons radio vs. grandes surfaces cliquables

**Exemples** : Amazon (1/3 de l'écran pour l'abonnement vs. petit bouton radio pour l'achat unique — Fitts's Law utilisé pour orienter le choix).

---

### 9. Banner Blindness (🕶)
**Principe** : Les utilisateurs filtrent automatiquement ce qui ressemble à de la publicité ou ce à quoi ils sont exposés de manière répétitive. Le cerveau apprend à ignorer.

**Application UX** :
- Éviter de placer l'information importante aux emplacements habituels des pubs
- Ne pas faire ressembler les éléments importants à des publicités
- Varier les formats et les emplacements pour maintenir l'attention

**Checklist** :
- L'info importante est-elle à l'emplacement habituel des pubs ?
- Est-elle proche de pubs ?
- Ressemble-t-elle à une pub (bannière colorée, animation) ?
- Si oui → le cerveau la bloquera.

---

### 10. Decoy Effect (🕺)
**Principe** : Ajouter une option "leurre" (volontairement peu attractive) rend l'option cible plus attractive par comparaison. L'option leurre n'est pas destinée à être choisie — elle sert à orienter le choix.

**Application UX** :
- Pages pricing à 3 options : l'option du milieu est souvent la cible, renforcée par un leurre
- Comparatifs produits avec une option clairement inférieure
- Attention éthique : le leurre doit rester une vraie option, pas un artifice trompeur

---

### 11. Framing (🖼)
**Principe** : La façon dont l'information est présentée change radicalement la perception et les décisions. Même donnée, deux lectures possibles selon le cadrage.

**Application UX** :
- "95% de satisfaction" vs "5% d'insatisfaction" — même donnée, perception opposée
- Cadrer en termes de gain plutôt que de perte (sauf si Loss Aversion est intentionnelle)
- Les pourcentages, les comparaisons, l'ordre de présentation sont tous du framing

---

## Biais en résumé (définitions courtes)

### 12. Attentional Bias (🐠)
Les pensées de l'utilisateur filtrent ce à quoi il prête attention. Ses préoccupations du moment orientent sa perception.

### 13. Empathy Gap (💔)
Les gens sous-estiment l'influence des émotions sur les comportements utilisateurs. Concevoir pour l'état émotionnel réel, pas l'état rationnel idéal.

### 14. Visual Anchors (⛵️)
Éléments visuels utilisés pour guider le regard de l'utilisateur vers l'information ou l'action clé.

### 15. Von Restorff Effect (🌶)
Ce qui se démarque visuellement est mieux remarqué et mémorisé. Un seul élément différent dans un groupe homogène capte l'attention.

### 16. Visual Hierarchy (🎖)
L'ordre dans lequel les gens perçoivent ce qu'ils voient. Taille, couleur, contraste, position déterminent ce qui est vu en premier.

### 17. Selective Attention (🔭)
Quand les gens sont concentrés sur une tâche, ils filtrent les éléments non pertinents de leur environnement (gorille invisible).

### 18. Survivorship Bias (✈️)
On ne voit que ce qui a survécu au processus de sélection, négligeant tout ce qui a été éliminé. Danger pour l'analyse de données UX.

### 19. Juxtaposition (🍒)
Les éléments proches et visuellement similaires sont perçus comme formant une seule unité.

### 20. Signifiers (🚦)
Éléments d'interface qui communiquent ce qu'ils vont faire quand on interagit avec eux (affordance visible).

### 21. Contrast (🎭)
L'attention est attirée par les poids visuels plus forts. Un élément contrasté dans un environnement uniforme capte le regard.

### 22. External Trigger (🚨)
L'information sur quoi faire ensuite est contenue dans le stimulus lui-même (bouton, notification, email).

### 23. Centre-Stage Effect (🎪)
Tendance à choisir l'option du milieu dans un ensemble d'éléments. Pertinent pour les pages pricing à 3 colonnes.

### 24. Law of Proximity (🍣)
Les éléments proches les uns des autres sont perçus comme liés. Principe fondamental de la Gestalt.

### 25. Tesler's Law (🍬)
Toute application a une complexité irréductible. Si on simplifie trop l'interface, on transfère la complexité à l'utilisateur.

### 26. Spark Effect (🧨)
Les utilisateurs sont plus enclins à agir quand l'effort perçu est faible. Réduire la friction au minimum.

### 27. Feedback Loop (🥏)
Quand l'utilisateur agit, le feedback communique ce qui s'est passé. Sans feedback, l'utilisateur doute que son action a fonctionné.

### 28. Expectations Bias (😻)
Les gens sont influencés par leurs propres attentes. Si on leur dit qu'un produit est premium, ils le percevront comme tel.

### 29. Aesthetic-Usability Effect (🚆)
Les designs esthétiques sont perçus comme plus faciles à utiliser. La beauté crée une tolérance aux petits problèmes d'usabilité.
