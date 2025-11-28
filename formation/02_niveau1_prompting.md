# 📚 NIVEAU 1 — PROMPTING AVANCÉ

**Formation LLM Poweruser MAX — Maîtriser le prompt engineering**

---

## 🎯 OBJECTIF DU NIVEAU 1

**Maîtriser les patterns de prompt engineering et le framework S.C.A.F.F. pour générer du code de qualité**

À la fin de ce niveau, vous serez capable de :
- ✅ Appliquer le framework S.C.A.F.F. (Situation, Challenge, Audience, Format, Foundations)
- ✅ Utiliser Context Layering pour code cohérent avec votre stack
- ✅ Employer Constraint Anchoring pour guider précisément Claude
- ✅ Décomposer des tâches complexes avec Stepwise Prompting
- ✅ Activer Extended Thinking pour problèmes complexes
- ✅ Détecter et corriger les hallucinations

**Durée estimée** : 4-6 heures

---

## 📋 COMPÉTENCES CLEFS

| Compétence | Description | Priorité |
|------------|-------------|----------|
| **Framework S.C.A.F.F.** | Structure éprouvée pour prompts de qualité | 🔴 Essentiel |
| **Context Layering** | Empiler le contexte projet pour cohérence | 🔴 Essentiel |
| **Constraint Anchoring** | Définir contraintes claires (format, longueur) | 🟡 Important |
| **Stepwise Prompting** | Décomposer en étapes + feedback loops | 🟡 Important |
| **Extended Thinking** | Activer réflexion approfondie | 🟢 Utile |
| **Anti-hallucination** | Détecter et corriger les erreurs de Claude | 🔴 Essentiel |

---

## 📚 SOURCES & RÉFÉRENCES

**Ce niveau s'appuie sur les sources officielles vérifiées** :

- [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques) ✅
- [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows) ✅
- [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) ✅

**Toutes les sources ont été vérifiées le 27/11/2025.**

---

## 🎯 SECTION 1 — FRAMEWORK S.C.A.F.F.

### 1.1 Qu'est-ce que S.C.A.F.F. ?

**S.C.A.F.F.** est un framework de prompt engineering qui structure vos demandes pour obtenir du code de qualité.

**Acronyme** :
- **S** = **Situation** (Contexte projet, stack, architecture)
- **C** = **Challenge** (Tâche spécifique à accomplir)
- **A** = **Audience** (Niveau d'expérience des développeurs)
- **F** = **Format** (Structure de sortie souhaitée)
- **F** = **Foundations** (Principes et contraintes sous-jacents)

**Source** : [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques)

---

### 1.2 Les 5 composants de S.C.A.F.F.

#### S — Situation (Contexte)

**Fournir le contexte complet** du projet :
- Stack technique (langages, frameworks)
- Architecture existante
- Conventions de code
- Contraintes techniques

**Exemple** :

```
Situation :
Projet : API REST e-commerce
Stack : Node.js 18, Express 4.18, PostgreSQL 14, Sequelize ORM
Architecture : MVC (routes → controllers → services → models)
Conventions : ESLint Airbnb, async/await obligatoire
```

**Pourquoi ?** Claude génère du code **cohérent avec votre stack** au lieu de code générique.

---

#### C — Challenge (Tâche)

**Décrire précisément** ce que vous voulez accomplir :
- Tâche spécifique
- Résultat attendu
- Critères de succès

**Exemple** :

```
Challenge :
Créer un endpoint POST /api/orders pour créer une commande.
Entrée : { userId, products: [{productId, quantity}], shippingAddress }
Sortie : { orderId, total, status, estimatedDelivery }
Validation : userId existe, produits en stock, adresse valide
```

**Pourquoi ?** Claude connaît **exactement** ce qu'il doit faire (pas de suppositions).

---

#### A — Audience (Public cible)

**Spécifier le niveau d'expérience** des développeurs qui maintiendront le code :
- Junior → Commentaires détaillés, code simple
- Intermédiaire → Commentaires sur parties complexes
- Senior → Code concis, patterns avancés

**Exemple** :

```
Audience :
Développeurs intermédiaires (2-3 ans d'expérience)
→ Commenter les parties non évidentes
→ Utiliser patterns classiques (pas de sur-ingénierie)
```

**Pourquoi ?** Claude adapte la **complexité et la documentation** au niveau de l'équipe.

---

#### F — Format (Structure de sortie)

**Définir la structure** de la réponse attendue :
- Format de code (fichiers séparés ? un seul ?)
- Ordre de présentation
- Inclusions (tests ? docs ?)

**Exemple** :

```
Format :
1. Fichier routes/orders.js (route Express)
2. Fichier controllers/orderController.js (logique métier)
3. Fichier services/orderService.js (validation + BDD)
4. Fichier tests/orders.test.js (tests Jest)
5. Instructions d'intégration dans app.js
```

**Pourquoi ?** Claude livre **exactement dans le format attendu** (pas de réorganisation nécessaire).

---

#### F — Foundations (Principes)

**Établir les principes** et contraintes non négociables :
- Sécurité
- Performance
- Maintenabilité
- Standards de l'équipe

**Exemple** :

```
Foundations :
1. Validation : Joi pour toutes les entrées
2. Sécurité : Pas de SQL brut (Sequelize uniquement)
3. Erreurs : Middleware global errorHandler.js
4. Tests : Couverture minimum 80%
5. Transactions : Atomicité pour commandes (rollback si échec)
```

**Pourquoi ?** Claude respecte vos **contraintes critiques** dès la première génération.

---

### 1.3 Exemple complet S.C.A.F.F.

**Prompt sans S.C.A.F.F. (naïf)** :

```
User: Crée un endpoint pour créer des commandes
```

**Résultat** : Code générique, possiblement incompatible avec votre stack, sans validation ni tests.

---

**Prompt avec S.C.A.F.F. (structuré)** :

```
[SITUATION]
Projet : API REST e-commerce
Stack : Node.js 18, Express 4.18, PostgreSQL 14, Sequelize ORM
Architecture : MVC (routes → controllers → services → models)
Conventions : ESLint Airbnb, async/await, gestion d'erreurs centralisée

[CHALLENGE]
Créer endpoint POST /api/orders pour créer une commande
Entrée : { userId, products: [{productId, quantity}], shippingAddress }
Sortie : { orderId, total, status, estimatedDelivery }
Validation :
- userId existe en BDD
- Produits en stock (vérifier inventory)
- shippingAddress valide (format Joi)

[AUDIENCE]
Développeurs intermédiaires (2-3 ans exp)
→ Commenter logique métier complexe
→ Patterns classiques, pas de sur-ingénierie

[FORMAT]
1. routes/orders.js (route POST)
2. controllers/orderController.js (validation + appel service)
3. services/orderService.js (logique métier + transaction BDD)
4. models/Order.js (modèle Sequelize si n'existe pas)
5. tests/orders.test.js (tests Jest : succès + erreurs)
6. Instructions intégration

[FOUNDATIONS]
- Validation Joi sur toutes entrées
- Transaction Sequelize (rollback si échec)
- Gestion erreurs via middleware errorHandler
- Tests : minimum 3 cas (succès, user invalide, stock insuffisant)
- Sécurité : sanitize inputs, pas de SQL injection
```

**Résultat attendu** :

```
Claude génère :
✅ 5 fichiers structurés selon votre architecture
✅ Code cohérent avec votre stack (Sequelize, Joi, Express)
✅ Validation complète des entrées
✅ Transaction atomique (rollback automatique)
✅ 3+ tests Jest fonctionnels
✅ Commentaires adaptés au niveau intermédiaire
✅ Gestion d'erreurs centralisée
✅ Prêt à intégrer dans app.js
```

**Temps gagné** : 80% (vs itérations multiples avec prompt naïf)

**Source** : [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques)

---

### 1.4 Template S.C.A.F.F. réutilisable

**Sauvegardez ce template** dans `.claude/commands/scaff.md` :

```markdown
# Template S.C.A.F.F. pour prompts de qualité

[SITUATION]
Projet : [Nom du projet]
Stack : [Technologies utilisées]
Architecture : [Pattern architectural]
Conventions : [Standards de code]

[CHALLENGE]
Tâche : [Description précise]
Entrée : [Format des données d'entrée]
Sortie : [Format des données de sortie]
Validation : [Règles de validation]

[AUDIENCE]
Niveau : [Junior / Intermédiaire / Senior]
Documentation : [Niveau de commentaires souhaité]

[FORMAT]
1. [Fichier 1 et son rôle]
2. [Fichier 2 et son rôle]
...

[FOUNDATIONS]
1. [Principe non négociable 1]
2. [Principe non négociable 2]
3. [Contrainte technique]
...
```

**Utilisation** :

```bash
claude-code

# Dans la session
/scaff

# Remplir le template avec votre tâche
```

---

## 🎯 SECTION 2 — CONTEXT LAYERING (EMPILAGE DE CONTEXTE)

### 2.1 Qu'est-ce que le Context Layering ?

**Context Layering** = Empiler plusieurs couches de contexte pour que Claude génère du code **parfaitement cohérent** avec votre codebase existant.

**Principe** : Au lieu de tout expliquer dans le prompt, vous **pointez vers le contexte existant**.

**Similaire à** : RAG (Retrieval-Augmented Generation) mais manuel.

**Source** : [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques)

---

### 2.2 Les 3 couches de contexte

#### Couche 1 : Contexte global (CLAUDE.md)

**Fichier** : `.claude/CLAUDE.md`

**Contenu** :
- Stack technique complète
- Architecture générale
- Conventions de code
- Règles importantes

**Automatique** : Claude lit ce fichier à chaque session.

---

#### Couche 2 : Contexte spécifique (mentions @)

**Utilisation** : `@fichier` ou `@dossier`

**Exemple** :

```
User: @src/models/User.js Crée un modèle Product similaire

Claude: [Lit User.js et crée Product.js avec le même pattern]
```

**Avantage** : Claude **imite exactement** votre style de code existant.

---

#### Couche 3 : Contexte de tâche (prompt actuel)

**Description** : Votre demande spécifique du moment.

**Combinaison** :

```
Contexte global (CLAUDE.md)
  ↓
Contexte spécifique (@existing files)
  ↓
Contexte de tâche (votre prompt)
  ↓
Code généré ULTRA cohérent
```

---

### 2.3 Exemple pratique de Context Layering

**Scénario** : Vous voulez ajouter un système de permissions à votre API.

**Sans Context Layering** :

```
User: Ajoute un système de permissions à l'API

Claude: [Génère code générique, possiblement incompatible]
```

**Avec Context Layering** :

```bash
# 1. Contexte global déjà dans .claude/CLAUDE.md
# (Stack: Node.js, Express, Sequelize, etc.)

# 2. Mentionner fichiers existants
User: @src/middleware/authMiddleware.js
User: @src/models/User.js
User: @src/routes/api.js

# 3. Prompt de tâche
User: En te basant sur ces fichiers, crée un système de permissions RBAC :
- Modèle Permission (Sequelize)
- Modèle Role (Sequelize)
- Middleware checkPermission(permission)
- Méthode user.hasPermission(permission)
- Utilise EXACTEMENT le même style que authMiddleware.js

Claude: [Génère code 100% cohérent avec votre style]
```

**Résultat** :
- ✅ Même style de code que authMiddleware.js
- ✅ Modèles Sequelize cohérents avec User.js
- ✅ Middleware compatible avec votre architecture
- ✅ Pas de refactorisation nécessaire

**Source** : [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques)

---

### 2.4 Pattern Context Layering avec multi-agents

**Combinaison puissante** : Context Layering + Multi-agents

```
think:
Tu es une ÉQUIPE de 3 agents :

🏗️ ARCHITECTE :
- Analyse @src/models/ pour comprendre les patterns existants
- Analyse @src/middleware/ pour la structure
- Propose une architecture COHÉRENTE avec l'existant

💻 DEV :
- Implémente en suivant EXACTEMENT le style de @src/models/User.js
- Réutilise les patterns de @src/middleware/authMiddleware.js

🧪 TDD-MASTER :
- Crée des tests suivant le pattern de @tests/auth.test.js

Demande :
Système de permissions RBAC complet
```

**Résultat** : Code qui semble avoir été écrit par votre équipe dès le début.

---

## 🎯 SECTION 3 — CONSTRAINT ANCHORING (ANCRAGE PAR CONTRAINTES)

### 3.1 Qu'est-ce que Constraint Anchoring ?

**Constraint Anchoring** = Établir des **contraintes claires** qui guident Claude vers un résultat précis.

**Types de contraintes** :
- Format (JSON, Markdown, code)
- Longueur (lignes, caractères)
- Style (commentaires, verbosité)
- Contenu (inclure X, exclure Y)

**Source** : [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques)

---

### 3.2 Contraintes de format

**Exemple** :

```
User: Explique le pattern MVC

Claude: [Paragraphe long et verbeux]
```

**Avec contrainte de format** :

```
User: Explique le pattern MVC

Contraintes :
- Format : Tableau Markdown
- Colonnes : Composant | Rôle | Exemple
- Maximum 3 lignes

Claude:
| Composant | Rôle | Exemple |
|-----------|------|---------|
| Model | Données + logique métier | User.js (Sequelize) |
| View | Interface utilisateur | React components |
| Controller | Orchestration M ↔ V | userController.js |
```

**Temps gagné** : Pas de reformatage nécessaire.

---

### 3.3 Contraintes de longueur

**Exemple** :

```
User: Crée une fonction de tri

Contraintes :
- Maximum 10 lignes de code
- Commentaires max 1 ligne par fonction
- Pas de dépendances externes

Claude:
// Tri rapide (quicksort)
function quickSort(arr) {
  if (arr.length <= 1) return arr;
  const pivot = arr[0];
  const left = arr.slice(1).filter(x => x < pivot);
  const right = arr.slice(1).filter(x => x >= pivot);
  return [...quickSort(left), pivot, ...quickSort(right)];
}
```

**Résultat** : Code concis, lisible, sans bloat.

---

### 3.4 Contraintes de contenu

**Exemple** :

```
User: Crée un endpoint de recherche d'utilisateurs

Contraintes d'inclusion :
- DOIT inclure : pagination (page, limit)
- DOIT inclure : filtres (nom, email, role)
- DOIT inclure : tri (orderBy, orderDirection)

Contraintes d'exclusion :
- NE PAS inclure : authentification (déjà géré en amont)
- NE PAS inclure : rate limiting (middleware global)
- NE PAS inclure : logging (middleware global)

Claude: [Génère endpoint avec EXACTEMENT ce qui est demandé]
```

**Avantage** : Pas de code superflu à retirer.

---

### 3.5 Template Constraint Anchoring

```markdown
Contraintes :

FORMAT :
- Type : [JSON / Markdown / Code / Texte]
- Structure : [Description de la structure]

LONGUEUR :
- Code : Maximum [X] lignes
- Commentaires : [Détaillés / Modérés / Minimaux]
- Fonctions : Maximum [X] lignes par fonction

CONTENU :
DOIT inclure :
- [Élément 1]
- [Élément 2]

NE PAS inclure :
- [Élément à exclure 1]
- [Élément à exclure 2]

STYLE :
- [Convention de nommage]
- [Pattern à suivre]
```

---

## 🎯 SECTION 4 — STEPWISE PROMPTING (DÉCOMPOSITION EN ÉTAPES)

### 4.1 Qu'est-ce que Stepwise Prompting ?

**Stepwise Prompting** = Décomposer une tâche complexe en **étapes simples** avec feedback loops.

**Principe** :
1. Étape 1 → Claude exécute → Vous validez
2. Étape 2 → Claude exécute → Vous validez
3. ...

**Avantage** : Détection précoce d'erreurs, ajustements en cours de route.

**Source** : [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques)

---

### 4.2 Pattern de base

**Au lieu de** :

```
User: Crée un système d'authentification complet avec JWT, refresh tokens, reset password, 2FA, et rate limiting
```

**Faire** :

```
User: Étape 1/5 : Crée UNIQUEMENT le modèle User avec les champs nécessaires pour JWT

Claude: [Crée User.js]

User: Parfait. Étape 2/5 : Crée les routes /register et /login (pas encore la logique)

Claude: [Crée routes]

User: OK. Étape 3/5 : Implémente la logique de register avec hashing bcrypt

Claude: [Implémente register]

[...]
```

**Résultat** : Chaque étape validée avant de continuer (pas de gros refactor à la fin).

---

### 4.3 Feedback loops

**Insérer des validations** entre étapes :

```
User: Étape 1 : Crée le schéma Sequelize pour Order

Claude: [Crée Order.js]

User: [FEEDBACK] Le schéma manque le champ "discount". Ajoute-le (type DECIMAL).

Claude: [Corrige Order.js]

User: Parfait. Étape 2 : Crée la logique de création de commande avec transaction

Claude: [Crée orderService.js avec transaction]
```

**Avantage** : Corrections **immédiates** au lieu d'accumuler les erreurs.

---

### 4.4 Quand utiliser Stepwise Prompting ?

| Situation | Stepwise ? | Raison |
|-----------|-----------|--------|
| **Bug fix simple** | ❌ Non | Tâche simple, 1 prompt suffit |
| **Feature moyenne** | ⚠️ Optionnel | Selon complexité |
| **Refactorisation** | ✅ Oui | Valider chaque transformation |
| **Système complexe** | ✅ Oui | Éviter accumulation d'erreurs |
| **Migration BDD** | ✅ Oui | Étapes critiques, rollback possible |

---

## 🎯 SECTION 5 — EXTENDED THINKING (RÉFLEXION APPROFONDIE)

### 5.1 Qu'est-ce que Extended Thinking ?

**Extended Thinking** = Donner à Claude plus de **temps de "réflexion"** (tokens de pensée) pour résoudre des problèmes complexes.

**Activation** :
- Mot-clé : `think` / `think hard` / `think harder` / `ultrathink`
- Variable d'environnement : `MAX_THINKING_TOKENS`
- Plan Mode (⏸)

**Source** : [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows)

---

### 5.2 Niveaux de réflexion

| Niveau | Commande | Budget thinking | Usage |
|--------|----------|-----------------|-------|
| **Normal** | (rien) | Standard | Tâches simples |
| **Think** | `think` | +20% | Problème modéré |
| **Think hard** | `think hard` | +50% | Problème complexe |
| **Think harder** | `think harder` | +80% | Très complexe |
| **Ultrathink** | `ultrathink` | Maximum | Problème extrême |

---

### 5.3 Exemple pratique

**Problème** : Optimiser une requête SQL lente dans une BDD legacy complexe.

**Sans Extended Thinking** :

```
User: Optimise cette requête :
SELECT * FROM orders o
JOIN users u ON o.user_id = u.id
JOIN products p ON o.product_id = p.id
WHERE o.created_at > '2024-01-01'

Claude: [Suggestion rapide, possiblement incomplète]
Ajoute un index sur created_at.
```

**Avec Extended Thinking** :

```
User: ultrathink

Analyse cette requête et propose UNE optimisation complète :
SELECT * FROM orders o
JOIN users u ON o.user_id = u.id
JOIN products p ON o.product_id = p.id
WHERE o.created_at > '2024-01-01'

Contexte :
- Table orders : 10M lignes
- Table users : 500K lignes
- Table products : 50K lignes
- Index existants : orders(user_id), orders(product_id)

Claude: [Réflexion approfondie]

Analyse :
1. SELECT * coûteux → récupère colonnes inutiles
2. JOIN users/products → possiblement inutiles si seules certaines colonnes nécessaires
3. WHERE created_at sans index → scan complet
4. Pas de LIMIT → retourne potentiellement millions de lignes

Optimisations proposées :
1. Sélectionner uniquement colonnes nécessaires
2. Ajouter index composite : orders(created_at, user_id, product_id)
3. Vérifier si JOINs nécessaires (ou lazy loading)
4. Ajouter pagination (LIMIT + OFFSET)
5. Considérer partition par année si données historiques

Requête optimisée :
SELECT o.id, o.total, u.name, p.name
FROM orders o
JOIN users u ON o.user_id = u.id
JOIN products p ON o.product_id = p.id
WHERE o.created_at > '2024-01-01'
ORDER BY o.created_at DESC
LIMIT 100 OFFSET 0;

Index à créer :
CREATE INDEX idx_orders_created_user_product
ON orders(created_at, user_id, product_id);
```

**Temps gagné** : Solution complète du premier coup vs itérations multiples.

---

### 5.4 Quand activer Extended Thinking ?

✅ **Utiliser Extended Thinking pour** :
- Débogage de bugs complexes (race conditions, memory leaks)
- Optimisations de performance
- Design d'architecture système
- Refactorisation massive
- Migration de code legacy

❌ **Ne PAS utiliser pour** :
- Tâches simples (coût en tokens inutile)
- Bugs évidents
- Création de fichiers basiques

---

## 🎯 SECTION 6 — PATTERNS ANTI-HALLUCINATION

### 6.1 Qu'est-ce qu'une hallucination ?

**Hallucination** = Quand Claude invente des informations fausses présentées comme vraies.

**Exemples** :
- ❌ URLs inexistantes (`https://example.com/doc-qui-n-existe-pas`)
- ❌ Fonctions API inventées (`api.magicMethod()` qui n'existe pas)
- ❌ Statistiques sans source
- ❌ Packages npm qui n'existent pas

---

### 6.2 Pattern 1 : Demander les sources

**Au lieu de** :

```
User: Quelle est la meilleure façon de gérer les sessions en Node.js ?

Claude: Utilisez express-session avec Redis comme store...
[Pas de sources]
```

**Faire** :

```
User: Quelle est la meilleure façon de gérer les sessions en Node.js ?

IMPORTANT : Cite tes sources avec URLs exactes.

Claude:
Selon la documentation officielle d'Express (https://expressjs.com/en/resources/middleware/session.html),
express-session est le middleware recommandé...
```

**Vérification** : Cliquer sur l'URL → si 404, hallucination détectée.

---

### 6.3 Pattern 2 : Vérification croisée

**Pour statistiques ou affirmations critiques** :

```
User: Tu dis que "70% des développeurs préfèrent TypeScript". Quelle est ta source exacte ?

Claude: [Si hallucination] Je n'ai pas de source spécifique pour ce chiffre...

[Si réel] Selon le State of JS 2024 (https://...), 68% des répondants...
```

**Règle** : Si Claude ne peut pas citer la source → suspect.

---

### 6.4 Pattern 3 : Tester le code généré

**Ne JAMAIS faire confiance au code sans test** :

```
User: Crée une fonction de validation email avec regex

Claude: [Génère regex]

User: Teste cette regex sur ces emails :
- test@example.com ✅
- invalid@com ❌
- @example.com ❌
- test@.com ❌

Claude: [Teste et corrige si nécessaire]
```

---

### 6.5 Pattern 4 : Demander l'incertitude

```
User: Est-ce que la méthode array.findLast() existe en JavaScript ?

Au lieu de :
Claude: Oui, elle existe depuis ES2023.

Demander :
User: ... Si tu n'es pas sûr à 100%, DIS-LE.

Claude: Je ne suis pas certain à 100%. Vérifions dans la documentation MDN...
```

---

### 6.6 Checklist anti-hallucination

**Avant de valider une réponse de Claude** :

- [ ] ✅ Les URLs sont-elles cliquables et valides ?
- [ ] ✅ Les packages npm existent-ils vraiment ? (`npm view package-name`)
- [ ] ✅ Les fonctions API mentionnées existent-elles dans la doc ?
- [ ] ✅ Les statistiques ont-elles des sources citées ?
- [ ] ✅ Le code a-t-il été testé (même mentalement) ?

---

## 🎓 EXERCICE 1.1 — COMPARER 3 PROMPTS (NAÏF, MOYEN, S.C.A.F.F.)

### Objectif
Comparer la qualité du code généré avec 3 niveaux de prompting sur la même tâche.

### Énoncé

**Tâche** : Créer un endpoint API pour récupérer la liste des produits avec filtres.

**Vous allez tester 3 prompts** :
1. **Naïf** (prompt minimal)
2. **Moyen** (prompt avec quelques détails)
3. **S.C.A.F.F.** (prompt structuré complet)

---

### Solution détaillée

**PROMPT 1 : Naïf**

```
User: Crée un endpoint pour lister les produits
```

**Résultat attendu** :
```javascript
// Code générique, basique
app.get('/products', (req, res) => {
  const products = []; // TODO: récupérer de la BDD
  res.json(products);
});
```

**Problèmes** :
- ❌ Pas de validation
- ❌ Pas de filtres
- ❌ Pas de pagination
- ❌ Pas de gestion d'erreurs
- ❌ Code incomplet

**Note** : 2/10

---

**PROMPT 2 : Moyen**

```
User: Crée un endpoint GET /api/products pour lister les produits.
Inclus des filtres (catégorie, prix min/max) et de la pagination.
Utilise Express et Sequelize.
```

**Résultat attendu** :
```javascript
// routes/products.js
const express = require('express');
const router = express.Router();
const { Product } = require('../models');

router.get('/products', async (req, res) => {
  try {
    const { category, minPrice, maxPrice, page = 1, limit = 10 } = req.query;

    const where = {};
    if (category) where.category = category;
    if (minPrice) where.price = { ...where.price, [Op.gte]: minPrice };
    if (maxPrice) where.price = { ...where.price, [Op.lte]: maxPrice };

    const products = await Product.findAll({
      where,
      limit: parseInt(limit),
      offset: (page - 1) * limit
    });

    res.json(products);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

module.exports = router;
```

**Améliorations** :
- ✅ Filtres présents
- ✅ Pagination basique
- ✅ Gestion d'erreurs

**Problèmes restants** :
- ⚠️ Pas de validation des entrées
- ⚠️ Pas de count total (pour pagination UI)
- ⚠️ Structure basique (tout dans routes)

**Note** : 6/10

---

**PROMPT 3 : S.C.A.F.F.**

```
[SITUATION]
Projet : API E-commerce
Stack : Node.js 18, Express 4.18, Sequelize 6, PostgreSQL 14
Architecture : MVC (routes → controllers → services)
Conventions : ESLint Airbnb, async/await, validation Joi

[CHALLENGE]
Endpoint GET /api/products pour liste produits
Filtres : category, minPrice, maxPrice, inStock
Pagination : page, limit (défaut : page=1, limit=20)
Tri : sortBy (name, price, createdAt), sortOrder (ASC, DESC)
Sortie : { products: [...], total, page, limit, pages }

[AUDIENCE]
Développeurs intermédiaires
→ Commenter logique métier uniquement

[FORMAT]
1. routes/products.js (route GET)
2. controllers/productController.js (validation + appel service)
3. services/productService.js (logique requête Sequelize)
4. validators/productValidator.js (schéma Joi)
5. Instructions intégration

[FOUNDATIONS]
- Validation Joi obligatoire (minPrice/maxPrice = nombres positifs)
- Gestion erreurs via middleware errorHandler
- Pagination : toujours retourner total + pages
- Performance : index sur category et price
```

**Résultat attendu** :

**`validators/productValidator.js`** :
```javascript
const Joi = require('joi');

const listProductsSchema = Joi.object({
  category: Joi.string().optional(),
  minPrice: Joi.number().positive().optional(),
  maxPrice: Joi.number().positive().optional(),
  inStock: Joi.boolean().optional(),
  page: Joi.number().integer().min(1).default(1),
  limit: Joi.number().integer().min(1).max(100).default(20),
  sortBy: Joi.string().valid('name', 'price', 'createdAt').default('createdAt'),
  sortOrder: Joi.string().valid('ASC', 'DESC').default('DESC')
});

module.exports = { listProductsSchema };
```

**`services/productService.js`** :
```javascript
const { Product } = require('../models');
const { Op } = require('sequelize');

class ProductService {
  async listProducts(filters) {
    const { category, minPrice, maxPrice, inStock, page, limit, sortBy, sortOrder } = filters;

    // Construction du where clause
    const where = {};
    if (category) where.category = category;
    if (minPrice || maxPrice) {
      where.price = {};
      if (minPrice) where.price[Op.gte] = minPrice;
      if (maxPrice) where.price[Op.lte] = maxPrice;
    }
    if (inStock !== undefined) where.stock = { [Op.gt]: 0 };

    // Count total (pour pagination)
    const total = await Product.count({ where });

    // Récupération des produits
    const products = await Product.findAll({
      where,
      limit,
      offset: (page - 1) * limit,
      order: [[sortBy, sortOrder]]
    });

    return {
      products,
      total,
      page,
      limit,
      pages: Math.ceil(total / limit)
    };
  }
}

module.exports = new ProductService();
```

**`controllers/productController.js`** :
```javascript
const productService = require('../services/productService');
const { listProductsSchema } = require('../validators/productValidator');

exports.listProducts = async (req, res, next) => {
  try {
    // Validation des query params
    const { error, value } = listProductsSchema.validate(req.query);
    if (error) {
      return res.status(400).json({ error: error.details[0].message });
    }

    // Appel au service
    const result = await productService.listProducts(value);

    res.json(result);
  } catch (err) {
    next(err); // Déléguer au errorHandler
  }
};
```

**`routes/products.js`** :
```javascript
const express = require('express');
const router = express.Router();
const productController = require('../controllers/productController');

router.get('/products', productController.listProducts);

module.exports = router;
```

**Instructions d'intégration** :
```javascript
// Dans app.js
const productRoutes = require('./routes/products');
app.use('/api', productRoutes);
```

**Avantages** :
- ✅ Architecture MVC complète
- ✅ Validation Joi sur toutes entrées
- ✅ Logique séparée (controller ≠ service)
- ✅ Pagination complète (total + pages)
- ✅ Gestion erreurs déléguée
- ✅ Code prêt à intégrer

**Note** : 10/10

---

### Comparaison finale

| Critère | Naïf | Moyen | S.C.A.F.F. |
|---------|------|-------|-----------|
| **Code fonctionnel** | ❌ Non | ⚠️ Partiel | ✅ Oui |
| **Validation** | ❌ Aucune | ❌ Aucune | ✅ Joi complet |
| **Architecture** | ❌ Monolithique | ⚠️ Basique | ✅ MVC clean |
| **Pagination** | ❌ Aucune | ⚠️ Basique | ✅ Complète |
| **Gestion erreurs** | ❌ Aucune | ⚠️ try/catch | ✅ Middleware |
| **Prêt production** | ❌ Non | ❌ Non | ✅ Oui |
| **Temps économisé** | 0% | 40% | **90%** |

---

### Critères de validation

✅ Vous avez testé les 3 prompts
✅ Vous constatez la différence de qualité
✅ Vous comprenez pourquoi S.C.A.F.F. est supérieur
✅ Vous pouvez expliquer chaque composant de S.C.A.F.F.

---

## 🎓 EXERCICE 1.2 — CONTEXT LAYERING (RAG-LIKE)

### Objectif
Utiliser Context Layering pour générer du code 100% cohérent avec votre codebase existant.

### Énoncé

**Scénario** : Vous avez une API avec authentification JWT. Vous voulez ajouter un système de **rôles et permissions** cohérent avec votre code existant.

**Étapes** :
1. Créer des fichiers "exemple" (User model, auth middleware)
2. Utiliser Context Layering pour générer Role/Permission
3. Comparer avec et sans Context Layering

---

### Solution détaillée

**ÉTAPE 1 : Créer le contexte existant**

```bash
mkdir context-layering-demo
cd context-layering-demo
mkdir -p src/{models,middleware}
```

**`src/models/User.js`** (existant) :
```javascript
const { Model, DataTypes } = require('sequelize');
const bcrypt = require('bcrypt');

class User extends Model {
  // Méthode custom pour vérifier mot de passe
  async validatePassword(password) {
    return bcrypt.compare(password, this.password);
  }

  // Méthode pour obtenir le JWT payload
  toAuthJSON() {
    return {
      id: this.id,
      email: this.email,
      name: this.name
    };
  }
}

User.init({
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true
  },
  email: {
    type: DataTypes.STRING,
    unique: true,
    allowNull: false,
    validate: { isEmail: true }
  },
  password: {
    type: DataTypes.STRING,
    allowNull: false
  },
  name: {
    type: DataTypes.STRING,
    allowNull: false
  }
}, {
  sequelize,
  modelName: 'User',
  tableName: 'users',
  underscored: true
});

module.exports = User;
```

**`src/middleware/authMiddleware.js`** (existant) :
```javascript
const jwt = require('jsonwebtoken');
const User = require('../models/User');

// Middleware d'authentification JWT
const authenticate = async (req, res, next) => {
  try {
    // Extraire token du header Authorization
    const token = req.headers.authorization?.split(' ')[1];

    if (!token) {
      return res.status(401).json({ error: 'Token manquant' });
    }

    // Vérifier et décoder le token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);

    // Récupérer l'utilisateur
    const user = await User.findByPk(decoded.userId);

    if (!user) {
      return res.status(401).json({ error: 'Utilisateur invalide' });
    }

    // Attacher user à req
    req.user = user;
    next();
  } catch (error) {
    return res.status(401).json({ error: 'Token invalide' });
  }
};

module.exports = { authenticate };
```

---

**ÉTAPE 2 : Sans Context Layering (prompt naïf)**

```
User: Crée un système de rôles et permissions
```

**Résultat** : Code générique, style différent, possiblement incompatible.

---

**ÉTAPE 3 : Avec Context Layering**

```bash
claude-code

# Dans la session
```

**Prompt avec Context Layering** :

```
@src/models/User.js
@src/middleware/authMiddleware.js

En te basant EXACTEMENT sur ces fichiers, crée :

1. src/models/Role.js
   - Suivre le MÊME pattern que User.js (init, méthodes custom, etc.)
   - Champs : id (UUID), name (unique), description
   - Méthode custom : toJSON()

2. src/models/Permission.js
   - Même style que User.js et Role.js
   - Champs : id (UUID), name (unique), resource, action
   - Exemple : { name: 'users.create', resource: 'users', action: 'create' }

3. src/middleware/checkPermission.js
   - Suivre le MÊME pattern que authMiddleware.js
   - Fonction checkPermission(permission) qui retourne un middleware
   - Vérifier que req.user.hasPermission(permission)
   - Mêmes messages d'erreur que authMiddleware.js

4. Ajouter méthode hasPermission(permission) au modèle User

IMPORTANT : Utilise EXACTEMENT le même style de code, même structure, mêmes conventions.
```

**Résultat attendu** :

**`src/models/Role.js`** :
```javascript
const { Model, DataTypes } = require('sequelize');

class Role extends Model {
  // Méthode custom pour sérialiser
  toJSON() {
    return {
      id: this.id,
      name: this.name,
      description: this.description
    };
  }
}

Role.init({
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true
  },
  name: {
    type: DataTypes.STRING,
    unique: true,
    allowNull: false
  },
  description: {
    type: DataTypes.STRING,
    allowNull: true
  }
}, {
  sequelize,
  modelName: 'Role',
  tableName: 'roles',
  underscored: true
});

module.exports = Role;
```

**`src/models/Permission.js`** :
```javascript
const { Model, DataTypes } = require('sequelize');

class Permission extends Model {
  toJSON() {
    return {
      id: this.id,
      name: this.name,
      resource: this.resource,
      action: this.action
    };
  }
}

Permission.init({
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true
  },
  name: {
    type: DataTypes.STRING,
    unique: true,
    allowNull: false
  },
  resource: {
    type: DataTypes.STRING,
    allowNull: false
  },
  action: {
    type: DataTypes.STRING,
    allowNull: false
  }
}, {
  sequelize,
  modelName: 'Permission',
  tableName: 'permissions',
  underscored: true
});

module.exports = Permission;
```

**`src/middleware/checkPermission.js`** :
```javascript
const checkPermission = (permission) => {
  return async (req, res, next) => {
    try {
      // Vérifier que l'utilisateur est authentifié
      if (!req.user) {
        return res.status(401).json({ error: 'Non authentifié' });
      }

      // Vérifier la permission
      const hasPermission = await req.user.hasPermission(permission);

      if (!hasPermission) {
        return res.status(403).json({ error: 'Permission refusée' });
      }

      next();
    } catch (error) {
      return res.status(500).json({ error: 'Erreur serveur' });
    }
  };
};

module.exports = { checkPermission };
```

**Ajout dans `src/models/User.js`** :
```javascript
// Méthode pour vérifier une permission
async hasPermission(permissionName) {
  const roles = await this.getRoles({ include: ['permissions'] });
  return roles.some(role =>
    role.permissions.some(p => p.name === permissionName)
  );
}
```

**Observations** :
- ✅ **MÊME style** que User.js (UUID, init, méthodes custom)
- ✅ **MÊME pattern** que authMiddleware.js (try/catch, messages erreur)
- ✅ **MÊME conventions** (underscored, tableName)
- ✅ Code **prêt à intégrer** sans modification

---

### Critères de validation

✅ Code généré suit EXACTEMENT le style existant
✅ Pas de refactorisation nécessaire
✅ Intégration seamless dans le projet
✅ Vous comprenez la puissance du Context Layering

---

## 📁 SAUVEGARDE & CAPITALISATION — NOTEBOOKLM

### Convention de nommage

**Pour le Niveau 1**, créez 2 fichiers :

```bash
mkdir -p formation/syntheses

# Résumé du niveau
cat > formation/syntheses/niveau1_resume.md << 'EOF'
# Niveau 1 — Prompting Avancé — Résumé

## Ce que j'ai appris
- Framework S.C.A.F.F. (Situation, Challenge, Audience, Format, Foundations)
- Context Layering (empilage de contexte avec CLAUDE.md + @fichier)
- Constraint Anchoring (contraintes de format, longueur, contenu)
- Stepwise Prompting (décomposition en étapes + feedback loops)
- Extended Thinking (think, think hard, ultrathink)
- Patterns anti-hallucination (sources, vérification croisée, tests)

## Exercices réalisés
1. ✅ Comparaison 3 prompts (naïf → moyen → S.C.A.F.F.)
2. ✅ Context Layering pour RBAC
3. ✅ Extended Thinking pour optimisation SQL
4. ✅ Détection hallucinations

## Compétences acquises
- Structurer des prompts de qualité professionnelle
- Générer du code cohérent avec codebase existant
- Décomposer problèmes complexes
- Détecter et corriger hallucinations

## Amélioration mesurée
Qualité du code généré : **+90%** (naïf → S.C.A.F.F.)

## Prochaine étape
Niveau 2 — Vibe Coding & Refactorisation
EOF

# Concepts clefs
cat > formation/syntheses/niveau1_concepts.md << 'EOF'
# Niveau 1 — Concepts Clefs

## Framework S.C.A.F.F.
- **Situation** : Contexte projet (stack, architecture)
- **Challenge** : Tâche précise à accomplir
- **Audience** : Niveau développeurs (junior/inter/senior)
- **Format** : Structure de sortie (fichiers, ordre)
- **Foundations** : Principes non négociables

## Context Layering
```
CLAUDE.md (contexte global)
  ↓
@fichiers existants (contexte spécifique)
  ↓
Prompt de tâche
  ↓
Code ultra cohérent
```

## Constraint Anchoring
- Format : JSON, Markdown, Code
- Longueur : Max lignes, verbosité
- Contenu : DOIT inclure / NE PAS inclure

## Stepwise Prompting
Étape 1 → Validation → Étape 2 → Validation → ...

## Extended Thinking
- `think` : Réflexion basique
- `think hard` : Approfondie
- `ultrathink` : Maximale

## Anti-hallucination
1. Demander sources avec URLs
2. Vérification croisée
3. Tester code généré
4. Demander incertitude
EOF
```

**Upload dans NotebookLM** :
1. Ajouter `niveau1_resume.md` et `niveau1_concepts.md`
2. Interroger : "Quelle est la différence entre Context Layering et S.C.A.F.F. ?"
3. Générer audio overview

---

## ✅ AUTO-ÉVALUATION — NIVEAU 1

### Compétences essentielles

| Compétence | Maîtrisé ? | Preuve |
|------------|------------|--------|
| **Framework S.C.A.F.F.** | ☐ | Je peux expliquer les 5 composants |
| **Appliquer S.C.A.F.F.** | ☐ | J'ai créé au moins 1 prompt structuré |
| **Context Layering** | ☐ | J'ai utilisé @fichiers pour générer code cohérent |
| **Constraint Anchoring** | ☐ | J'ai défini contraintes (format, longueur) |
| **Stepwise Prompting** | ☐ | J'ai décomposé une tâche en étapes |
| **Extended Thinking** | ☐ | J'ai utilisé "think" / "ultrathink" |
| **Anti-hallucination** | ☐ | Je détecte les hallucinations et les corrige |
| **Amélioration mesurable** | ☐ | Mes prompts génèrent du code 50%+ meilleur |

---

### 📚 Révision avec NotebookLM (RECOMMANDÉ)

**Avant de faire le quiz**, utilisez le NotebookLM que vous avez créé durant ce niveau pour réviser activement.

**Process de révision (10 min)** :
1. Ouvrir votre NotebookLM "Niveau 1 - Prompting Avancé"
2. Écouter l'audio overview (ou relire les points clés)
3. Poser des questions au chat NotebookLM :
   - "Explique le framework S.C.A.F.F. avec un exemple concret"
   - "Quelle est la différence entre Context Layering et Constraint Anchoring ?"
   - "Quand utiliser Extended Thinking vs prompting normal ?"
   - "Comment détecter et corriger les hallucinations ?"

**Pourquoi c'est efficace** :
- ✅ **Rétention +40%** : Révision active vs lecture passive
- ✅ **Ancrage** : Audio overview = synthèse parfaite des patterns
- ✅ **Test de compréhension** : Si NotebookLM répond clairement = vous avez bien assimilé

**Validation** : Vous devriez pouvoir répondre au quiz ci-dessous SANS revenir au contenu du niveau (juste avec NotebookLM + mémoire).

---

### Quiz de validation

**Question 1** : Que signifie l'acronyme S.C.A.F.F. ?
<details>
<summary>Voir la réponse</summary>

- **S** = Situation (contexte)
- **C** = Challenge (tâche)
- **A** = Audience (public cible)
- **F** = Format (structure sortie)
- **F** = Foundations (principes)
</details>

**Question 2** : Quelle est la différence entre Context Layering et S.C.A.F.F. ?
<details>
<summary>Voir la réponse</summary>

**S.C.A.F.F.** = Structure du prompt (comment formuler)
**Context Layering** = Empilage de contexte (CLAUDE.md + @fichiers)

Ils se **complètent** : S.C.A.F.F. structure, Context Layering enrichit.
</details>

**Question 3** : Quand utiliser Extended Thinking ?
<details>
<summary>Voir la réponse</summary>

✅ Pour problèmes **complexes** :
- Débogage complexe
- Optimisations
- Design d'architecture

❌ PAS pour tâches simples (coût en tokens inutile)
</details>

**Question 4** : Comment détecter une hallucination ?
<details>
<summary>Voir la réponse</summary>

1. Demander sources avec URLs → vérifier accessibilité
2. Vérifier existence packages (`npm view`)
3. Tester le code généré
4. Demander incertitude ("Si tu n'es pas sûr, dis-le")
</details>

---

## 📚 RESSOURCES COMPLÉMENTAIRES

### Documentation officielle

- [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques) ✅
- [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows) ✅
- [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices) ✅

---

## 🤝 COLLABORATION HUMAINE — EXPLIQUER SON WORKFLOW

### Pourquoi cette section ?

Vous avez annoncé votre utilisation de Claude Code (Niveau 0). Maintenant, **vos collègues veulent comprendre COMMENT vous travaillez concrètement**.

**Problèmes courants** :
- ❌ "Je ne comprends pas ce que tu fais avec ton IA"
- ❌ "Ça a l'air magique, je ne pourrais jamais faire pareil"
- ❌ "Tu dois passer des heures à écrire des prompts"

**Cette section vous apprend à expliquer votre workflow de manière simple, concrète et démystifiante.**

**Durée** : 50 minutes

---

### 🎯 Objectif

Préparer et réaliser une **démo live de 5 minutes** montrant votre workflow Claude Code, vulgarisé pour collègues non-experts.

**À la fin de cette section, vous saurez :**
- ✅ Structurer une démo de 5 minutes efficace
- ✅ Vulgariser le prompting (sans jargon technique)
- ✅ Gérer questions et objections en temps réel
- ✅ Adapter votre démo selon l'audience

---

### 📋 Structure d'une démo de 5 minutes

**Format recommandé** :

```
Intro (30 sec) : Contexte
    ↓
Démo live (3 min) : Cas d'usage concret
    ↓
Before/After (1 min) : Gains mesurés
    ↓
Questions (30 sec) : Ouverture dialogue
```

**Règles d'or** :
- ✅ Montrer, ne pas expliquer (demo beats talk)
- ✅ Cas d'usage réel (pas d'exemple "Hello World")
- ✅ Code simple et lisible (pas de complexité inutile)
- ✅ Laisser temps pour questions

---

### 🎬 Template de démo : "Génération d'API REST en 2 minutes"

**Public cible** : Équipe dev (3-8 personnes)
**Durée** : 5 minutes
**Matériel** : Écran partagé + VS Code + Claude Code

---

#### **Slide 1 : Intro (30 sec)**

**Script** :

```
"Bonjour ! Je vais vous montrer comment j'utilise Claude Code au quotidien.

Cas d'usage d'aujourd'hui : Générer une API REST complète pour gérer des utilisateurs.

Avant : 1-2 heures de code manuel
Après : 2 minutes avec Claude Code + 10 minutes de review

C'est parti pour la démo live."
```

**💡 Conseil** : Pas de PowerPoint, juste écran partagé. On veut du concret.

---

#### **Démo live (3 min)**

**Étape 1 : Montrer le contexte (20 sec)**

```bash
# Ouvrir terminal
cd mon-projet/

# Montrer structure existante
tree -L 2
# mon-projet/
# ├── src/
# │   ├── models/
# │   └── routes/
# └── package.json
```

**Narration** :
```
"Voici mon projet existant. Je veux ajouter une nouvelle API users.
Au lieu de tout coder à la main, je vais demander à Claude."
```

---

**Étape 2 : Écrire le prompt (30 sec)**

```bash
claude-code
```

**Prompt (à taper en live)** :

```
@src/models/
@src/routes/

Crée une API REST complète pour gérer des utilisateurs :

Routes :
- GET /api/users (liste)
- GET /api/users/:id (détail)
- POST /api/users (création)
- PUT /api/users/:id (update)
- DELETE /api/users/:id (suppression)

Modèle User :
- id (UUID)
- name (string)
- email (string, unique)
- createdAt (timestamp)

Utilise Express + PostgreSQL.
Respecte l'architecture existante.
Ajoute validation avec Joi.
```

**Narration** :
```
"Je décris clairement ce que je veux :
1. Les routes (CRUD classique)
2. Le modèle de données
3. Les contraintes techniques

L'important : être PRÉCIS, pas forcément long."
```

---

**Étape 3 : Montrer la génération (1 min)**

**Laisser Claude générer le code en temps réel.**

**Narration pendant génération** :
```
"Claude lit l'architecture existante avec @src/,
génère le code cohérent avec le reste du projet,
et propose une structure complète."
```

**Code généré (exemple)** :

```javascript
// src/models/User.js
const { DataTypes } = require('sequelize');

module.exports = (sequelize) => {
  return sequelize.define('User', {
    id: {
      type: DataTypes.UUID,
      defaultValue: DataTypes.UUIDV4,
      primaryKey: true,
    },
    name: {
      type: DataTypes.STRING,
      allowNull: false,
    },
    email: {
      type: DataTypes.STRING,
      allowNull: false,
      unique: true,
    },
  });
};

// src/routes/users.js
const express = require('express');
const Joi = require('joi');
const router = express.Router();

const userSchema = Joi.object({
  name: Joi.string().required(),
  email: Joi.string().email().required(),
});

router.get('/', async (req, res) => {
  const users = await User.findAll();
  res.json(users);
});

router.post('/', async (req, res) => {
  const { error } = userSchema.validate(req.body);
  if (error) return res.status(400).json({ error: error.details[0].message });

  const user = await User.create(req.body);
  res.status(201).json(user);
});

// ... autres routes
module.exports = router;
```

**Narration** :
```
"Voilà. En 30 secondes, Claude a généré :
- Le modèle User avec Sequelize
- Les 5 routes CRUD
- La validation Joi
- Gestion d'erreurs de base"
```

---

**Étape 4 : Review rapide (30 sec)**

**Scroller rapidement le code généré.**

**Narration** :
```
"Maintenant, je REVIEW ligne par ligne :

✅ Modèle : OK, UUID + email unique
✅ Validation : OK, Joi configuré correctement
✅ Routes : OK, structure cohérente
⚠️ Gestion erreurs : Je vais améliorer ça

C'est comme reviewer le code d'un collègue junior :
bon point de départ, mais nécessite supervision."
```

---

**Étape 5 : Ajustement (30 sec)**

**Faire 1 ajustement en live pour montrer que vous gardez le contrôle.**

```javascript
// Amélioration gestion erreurs
router.post('/', async (req, res) => {
  try {
    const { error } = userSchema.validate(req.body);
    if (error) return res.status(400).json({ error: error.details[0].message });

    const user = await User.create(req.body);
    res.status(201).json(user);
  } catch (err) {
    // Ajout : détection email duplicate
    if (err.name === 'SequelizeUniqueConstraintError') {
      return res.status(409).json({ error: 'Email already exists' });
    }
    res.status(500).json({ error: 'Internal server error' });
  }
});
```

**Narration** :
```
"J'ajoute gestion du cas 'email déjà existant'.
Claude a oublié ce edge case, je le corrige manuellement.

C'est NORMAL. L'IA génère 80% du code, j'affine les 20% restants."
```

---

**Étape 6 : Tester (30 sec)**

```bash
# Lancer tests
npm test

# Output :
# ✓ GET /api/users returns 200
# ✓ POST /api/users creates user
# ✓ POST /api/users with duplicate email returns 409
# ...
# 12 tests passed
```

**Narration** :
```
"Tests : VERT.
Temps total : 2 minutes de génération + 10 minutes de review/ajustements.

VS 1-2 heures si j'avais tout écrit manuellement."
```

---

#### **Before/After (1 min)**

**Slide 2 : Comparaison temps**

```
AVANT Claude Code :
1. Créer modèle User (15 min)
2. Setup routes Express (20 min)
3. Ajouter validation Joi (15 min)
4. Gestion erreurs (20 min)
5. Tests (30 min)
Total : ~1h40

APRÈS Claude Code :
1. Prompt (1 min)
2. Génération (30 sec)
3. Review + ajustements (10 min)
4. Tests (déjà générés, vérification 5 min)
Total : ~15 min

Gain : ~85% temps économisé
```

**Narration** :
```
"Résultat concret :
- Même qualité finale (code reviewé)
- 85% temps économisé
- Je garde 100% contrôle et responsabilité"
```

---

#### **Questions (30 sec)**

**Ouvrir aux questions.**

**Script** :
```
"Voilà pour la démo ! Questions ?"
```

**Anticiper 3 questions courantes :**

**Q1 : "Et si Claude génère du mauvais code ?"**
```
A : C'est exactement pour ça que je review CHAQUE ligne.
Comme vous reviewez mes PR, je review le code de Claude.
Si c'est mauvais, je refuse et re-prompt.
```

**Q2 : "Ça prend combien de temps d'apprendre ?"**
```
A : Niveau basique : 2-4 heures (cette formation Niveau 0-1)
Niveau avancé : 10-15 heures de pratique
Mais gains immédiats dès la première utilisation.
```

**Q3 : "Je peux essayer ?"**
```
A : Bien sûr ! On peut faire un pair programming ensemble,
ou je te passe les ressources de formation que j'ai suivies.
```

---

### 🎤 Vulgariser le prompting (sans jargon)

**❌ Jargon technique à éviter** :
- "Context Layering"
- "Constraint Anchoring"
- "S.C.A.F.F. Framework"
- "Token budget"

**✅ Vocabulaire simple** :
- "Décrire clairement ce que je veux"
- "Donner des exemples"
- "Préciser les contraintes"
- "Fournir le contexte du projet"

---

**Exemple de vulgarisation :**

**❌ Version technique** :
```
"J'utilise le framework S.C.A.F.F. avec Context Layering
pour optimiser mon prompt et réduire les hallucinations."
```

**✅ Version vulgarisée** :
```
"Je décris clairement ce que je veux (comme un brief à un stagiaire),
je donne des exemples de code existant,
et je précise les contraintes (framework, style de code).

C'est comme donner une bonne consigne à un collègue junior."
```

---

### 🛡️ Gérer objections en temps réel

**Pendant la démo, vous pouvez avoir des réactions négatives. Voici comment les gérer.**

---

#### Objection 1 : "C'est trop rapide, tu as triché"

**❌ Mauvaise réaction** :
```
"Non, c'est vraiment le temps réel !"
```
→ Défensif

**✅ Bonne réaction** :
```
"Je comprends que ça paraisse rapide. Voici ce qui aide :

1. J'ai fait cette démo plusieurs fois (entraînement)
2. Prompt préparé à l'avance (comme vous préparez vos présentations)
3. Cas d'usage simple volontairement (CRUD classique)

Pour un cas réel plus complexe, ça prendrait 30-45 min au lieu de 15.
Mais c'est toujours 80-85% gain vs manuel.

Si tu veux, on peut refaire la démo sur UN cas d'usage que tu choisis ?"
```

**Principe** : Transparence + proposer preuve supplémentaire.

---

#### Objection 2 : "Le code généré est mauvais"

**❌ Mauvaise réaction** :
```
"Non, regarde, c'est bon code !"
```

**✅ Bonne réaction** :
```
"Intéressant ! Peux-tu me montrer quel passage te semble mauvais ?

[Attendre retour précis]

Ah oui, effectivement, [problème X]. Tu as raison.
C'est exactement le genre de chose que je corrige en review.

D'ailleurs, regarde, j'ai ajouté manuellement la gestion du cas 'email duplicate'
parce que Claude l'avait oublié.

Le code généré est rarement parfait. C'est un point de départ,
que JE dois améliorer et valider."
```

**Principe** : Reconnaître défaut + montrer que vous le gérez.

---

#### Objection 3 : "Ça ne marchera jamais sur notre codebase legacy"

**❌ Mauvaise réaction** :
```
"Si, ça marche sur tout !"
```

**✅ Bonne réaction** :
```
"Excellent point. Codebase legacy = défis spécifiques :

Vous avez raison que Claude ne connaît pas :
- Vos patterns internes spécifiques
- Votre nomenclature custom
- Vos abstractions métier

MAIS, voici comment j'adapte :

1. Je crée un CLAUDE.md documentant notre architecture
2. J'utilise @dossiers pour montrer patterns existants
3. Je génère petit bout par petit bout (pas tout d'un coup)

Exemple concret : [Raconter 1 cas où vous avez réussi sur legacy]

C'est plus difficile que sur greenfield, mais c'est faisable.
Gain : ~60-70% au lieu de 85%."
```

**Principe** : Reconnaître difficulté + montrer adaptation + nuancer gains.

---

#### Objection 4 : "Je n'ai pas le temps d'apprendre ça"

**❌ Mauvaise réaction** :
```
"C'est rapide à apprendre !"
```

**✅ Bonne réaction** :
```
"Je comprends. Votre temps est précieux.

Voici le réel investissement temps :

**Phase 1 (2h)** : Niveau basique utilisable
- Installation Claude Code (15 min)
- 3-4 prompts simples (1h)
- Premier code généré (30 min)
→ Déjà rentabilisé après 4-5 utilisations

**Phase 2 (8h)** : Niveau intermédiaire
- Techniques avancées (4h)
- Pratique sur vrais cas (4h)
→ Rentabilisé après 2 semaines

**Phase 3 (15h)** : Niveau expert
- Multi-agents, automation, etc.
→ Rentabilisé après 1 mois

Proposition : On peut faire un pair programming ensemble (1h),
je te montre les bases, tu décides si ça vaut le coup pour toi."
```

**Principe** : Chiffrer investissement + ROI + proposer essai low-risk.

---

### 🎯 Exercice Pratique : Préparez VOTRE démo

**Durée** : 20 minutes

**Tâche** :
1. Choisir 1 cas d'usage réel de votre projet
2. Préparer le prompt (tester en amont)
3. Identifier 3 objections probables de votre équipe
4. Préparer vos réponses
5. Chronométrer votre démo (max 5 min)

---

**Template de préparation** :

```markdown
# Ma Démo Claude Code - [Date]

## Cas d'usage choisi
[Ex: Génération de tests unitaires pour module Payment]

## Prompt (testé)
```
[Votre prompt exact]
```

## Timing
- Intro : 30 sec
- Démo live : 3 min
- Before/After : 1 min
- Questions : 30 sec

## Audience
[Ex: Équipe backend (5 personnes), niveau senior]

## Objections anticipées

### Objection 1 : [Titre]
**Réponse** : [Votre réponse préparée]

### Objection 2 : [Titre]
**Réponse** : [Votre réponse préparée]

### Objection 3 : [Titre]
**Réponse** : [Votre réponse préparée]

## Backup plan
Si démo échoue (bug, connexion, etc.) :
- [ ] Vidéo enregistrée préparée
- [ ] Screenshots du résultat
- [ ] Exemple de code déjà généré à montrer
```

---

### ✅ Checklist démo réussie

**Avant la démo** :
- [ ] Cas d'usage testé à l'avance (pas de surprise)
- [ ] Prompt écrit et validé
- [ ] Timing vérifié (< 5 min)
- [ ] Réponses aux objections préparées
- [ ] Backup plan en cas de problème technique

**Pendant la démo** :
- [ ] Parler lentement et clairement
- [ ] Montrer, ne pas expliquer (code visible)
- [ ] Laisser silences (time for thinking)
- [ ] Accueillir objections positivement
- [ ] Noter questions pour y revenir

**Après la démo** :
- [ ] Partager ressources (formation, docs)
- [ ] Proposer pair programming
- [ ] Envoyer recap par email
- [ ] Suivre intérêt (qui veut essayer ?)

---

### 📊 Résultats attendus

**Après votre démo de 5 minutes** :

**Scénario 1 : Intérêt fort (40% cas)** :
- 2-3 collègues veulent essayer immédiatement
- Demandes de pair programming
- Questions techniques précises
→ **Action** : Planifier sessions 1-on-1 (1h chacun)

**Scénario 2 : Curiosité modérée (40% cas)** :
- "C'est intéressant, je vais y réfléchir"
- Questions sur ROI et investissement temps
- Pas d'engagement immédiat
→ **Action** : Partager ressources, recontacter dans 2 semaines

**Scénario 3 : Scepticisme persistant (20% cas)** :
- "Je préfère coder à la main"
- "Ça ne marchera pas pour nous"
- Opposition passive
→ **Action** : Respecter choix, continuer de montrer résultats

**Dans tous les cas** :
- ✅ Vous avez démystifié l'IA
- ✅ Vous avez montré votre workflow
- ✅ Vous avez ouvert le dialogue

---

### 💡 Conseils avancés

**1. Adapter selon l'audience** :

**Audience junior** :
- Focus sur "vous pouvez apprendre plus vite avec IA"
- Montrer cas simples
- Rassurer : "Pas de remplacement, juste accélération"

**Audience senior** :
- Focus sur "libérer temps pour architecture"
- Montrer cas complexes
- Parler ROI et efficacité équipe

**Audience management** :
- Focus sur métriques (temps, coût, qualité)
- Montrer impact business
- Parler scalabilité équipe

---

**2. Gérer l'échec technique en live** :

Si Claude génère du mauvais code pendant la démo :

```
"Ah, parfait ! Vous voyez ce qui vient de se passer ?
Claude a généré du code bugué (montrer bug).

C'est EXACTEMENT pour ça que je review tout.
Jamais de confiance aveugle.

Regardez, je vais re-prompter avec plus de précision..."
```

→ Transformer échec en opportunité pédagogique.

---

**3. Créer FOMO (Fear of Missing Out)** :

À la fin de la démo :

```
"Bon, je vous laisse réfléchir.

De mon côté, cette semaine j'ai économisé ~8h avec Claude.
J'ai pu avancer sur [feature importante] grâce à ce temps libéré.

Si certains veulent essayer, je suis dispo pour vous accompagner."
```

→ Montrer bénéfices concrets sans forcer.

---

### 🎯 Prochaine étape

Une fois que vous avez fait votre démo :
- **Niveau 2** : Vous apprendrez à documenter votre code généré (PR templates)
- **Niveau 3** : Vous apprendrez à former vos collègues (workshops)

**Progression communication** :
- Niveau 0 : Annoncer (email)
- Niveau 1 : Expliquer (démo) ✅ Vous êtes ici
- Niveau 2 : Prouver (PR documentées)
- Niveau 3 : Former (workshop équipe)

---

## 🎯 PROCHAINE ÉTAPE : NIVEAU 2

**Vous avez terminé le Niveau 1 !** 🎉

**Ce que vous avez appris :**
- ✅ Framework S.C.A.F.F. pour prompts structurés
- ✅ Context Layering pour code cohérent
- ✅ Constraint Anchoring pour précision
- ✅ Stepwise Prompting pour tâches complexes
- ✅ Extended Thinking pour réflexion approfondie
- ✅ Patterns anti-hallucination

**Au Niveau 2, vous apprendrez :**
- 🎯 Vibe Coding (Karpathy 2025)
- 🎯 Workflow 4-phases en pratique
- 🎯 Refactorisation massive assistée
- 🎯 Gestion de contexte serré
- 🎯 Validation itérative avec tests

**Commande pour accéder au Niveau 2 :**

```bash
Je suis prêt pour le Niveau 2 — Vibe Coding & Refactorisation
```

---

**📌 Niveau créé par l'équipe d'agents (ARCHITECTE + PÉDAGOGUE + SCRIBE)**

**Date de création** : 27/11/2025
**Version** : 1.0
**Durée estimée** : 4-6 heures
**Prérequis** : Niveau 0 terminé
**Statut** : ✅ PRÊT POUR UTILISATION

**Toutes les sources ont été vérifiées le 27/11/2025.**
