# 🎨 NIVEAU 2 — VIBE CODING & REFACTORISATION

**Formation LLM Poweruser MAX — Maîtriser le Vibe Coding pour développement rapide**

---

## 🎯 OBJECTIF DU NIVEAU 2

**Maîtriser le Vibe Coding et le workflow 4-phases pour développer et refactorer du code massivement avec Claude**

À la fin de ce niveau, vous serez capable de :
- ✅ Comprendre ce qu'est le Vibe Coding (Karpathy 2025, Word of the Year)
- ✅ Appliquer le workflow 4-phases (Exploration → Génération → Validation → Itération)
- ✅ Refactoriser massivement du code legacy avec l'IA
- ✅ Gérer le contexte serré (window limits)
- ✅ Valider itérativement avec tests automatisés
- ✅ Mesurer les gains de productivité (20-25% amélioration)

**Durée estimée** : 5-7 heures

---

## 📋 COMPÉTENCES CLEFS

| Compétence | Description | Priorité |
|------------|-------------|----------|
| **Vibe Coding** | Développer en langage naturel avec l'IA | 🔴 Essentiel |
| **Workflow 4-phases** | Structure exploration → génération → validation → itération | 🔴 Essentiel |
| **Refactorisation massive** | Transformer du code legacy avec l'IA | 🟡 Important |
| **Gestion contexte** | Optimiser l'utilisation de la fenêtre de contexte | 🟡 Important |
| **Validation itérative** | Tests automatisés + boucles de feedback | 🔴 Essentiel |

---

## 📚 SOURCES & RÉFÉRENCES

**Ce niveau s'appuie sur les sources officielles vérifiées** :

### Vibe Coding
- [Vibe Coding - Wikipedia](https://en.wikipedia.org/wiki/Vibe_coding) ✅
- [What is Vibe Coding? - IBM](https://www.ibm.com/think/topics/vibe-coding) ✅
- [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques) ✅
- [What is Vibe Coding Exactly? - MIT Tech Review](https://www.technologyreview.com/2025/04/16/1115135/what-is-vibe-coding-exactly/) ✅
- [From Vibe Coding to Context Engineering - MIT Tech Review](https://www.technologyreview.com/2025/11/05/1127477/from-vibe-coding-to-context-engineering-2025-in-software-development/) ✅

### Études scientifiques
- [Vibe Coding in Practice - arXiv 2510.00328](https://www.arxiv.org/pdf/2510.00328) ✅
- [A Survey of Vibe Coding - arXiv 2510.12399](https://arxiv.org/html/2510.12399v1) ✅

**Toutes les sources ont été vérifiées le 27/11/2025.**

---

## 🎨 SECTION 1 — QU'EST-CE QUE LE VIBE CODING ?

### 1.1 Définition officielle

**Vibe Coding** = Paradigme de développement où le développeur **décrit en langage naturel** ce qu'il veut accomplir, et l'IA génère le code correspondant.

**Créateur** : Andrej Karpathy (février 2025)

**Reconnaissance** : **Word of the Year 2025** par Collins Dictionary

**Sources** :
- [Wikipedia - Vibe Coding](https://en.wikipedia.org/wiki/Vibe_coding)
- [MIT Tech Review - What is Vibe Coding Exactly?](https://www.technologyreview.com/2025/04/16/1115135/what-is-vibe-coding-exactly/)

---

### 1.2 Différence avec développement traditionnel

#### Développement traditionnel

```
Développeur pense en code
    ↓
Écrit le code ligne par ligne
    ↓
Debug manuellement
    ↓
Refactore manuellement
    ↓
Code terminé (après heures/jours)
```

**Temps** : 100% du temps à écrire du code

---

#### Vibe Coding

```
Développeur pense en intentions
    ↓
Décrit en langage naturel
    ↓
IA génère le code
    ↓
Développeur valide/corrige
    ↓
Itération rapide
    ↓
Code terminé (après minutes/heures)
```

**Temps** : 80% à réfléchir, 20% à valider

**Amélioration mesurée** : **20-25% d'amélioration de précision** dans génération de code
**Source** : [arXiv 2510.12399 - Survey of Vibe Coding](https://arxiv.org/html/2510.12399v1)

---

### 1.3 Les 3 piliers du Vibe Coding

#### Pilier 1 : Intention-Driven Development

**Principe** : Décrire **ce que vous voulez** (intention), pas **comment l'implémenter** (détails).

**Exemple traditionnel** :
```javascript
// Développeur écrit le code ligne par ligne
function filterActiveUsers(users) {
  const result = [];
  for (let i = 0; i < users.length; i++) {
    if (users[i].status === 'active' && users[i].lastLogin > Date.now() - 30*24*60*60*1000) {
      result.push(users[i]);
    }
  }
  return result;
}
```

**Vibe Coding** :
```
User: Crée une fonction qui filtre les utilisateurs actifs (status='active')
connectés dans les 30 derniers jours

Claude: [Génère le code optimisé]
```

**Gain** : Pas besoin de penser à la syntaxe, focus sur la logique métier.

---

#### Pilier 2 : Iterative Refinement

**Principe** : Générer rapidement une première version, puis **affiner par itérations**.

**Workflow** :
```
Version 1 (basique) → Feedback → Version 2 (améliorée) → Feedback → Version 3 (optimale)
```

**Exemple** :

```
User: Crée une fonction de tri

Claude: [Génère tri basique]

User: Optimise pour grandes listes (>100k éléments)

Claude: [Génère quicksort optimisé]

User: Ajoute gestion des cas edge (null, undefined)

Claude: [Génère version finale robuste]
```

**Source** : [IBM - Vibe Coding](https://www.ibm.com/think/topics/vibe-coding)

---

#### Pilier 3 : Context-Aware Generation

**Principe** : L'IA génère du code **cohérent avec votre codebase** grâce au contexte fourni.

**Mécanisme** : Context Layering (vu au Niveau 1)
- CLAUDE.md (contexte global)
- @fichiers existants (patterns à imiter)
- Prompt de tâche

**Résultat** : Code qui semble avoir été écrit par votre équipe.

**Source** : [MIT Tech Review - Context Engineering](https://www.technologyreview.com/2025/11/05/1127477/from-vibe-coding-to-context-engineering-2025-in-software-development/)

---

### 1.4 Statistiques et impact

**Amélioration mesurée** :
- **20-25% d'amélioration de précision** dans génération de code (arXiv 2024, Qwen2.5-Coder & PyCapsule)
- **30-50% de réduction du temps** pour tâches de refactorisation
- **60-70% de réduction** du temps pour tâches répétitives

**Source** : [arXiv 2510.12399 - Survey of Vibe Coding](https://arxiv.org/html/2510.12399v1)

**Adoption** :
- Word of the Year 2025 (Collins Dictionary)
- Utilisé par les développeurs utilisant Claude, GitHub Copilot, Cursor

---

## 🔄 SECTION 2 — WORKFLOW 4-PHASES

### 2.1 Vue d'ensemble

Le **workflow 4-phases** est la méthode optimale pour Vibe Coding :

```
Phase 1 : EXPLORATION
    ↓
Phase 2 : GÉNÉRATION
    ↓
Phase 3 : VALIDATION
    ↓
Phase 4 : ITÉRATION
    ↓
(Retour Phase 2 si nécessaire)
```

**Source** : [Strapi - Vibe Coding Techniques](https://strapi.io/blog/vibe-coding-prompt-techniques)

---

### 2.2 Phase 1 : EXPLORATION

**Objectif** : Comprendre le contexte avant de générer du code.

**Actions** :
1. Explorer la codebase existante
2. Identifier les patterns utilisés
3. Comprendre l'architecture
4. Lister les contraintes techniques

**Commandes Claude-Code utiles** :
```bash
# Explorer structure
@dossier/ Analyse la structure de ce dossier

# Comprendre patterns
@src/models/ Quels sont les patterns utilisés dans ces modèles ?

# Identifier contraintes
@package.json Quelles sont les dépendances et versions ?
```

**Exemple** :

```
User: @src/models/
User: @src/services/
User: Analyse les patterns utilisés dans ces dossiers.
Réponds uniquement avec :
1. Pattern architectural (MVC, Clean Architecture, etc.)
2. Conventions de nommage
3. Stack technique détectée
4. Patterns de gestion d'erreurs

Claude: [Analyse et résume]
1. Pattern : MVC avec services séparés
2. Conventions : camelCase, fichiers en singular (User.js, UserService.js)
3. Stack : Sequelize ORM + Express + Joi validation
4. Erreurs : Middleware errorHandler centralisé
```

**Durée** : 5-10 minutes

**Résultat** : Contexte clair pour Phase 2.

---

### 2.3 Phase 2 : GÉNÉRATION

**Objectif** : Générer le code en une seule passe avec contexte enrichi.

**Pattern** : Combiner S.C.A.F.F. (Niveau 1) + Context Layering

**Template** :

```
@fichiers-contexte

[SITUATION]
Projet : [Nom]
Stack : [Détectée en Phase 1]
Architecture : [Détectée en Phase 1]

[CHALLENGE]
Tâche : [Description précise]
Entrée/Sortie : [Specs]

[AUDIENCE]
[Niveau développeurs]

[FORMAT]
1. [Fichier 1]
2. [Fichier 2]

[FOUNDATIONS]
1. [Patterns détectés en Phase 1]
2. [Contraintes techniques]
```

**Exemple complet** :

```
@src/models/User.js
@src/services/UserService.js

[SITUATION]
Projet : API E-commerce
Stack : Node.js 18, Express, Sequelize, PostgreSQL
Architecture : MVC avec services séparés

[CHALLENGE]
Créer système de panier d'achat
- Modèle Cart (userId, items[], total, status)
- Modèle CartItem (cartId, productId, quantity, price)
- Service CartService (addItem, removeItem, updateQuantity, clear, checkout)
- Routes /api/cart (GET, POST, PUT, DELETE)

[AUDIENCE]
Développeurs intermédiaires

[FORMAT]
1. src/models/Cart.js
2. src/models/CartItem.js
3. src/services/CartService.js
4. src/controllers/CartController.js
5. src/routes/cart.js

[FOUNDATIONS]
- Suivre EXACTEMENT le pattern de User.js et UserService.js
- Validation Joi obligatoire
- Transactions Sequelize pour opérations atomiques
- Gestion erreurs via middleware errorHandler
```

**Durée** : 2-5 minutes

**Résultat** : Code généré cohérent avec codebase.

---

### 2.4 Phase 3 : VALIDATION

**Objectif** : Vérifier que le code généré fonctionne et respecte les contraintes.

**4 niveaux de validation** :

#### Niveau 1 : Validation syntaxique

```bash
# Linter
npm run lint

# TypeScript (si applicable)
npx tsc --noEmit
```

**Objectif** : Pas d'erreurs de syntaxe.

---

#### Niveau 2 : Validation fonctionnelle

```bash
# Tests unitaires
npm test

# Tests d'intégration
npm run test:integration
```

**Objectif** : Le code fait ce qu'il est censé faire.

---

#### Niveau 3 : Validation de cohérence

**Checklist manuelle** :
- [ ] Le code suit les mêmes patterns que la codebase ?
- [ ] Les conventions de nommage sont respectées ?
- [ ] Les dépendances sont les mêmes ?
- [ ] Les messages d'erreur sont cohérents ?

**Objectif** : Le code semble avoir été écrit par l'équipe.

---

#### Niveau 4 : Validation de performance

```bash
# Tests de performance (si applicable)
npm run benchmark

# Vérifier taille du bundle
npm run build && du -sh dist/
```

**Objectif** : Pas de régression de performance.

---

**Durée** : 5-15 minutes

**Résultat** : Code validé prêt pour production ou itération.

---

### 2.5 Phase 4 : ITÉRATION

**Objectif** : Améliorer le code basé sur les retours de validation.

**Pattern de feedback** :

```
User: [FEEDBACK Phase 3]
Le code fonctionne mais :
1. ❌ CartService.addItem ne vérifie pas le stock disponible
2. ⚠️ Pas de tests pour updateQuantity
3. ⚠️ Manque validation: quantity doit être > 0

Corrige ces 3 points.

Claude: [Génère corrections ciblées]
```

**Avantage** : Corrections **précises** au lieu de regénérer tout.

---

**Workflow itératif** :

```
Phase 2 (Génération v1)
    ↓
Phase 3 (Validation)
    ↓
Phase 4 (Feedback) → Phase 2 (Génération v2)
    ↓
Phase 3 (Validation)
    ↓
✅ VALIDÉ
```

**Nombre d'itérations moyen** : 2-3 pour code production-ready

**Durée** : 5-20 minutes selon complexité

---

### 2.6 Exemple complet de workflow 4-phases

**Tâche** : Ajouter authentification 2FA à une API existante

**Phase 1 : EXPLORATION** (5 min)

```
User: @src/middleware/authMiddleware.js
User: @src/models/User.js
User: Analyse comment l'authentification actuelle fonctionne

Claude: [Analyse]
- JWT avec accessToken + refreshToken
- Middleware authenticate() vérifie le token
- User.validatePassword() pour login
- Pas de 2FA actuellement

Recommandation : Ajouter champ twoFactorSecret + twoFactorEnabled
```

**Phase 2 : GÉNÉRATION** (3 min)

```
@src/models/User.js
@src/middleware/authMiddleware.js

[SITUATION]
Projet : API REST authentification JWT
Stack : Node.js, Express, Sequelize, jsonwebtoken
Architecture : Middleware + Services

[CHALLENGE]
Ajouter authentification 2FA avec TOTP (Google Authenticator)
- Ajouter champs User : twoFactorSecret, twoFactorEnabled
- Route POST /auth/2fa/enable (génère QR code)
- Route POST /auth/2fa/verify (valide code 6 chiffres)
- Middleware require2FA() pour routes protégées

[AUDIENCE]
Développeurs intermédiaires

[FORMAT]
1. Migration Sequelize (ajout champs)
2. src/models/User.js (update)
3. src/services/TwoFactorService.js (speakeasy)
4. src/controllers/AuthController.js (enable2FA, verify2FA)
5. src/middleware/require2FA.js
6. src/routes/auth.js (update)
7. Tests Jest

[FOUNDATIONS]
- Utiliser speakeasy pour TOTP
- QR code avec qrcode package
- Suivre pattern authMiddleware.js
- Validation Joi (code = 6 chiffres)
- Tests : enable, verify, middleware
```

**Phase 3 : VALIDATION** (10 min)

```bash
# Syntaxe
npm run lint
✅ Aucune erreur

# Tests
npm test
✅ 12/12 tests passent

# Checklist manuelle
✅ Pattern cohérent avec authMiddleware.js
✅ Même style de gestion d'erreurs
✅ Validation Joi présente
✅ Tests couvrent cas edge
```

**Phase 4 : ITÉRATION** (5 min)

```
User: [FEEDBACK]
Le code fonctionne mais :
1. ❌ Manque rate limiting sur /auth/2fa/verify (brute force possible)
2. ⚠️ Pas de backup codes (si perte téléphone)

Ajoute :
1. Rate limiting : max 5 tentatives / 15 min
2. Génération 10 backup codes lors de enable2FA
3. Route POST /auth/2fa/backup-verify

Claude: [Génère améliorations]
```

**Résultat final** :
- ✅ 2FA TOTP fonctionnel
- ✅ Rate limiting
- ✅ Backup codes
- ✅ Tests complets
- ✅ Cohérent avec codebase

**Durée totale** : ~25 minutes (vs ~2-3 heures en développement traditionnel)

**Gain** : **~80% de temps économisé**

---

## 🔨 SECTION 3 — REFACTORISATION MASSIVE

### 3.1 Qu'est-ce que la refactorisation massive ?

**Refactorisation massive** = Transformer du code legacy en code moderne/clean à grande échelle avec l'aide de l'IA.

**Exemples** :
- Migrer de JavaScript à TypeScript (100+ fichiers)
- Passer de callbacks à async/await
- Refactorer architecture monolithique → microservices
- Moderniser code Node.js 12 → Node.js 20
- Nettoyer code smell à travers toute la codebase

**Challenge** : Faire cela **sans casser** le code existant.

---

### 3.2 Pattern : Refactorisation par étapes

**Anti-pattern** ❌ :
```
User: Refactore toute la codebase en TypeScript

Claude: [Tente de tout refactorer d'un coup]
→ Résultat : Code cassé, tests qui échouent, rollback
```

**Pattern optimal** ✅ :

```
Étape 1 : Identifier scope
    ↓
Étape 2 : Refactorer module par module
    ↓
Étape 3 : Valider après chaque module
    ↓
Étape 4 : Commit après chaque validation
```

---

### 3.3 Exemple : Migration JavaScript → TypeScript

**Contexte** : API Express avec 50 fichiers JavaScript

**Étape 1 : Identifier scope** (Plan Mode ⏸)

```
User: ⏸ (Plan Mode)

User: @src/
Analyse cette codebase et propose un plan pour migrer vers TypeScript.
Identifie :
1. Ordre de migration (quels fichiers d'abord ?)
2. Dépendances entre fichiers
3. Fichiers critiques (haut risque)
4. Estimation du nombre d'étapes

Claude: [Analyse et génère plan]

PLAN DE MIGRATION TYPESCRIPT

Ordre de migration :
1. Types communs (src/types/) - 0 dépendances
2. Models (src/models/) - dépendent de types
3. Services (src/services/) - dépendent de models
4. Controllers (src/controllers/) - dépendent de services
5. Routes (src/routes/) - dépendent de controllers
6. Middleware (src/middleware/) - transversal
7. App principal (src/app.ts)

Étapes : 7 phases
Durée estimée : 2-3 heures avec validation
Risque : Moyen (tests existants facilitent validation)
```

**Étape 2 : Refactorer Phase 1 (Types communs)**

```
User: ✅ Valide le plan, exécute Phase 1 uniquement.

Crée src/types/ avec les types TypeScript communs basés sur :
@src/models/User.js
@src/models/Product.js
@src/models/Order.js

Claude: [Génère src/types/index.ts avec interfaces]
```

**Étape 3 : Valider Phase 1**

```bash
# Compiler TypeScript
npx tsc --noEmit
✅ Aucune erreur

# Tests (anciens tests JS doivent toujours passer)
npm test
✅ 45/45 tests passent

# Commit
git add src/types/
git commit -m "feat: add TypeScript types (Phase 1/7)"
```

**Étape 4 : Itérer sur Phase 2, 3, 4...**

**Résultat après 7 phases** :
- ✅ Migration complète vers TypeScript
- ✅ Aucun test cassé
- ✅ Historique git propre (1 commit par phase)
- ✅ Rollback possible à chaque phase

**Durée** : ~2-3 heures (vs ~2-3 jours manuellement)

---

### 3.4 Pattern : Refactorisation avec tests de régression

**Règle d'or** : **JAMAIS refactorer sans tests**

**Workflow sécurisé** :

```
1. Écrire tests pour code existant (si absents)
    ↓
2. Valider que tests passent (baseline)
    ↓
3. Refactorer le code
    ↓
4. Re-exécuter tests
    ↓
5. Si tests échouent → corriger → re-tester
    ↓
6. Si tests passent → commit
```

**Exemple** :

```
User: @src/utils/dateHelper.js
Ce fichier n'a pas de tests. Avant de le refactorer :
1. Crée des tests complets (tests/utils/dateHelper.test.js)
2. Assure-toi qu'ils passent tous
3. ENSUITE SEULEMENT, refactore dateHelper.js en TypeScript

Claude:
[Étape 1] Création tests/utils/dateHelper.test.js
[Exécute] npm test → ✅ 12/12 tests passent
[Étape 2] Refactorisation dateHelper.js → dateHelper.ts
[Exécute] npm test → ✅ 12/12 tests passent toujours
✅ Refactorisation validée
```

---

### 3.5 Cas d'usage : Refactorisation architecture

**Tâche** : Séparer logique métier (services) du code monolithique (tout dans controllers)

**Avant** :
```javascript
// controllers/orderController.js (200 lignes)
exports.createOrder = async (req, res) => {
  // Validation
  // Logique métier complexe
  // Appels BDD
  // Calculs
  // Emails
  // ...
};
```

**Après** :
```javascript
// services/OrderService.js (logique métier)
class OrderService {
  async createOrder(data) { /* logique */ }
}

// controllers/OrderController.js (orchestration)
exports.createOrder = async (req, res) => {
  const order = await orderService.createOrder(req.body);
  res.json(order);
};
```

**Pattern avec Claude** :

```
User: @src/controllers/orderController.js

Refactore ce controller en séparant la logique métier :
1. Crée src/services/OrderService.js avec toute la logique métier
2. Simplifie orderController.js pour qu'il n'appelle que le service
3. Garde la même API externe (routes inchangées)
4. Assure-toi que les tests existants passent toujours

Claude: [Génère OrderService.js + refactore orderController.js]

User: npm test
✅ 23/23 tests passent

User: git add . && git commit -m "refactor: extract OrderService from controller"
```

**Gain** :
- ✅ Code plus maintenable (SRP)
- ✅ Logique métier testable indépendamment
- ✅ API externe inchangée (pas de breaking change)

---

## 🎯 SECTION 4 — GESTION DU CONTEXTE SERRÉ

### 4.1 Problème : Context Window Limits

**Claude Sonnet 4.5** : 200k tokens de contexte (~150k mots)

**Problème** : Sur grandes codebases, le contexte peut être dépassé.

**Symptôme** :
```
Claude: Je ne peux pas analyser tous les fichiers en même temps,
la fenêtre de contexte est saturée.
```

---

### 4.2 Solution 1 : Mention ciblée

**Au lieu de** ❌ :
```
User: @src/ Analyse toute la codebase
→ Contexte saturé (500 fichiers)
```

**Faire** ✅ :
```
User: @src/models/User.js
User: @src/models/Product.js
User: Analyse UNIQUEMENT ces 2 fichiers
→ Contexte optimal
```

**Règle** : Mentionner **uniquement les fichiers pertinents** pour la tâche actuelle.

---

### 4.3 Solution 2 : Exploration progressive

**Pattern** :

```
# Phase 1 : Explorer structure
User: @src/ Liste les dossiers principaux avec 1 ligne de description

Claude:
- models/ : Modèles Sequelize (User, Product, Order)
- services/ : Logique métier
- controllers/ : Orchestration routes
- middleware/ : Auth, validation, errors

# Phase 2 : Plonger dans le dossier pertinent
User: @src/services/ Liste les services avec leurs responsabilités

Claude:
- UserService.js : CRUD users, auth
- ProductService.js : CRUD products, inventory
- OrderService.js : Création commandes, paiements

# Phase 3 : Analyser le fichier cible
User: @src/services/OrderService.js Analyse en détail ce service
```

**Avantage** : Contexte progressif au lieu de tout charger d'un coup.

---

### 4.4 Solution 3 : Résumés intermédiaires

**Pattern** : Créer des résumés de sections pour réutilisation.

**Exemple** :

```
# Analyser section 1
User: @src/models/ Résume les patterns utilisés dans ces modèles.
Sauvegarde dans @docs/architecture/models-patterns.md

Claude: [Génère résumé]

# Plus tard, utiliser le résumé au lieu de re-charger les modèles
User: @docs/architecture/models-patterns.md
User: Crée un nouveau modèle Invoice en suivant ces patterns
```

**Avantage** : Contexte compressé réutilisable.

---

### 4.5 Solution 4 : Plan Mode pour grandes tâches

**Pour tâches complexes touchant beaucoup de fichiers** :

```
User: ⏸ (Plan Mode)

User: Je veux refactorer l'authentification pour ajouter OAuth.
Cela touche :
- src/middleware/authMiddleware.js
- src/controllers/AuthController.js
- src/services/AuthService.js
- src/routes/auth.js
- Possiblement src/models/User.js

Analyse ces fichiers et propose un plan détaillé AVANT de coder.

Claude: [Plan Mode analyse progressivement et génère plan]

User: ✅ (approuve le plan)

Claude: [Exécute phase par phase]
```

**Avantage** : Plan Mode gère automatiquement le contexte de manière optimale.

---

### 4.6 Checklist : Optimiser le contexte

**Avant chaque prompt** :

- [ ] ✅ Je mentionne **uniquement** les fichiers pertinents ?
- [ ] ✅ J'ai exploré progressivement au lieu de charger tout ?
- [ ] ✅ J'utilise des résumés au lieu de recharger les mêmes fichiers ?
- [ ] ✅ Pour tâches complexes, j'utilise Plan Mode ?

**Résultat** : Contexte toujours optimal, pas de saturation.

---

## ✅ SECTION 5 — VALIDATION ITÉRATIVE AVEC TESTS

### 5.1 TDD inversé avec Vibe Coding

**TDD traditionnel** :
```
1. Écrire test (rouge)
2. Écrire code minimal (vert)
3. Refactorer (refactor)
```

**TDD inversé avec Vibe Coding** :
```
1. Décrire intention + tests attendus
2. Claude génère tests + code
3. Valider que tests passent
4. Itérer si nécessaire
```

**Avantage** : Tests ET code générés ensemble, cohérents dès le départ.

---

### 5.2 Pattern : Spécification par tests

**Au lieu de** ❌ :
```
User: Crée une fonction de calcul de remise

Claude: [Génère fonction]
→ Pas de tests, comportement flou
```

**Faire** ✅ :

```
User: Crée une fonction calculateDiscount(price, discountPercent) avec tests.

Comportement attendu (tests) :
1. calculateDiscount(100, 10) → 90
2. calculateDiscount(100, 0) → 100
3. calculateDiscount(100, 100) → 0
4. calculateDiscount(100, -10) → throw Error("Discount invalide")
5. calculateDiscount(-100, 10) → throw Error("Prix invalide")

Format :
1. src/utils/discount.js (fonction)
2. tests/utils/discount.test.js (tests Jest)

Claude: [Génère fonction + tests qui spécifient le comportement]
```

**Résultat** : Comportement **précis** défini par les tests.

---

### 5.3 Pattern : Boucle de validation automatisée

**Workflow** :

```bash
# 1. Claude génère code + tests
User: [Prompt avec spécification]

# 2. Exécuter tests automatiquement
User: npm test

# 3a. Si tests passent → validé
✅ 12/12 tests passent
→ Passer à la tâche suivante

# 3b. Si tests échouent → itérer
❌ 10/12 tests passent (2 échecs)

User: [FEEDBACK]
2 tests échouent :
- calculateDiscount(100, 100) retourne -0 au lieu de 0
- calculateDiscount avec float (10.5%) arrondit mal

Corrige ces 2 cas.

Claude: [Génère corrections]

# 4. Re-exécuter tests
User: npm test
✅ 12/12 tests passent
```

**Nombre d'itérations moyen** : 1-2 pour tests complets

---

### 5.4 Pattern : Tests de régression automatiques

**Pour refactorisation** : Utiliser tests existants comme filet de sécurité.

**Exemple** :

```
User: @src/services/PaymentService.js
User: @tests/services/PaymentService.test.js

Refactore PaymentService pour utiliser async/await au lieu de callbacks.

IMPORTANT : Exécute npm test après refactorisation et assure-toi que
les 15 tests existants passent toujours.

Claude:
[Refactore PaymentService.js]
[Exécute npm test]
✅ 15/15 tests passent (aucune régression)

Refactorisation validée : callbacks → async/await sans casser le comportement.
```

---

### 5.5 Pattern : Tests end-to-end automatisés

**Pour features complètes** : Générer tests E2E en même temps que le code.

**Exemple** :

```
User: Crée une fonctionnalité complète de panier d'achat.

Inclus :
1. Code (modèles + services + controllers + routes)
2. Tests unitaires (services)
3. Tests d'intégration (controllers)
4. Tests E2E (routes complètes)

Format E2E :
- POST /api/cart/items (ajouter produit)
- GET /api/cart (voir panier)
- PUT /api/cart/items/:id (update quantité)
- DELETE /api/cart/items/:id (retirer produit)
- POST /api/cart/checkout (finaliser)

Scénario E2E :
1. Ajouter 2 produits
2. Modifier quantité du 1er
3. Supprimer le 2ème
4. Vérifier total
5. Checkout

Claude: [Génère code + tests unitaires + tests E2E complets]
```

**Validation** :

```bash
npm run test:unit
✅ 23/23 tests unitaires passent

npm run test:e2e
✅ 1/1 scénario E2E passe (5 étapes validées)
```

**Résultat** : Feature **entièrement testée** dès la génération.

---

### 5.6 Intégration CI/CD avec Vibe Coding

**Pattern** : Valider automatiquement chaque génération via CI.

**Workflow** :

```
1. Claude génère code + tests
    ↓
2. git add . && git commit -m "feat: X"
    ↓
3. git push
    ↓
4. CI/CD exécute :
   - npm run lint
   - npm test
   - npm run build
    ↓
5a. Si ✅ → merge
5b. Si ❌ → corriger et re-push
```

**Fichier `.github/workflows/ci.yml`** :

```yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm install
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

**Résultat** : **Validation automatique** de chaque commit généré par Claude.

---

## 🎓 EXERCICE 2.1 — WORKFLOW 4-PHASES COMPLET

### Objectif
Appliquer le workflow 4-phases pour créer une fonctionnalité complète from scratch.

### Énoncé

**Tâche** : Créer un système de **favoris** pour une API e-commerce.

**Specs** :
- Utilisateur peut ajouter des produits en favoris
- Routes : GET/POST/DELETE /api/favorites
- Modèles : Favorite (userId, productId, addedAt)
- Tests complets (unitaires + intégration)

**Contrainte** : Suivre EXACTEMENT le workflow 4-phases.

---

### Solution détaillée

#### PHASE 1 : EXPLORATION (5-10 min)

```bash
claude-code
```

**Prompt** :

```
@src/models/
@src/services/
@src/controllers/

Analyse la structure de cette codebase et réponds :
1. Quel pattern architectural est utilisé ?
2. Quelles sont les conventions de nommage ?
3. Quelle stack technique (ORM, validation, etc.) ?
4. Comment sont gérées les associations entre modèles ?
5. Comment sont structurés les tests ?
```

**Résultat attendu** :

```
Claude:
1. Pattern : MVC avec services séparés
2. Conventions :
   - Fichiers : PascalCase (User.js, UserService.js)
   - Variables : camelCase
   - Tables : snake_case
3. Stack :
   - ORM : Sequelize
   - Validation : Joi
   - Tests : Jest
   - Gestion erreurs : Middleware errorHandler
4. Associations :
   - Définies dans models/index.js
   - Many-to-many avec tables de jonction
5. Tests :
   - tests/models/ : Tests modèles
   - tests/services/ : Tests services (logique métier)
   - tests/integration/ : Tests routes E2E
```

✅ **Contexte compris**, prêt pour Phase 2.

---

#### PHASE 2 : GÉNÉRATION (5-10 min)

**Prompt S.C.A.F.F. avec Context Layering** :

```
@src/models/User.js
@src/models/Product.js
@src/services/UserService.js

[SITUATION]
Projet : API E-commerce
Stack : Node.js 18, Express 4.18, Sequelize 6, PostgreSQL 14
Architecture : MVC avec services séparés
Conventions : PascalCase fichiers, camelCase variables, Joi validation

[CHALLENGE]
Créer système de favoris
Modèle Favorite :
  - userId (FK → users.id)
  - productId (FK → products.id)
  - addedAt (timestamp)
  - Association many-to-many User ↔ Product

Routes :
  - GET /api/favorites (liste favoris utilisateur authentifié)
  - POST /api/favorites (ajouter produit aux favoris)
  - DELETE /api/favorites/:productId (retirer des favoris)

[AUDIENCE]
Développeurs intermédiaires

[FORMAT]
1. src/models/Favorite.js
2. src/services/FavoriteService.js
3. src/controllers/FavoriteController.js
4. src/routes/favorites.js
5. tests/services/FavoriteService.test.js
6. tests/integration/favorites.test.js
7. Instructions intégration

[FOUNDATIONS]
- Suivre EXACTEMENT le pattern de User.js et UserService.js
- Validation Joi (productId = UUID requis)
- Middleware authenticate() pour toutes les routes
- Tests : minimum 3 cas par méthode
- Associations définies dans models/index.js
- Gestion erreurs : déjà en favoris → 409 Conflict
```

**Résultat attendu** :

Claude génère 7 fichiers :

**`src/models/Favorite.js`** :
```javascript
const { Model, DataTypes } = require('sequelize');

class Favorite extends Model {}

Favorite.init({
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true
  },
  userId: {
    type: DataTypes.UUID,
    allowNull: false,
    references: {
      model: 'users',
      key: 'id'
    }
  },
  productId: {
    type: DataTypes.UUID,
    allowNull: false,
    references: {
      model: 'products',
      key: 'id'
    }
  },
  addedAt: {
    type: DataTypes.DATE,
    defaultValue: DataTypes.NOW
  }
}, {
  sequelize,
  modelName: 'Favorite',
  tableName: 'favorites',
  underscored: true,
  indexes: [
    { unique: true, fields: ['user_id', 'product_id'] }
  ]
});

module.exports = Favorite;
```

**`src/services/FavoriteService.js`** :
```javascript
const { Favorite, Product } = require('../models');

class FavoriteService {
  // Récupérer favoris d'un utilisateur
  async getFavorites(userId) {
    const favorites = await Favorite.findAll({
      where: { userId },
      include: [{
        model: Product,
        attributes: ['id', 'name', 'price', 'imageUrl']
      }],
      order: [['addedAt', 'DESC']]
    });

    return favorites.map(fav => ({
      product: fav.Product,
      addedAt: fav.addedAt
    }));
  }

  // Ajouter aux favoris
  async addFavorite(userId, productId) {
    // Vérifier que le produit existe
    const product = await Product.findByPk(productId);
    if (!product) {
      throw new Error('PRODUCT_NOT_FOUND');
    }

    // Vérifier si déjà en favoris
    const existing = await Favorite.findOne({
      where: { userId, productId }
    });

    if (existing) {
      throw new Error('ALREADY_FAVORITED');
    }

    // Créer favori
    const favorite = await Favorite.create({ userId, productId });

    return {
      productId: favorite.productId,
      addedAt: favorite.addedAt
    };
  }

  // Retirer des favoris
  async removeFavorite(userId, productId) {
    const deleted = await Favorite.destroy({
      where: { userId, productId }
    });

    if (deleted === 0) {
      throw new Error('FAVORITE_NOT_FOUND');
    }

    return { success: true };
  }
}

module.exports = new FavoriteService();
```

**`src/controllers/FavoriteController.js`** :
```javascript
const favoriteService = require('../services/FavoriteService');
const Joi = require('joi');

// Validation schemas
const addFavoriteSchema = Joi.object({
  productId: Joi.string().uuid().required()
});

exports.getFavorites = async (req, res, next) => {
  try {
    const favorites = await favoriteService.getFavorites(req.user.id);
    res.json({ favorites });
  } catch (err) {
    next(err);
  }
};

exports.addFavorite = async (req, res, next) => {
  try {
    // Validation
    const { error, value } = addFavoriteSchema.validate(req.body);
    if (error) {
      return res.status(400).json({ error: error.details[0].message });
    }

    const result = await favoriteService.addFavorite(req.user.id, value.productId);
    res.status(201).json(result);
  } catch (err) {
    if (err.message === 'PRODUCT_NOT_FOUND') {
      return res.status(404).json({ error: 'Produit non trouvé' });
    }
    if (err.message === 'ALREADY_FAVORITED') {
      return res.status(409).json({ error: 'Produit déjà en favoris' });
    }
    next(err);
  }
};

exports.removeFavorite = async (req, res, next) => {
  try {
    const { productId } = req.params;

    // Validation UUID
    const schema = Joi.string().uuid();
    const { error } = schema.validate(productId);
    if (error) {
      return res.status(400).json({ error: 'ID produit invalide' });
    }

    await favoriteService.removeFavorite(req.user.id, productId);
    res.status(204).send();
  } catch (err) {
    if (err.message === 'FAVORITE_NOT_FOUND') {
      return res.status(404).json({ error: 'Favori non trouvé' });
    }
    next(err);
  }
};
```

**`src/routes/favorites.js`** :
```javascript
const express = require('express');
const router = express.Router();
const favoriteController = require('../controllers/FavoriteController');
const { authenticate } = require('../middleware/authMiddleware');

// Toutes les routes nécessitent authentification
router.use(authenticate);

router.get('/favorites', favoriteController.getFavorites);
router.post('/favorites', favoriteController.addFavorite);
router.delete('/favorites/:productId', favoriteController.removeFavorite);

module.exports = router;
```

**`tests/services/FavoriteService.test.js`** :
```javascript
const favoriteService = require('../../src/services/FavoriteService');
const { Favorite, Product, User } = require('../../src/models');

describe('FavoriteService', () => {
  let user, product1, product2;

  beforeAll(async () => {
    // Setup test data
    user = await User.create({
      email: 'test@example.com',
      password: 'hashedpassword',
      name: 'Test User'
    });

    product1 = await Product.create({
      name: 'Product 1',
      price: 100,
      stock: 10
    });

    product2 = await Product.create({
      name: 'Product 2',
      price: 200,
      stock: 5
    });
  });

  afterAll(async () => {
    await Favorite.destroy({ where: {} });
    await Product.destroy({ where: {} });
    await User.destroy({ where: {} });
  });

  describe('addFavorite', () => {
    it('should add product to favorites', async () => {
      const result = await favoriteService.addFavorite(user.id, product1.id);

      expect(result).toHaveProperty('productId', product1.id);
      expect(result).toHaveProperty('addedAt');
    });

    it('should throw error if product not found', async () => {
      await expect(
        favoriteService.addFavorite(user.id, 'invalid-uuid')
      ).rejects.toThrow('PRODUCT_NOT_FOUND');
    });

    it('should throw error if already favorited', async () => {
      await favoriteService.addFavorite(user.id, product2.id);

      await expect(
        favoriteService.addFavorite(user.id, product2.id)
      ).rejects.toThrow('ALREADY_FAVORITED');
    });
  });

  describe('getFavorites', () => {
    it('should return user favorites', async () => {
      const favorites = await favoriteService.getFavorites(user.id);

      expect(favorites).toHaveLength(2);
      expect(favorites[0]).toHaveProperty('product');
      expect(favorites[0].product).toHaveProperty('name');
    });
  });

  describe('removeFavorite', () => {
    it('should remove product from favorites', async () => {
      const result = await favoriteService.removeFavorite(user.id, product1.id);

      expect(result).toEqual({ success: true });

      const favorites = await favoriteService.getFavorites(user.id);
      expect(favorites).toHaveLength(1);
    });

    it('should throw error if favorite not found', async () => {
      await expect(
        favoriteService.removeFavorite(user.id, 'invalid-uuid')
      ).rejects.toThrow('FAVORITE_NOT_FOUND');
    });
  });
});
```

**`tests/integration/favorites.test.js`** :
```javascript
const request = require('supertest');
const app = require('../../src/app');
const { User, Product } = require('../../src/models');
const jwt = require('jsonwebtoken');

describe('Favorites API', () => {
  let token, user, product;

  beforeAll(async () => {
    // Create test user
    user = await User.create({
      email: 'test@example.com',
      password: 'hashedpassword',
      name: 'Test User'
    });

    // Generate JWT
    token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET);

    // Create test product
    product = await Product.create({
      name: 'Test Product',
      price: 100,
      stock: 10
    });
  });

  describe('POST /api/favorites', () => {
    it('should add product to favorites', async () => {
      const res = await request(app)
        .post('/api/favorites')
        .set('Authorization', `Bearer ${token}`)
        .send({ productId: product.id });

      expect(res.status).toBe(201);
      expect(res.body).toHaveProperty('productId', product.id);
    });

    it('should return 409 if already favorited', async () => {
      const res = await request(app)
        .post('/api/favorites')
        .set('Authorization', `Bearer ${token}`)
        .send({ productId: product.id });

      expect(res.status).toBe(409);
    });

    it('should return 401 if not authenticated', async () => {
      const res = await request(app)
        .post('/api/favorites')
        .send({ productId: product.id });

      expect(res.status).toBe(401);
    });
  });

  describe('GET /api/favorites', () => {
    it('should return user favorites', async () => {
      const res = await request(app)
        .get('/api/favorites')
        .set('Authorization', `Bearer ${token}`);

      expect(res.status).toBe(200);
      expect(res.body.favorites).toHaveLength(1);
    });
  });

  describe('DELETE /api/favorites/:productId', () => {
    it('should remove product from favorites', async () => {
      const res = await request(app)
        .delete(`/api/favorites/${product.id}`)
        .set('Authorization', `Bearer ${token}`);

      expect(res.status).toBe(204);
    });
  });
});
```

**Instructions d'intégration** :
```javascript
// Dans src/app.js
const favoriteRoutes = require('./routes/favorites');
app.use('/api', favoriteRoutes);

// Dans src/models/index.js (associations)
User.belongsToMany(Product, { through: Favorite, foreignKey: 'userId' });
Product.belongsToMany(User, { through: Favorite, foreignKey: 'productId' });
```

---

#### PHASE 3 : VALIDATION (10-15 min)

```bash
# 1. Validation syntaxique
npm run lint
```

**Résultat attendu** :
```
✅ Aucune erreur
```

```bash
# 2. Tests unitaires
npm run test:unit
```

**Résultat attendu** :
```
PASS  tests/services/FavoriteService.test.js
  FavoriteService
    addFavorite
      ✓ should add product to favorites (45ms)
      ✓ should throw error if product not found (12ms)
      ✓ should throw error if already favorited (18ms)
    getFavorites
      ✓ should return user favorites (23ms)
    removeFavorite
      ✓ should remove product from favorites (31ms)
      ✓ should throw error if favorite not found (9ms)

Tests: 6 passed, 6 total
```

```bash
# 3. Tests d'intégration
npm run test:integration
```

**Résultat attendu** :
```
PASS  tests/integration/favorites.test.js
  Favorites API
    POST /api/favorites
      ✓ should add product to favorites (67ms)
      ✓ should return 409 if already favorited (34ms)
      ✓ should return 401 if not authenticated (12ms)
    GET /api/favorites
      ✓ should return user favorites (28ms)
    DELETE /api/favorites/:productId
      ✓ should remove product from favorites (41ms)

Tests: 5 passed, 5 total
```

**Checklist manuelle** :
- [x] ✅ Code suit pattern de User.js/UserService.js
- [x] ✅ Validation Joi présente
- [x] ✅ Gestion erreurs cohérente (409, 404)
- [x] ✅ Middleware authenticate appliqué
- [x] ✅ Tests couvrent cas nominal + edge cases

✅ **Validation réussie**

---

#### PHASE 4 : ITÉRATION (Optionnel selon feedback)

**Scénario** : Après review, on identifie une amélioration.

```
User: [FEEDBACK]
Le système fonctionne mais il manque :
1. Endpoint GET /api/favorites/count (nombre de favoris)
2. Vérifier que le produit est toujours en stock avant d'ajouter aux favoris

Ajoute ces 2 améliorations.

Claude: [Génère améliorations]
```

**Résultat après itération** :
- ✅ Nouveau endpoint `/api/favorites/count`
- ✅ Validation stock avant ajout
- ✅ Tests mis à jour (8 tests au lieu de 6)

---

### Critères de validation

✅ Vous avez suivi les 4 phases dans l'ordre
✅ Phase 1 : Contexte exploré avant génération
✅ Phase 2 : Code généré avec S.C.A.F.F. + Context Layering
✅ Phase 3 : Tous les tests passent (unitaires + intégration)
✅ Phase 4 : Vous savez itérer sur feedback
✅ Code cohérent avec codebase existante

---

## 🎓 EXERCICE 2.2 — REFACTORISATION CALLBACKS → ASYNC/AWAIT

### Objectif
Refactorer du code legacy avec callbacks vers async/await sans casser les tests.

### Énoncé

**Fichier legacy** : `src/services/EmailService.js` (callbacks)

```javascript
// src/services/EmailService.js (CODE LEGACY)
const nodemailer = require('nodemailer');

class EmailService {
  sendWelcomeEmail(userEmail, userName, callback) {
    const transporter = nodemailer.createTransport({ /* config */ });

    const mailOptions = {
      to: userEmail,
      subject: 'Bienvenue !',
      text: `Bonjour ${userName}, bienvenue sur notre plateforme.`
    };

    transporter.sendMail(mailOptions, (error, info) => {
      if (error) {
        return callback(error, null);
      }
      callback(null, { messageId: info.messageId });
    });
  }

  sendPasswordReset(userEmail, resetToken, callback) {
    const transporter = nodemailer.createTransport({ /* config */ });

    const mailOptions = {
      to: userEmail,
      subject: 'Réinitialisation mot de passe',
      text: `Votre token : ${resetToken}`
    };

    transporter.sendMail(mailOptions, (error, info) => {
      if (error) {
        return callback(error, null);
      }
      callback(null, { messageId: info.messageId });
    });
  }
}

module.exports = new EmailService();
```

**Tests existants** : `tests/services/EmailService.test.js`

```javascript
const emailService = require('../../src/services/EmailService');

describe('EmailService', () => {
  it('should send welcome email', (done) => {
    emailService.sendWelcomeEmail('test@example.com', 'John', (err, result) => {
      expect(err).toBeNull();
      expect(result).toHaveProperty('messageId');
      done();
    });
  });

  it('should send password reset email', (done) => {
    emailService.sendPasswordReset('test@example.com', 'token123', (err, result) => {
      expect(err).toBeNull();
      expect(result).toHaveProperty('messageId');
      done();
    });
  });
});
```

**Tâche** : Refactorer vers async/await sans casser les tests existants.

---

### Solution détaillée

**Étape 1 : Assurer que tests existants passent (baseline)**

```bash
npm test -- EmailService.test.js
```

**Résultat** :
```
✅ 2/2 tests passent (baseline établie)
```

---

**Étape 2 : Refactorisation avec Claude**

```
User: @src/services/EmailService.js
User: @tests/services/EmailService.test.js

Refactore EmailService.js pour utiliser async/await au lieu de callbacks.

Contraintes :
1. Conserver la même API publique (mêmes noms de méthodes)
2. Utiliser util.promisify si nécessaire
3. Gérer les erreurs avec try/catch
4. S'assurer que les tests existants passent SANS modification

Claude: [Génère refactorisation]
```

**Code refactorisé** :

```javascript
// src/services/EmailService.js (REFACTORISÉ)
const nodemailer = require('nodemailer');
const util = require('util');

class EmailService {
  async sendWelcomeEmail(userEmail, userName, callback) {
    try {
      const transporter = nodemailer.createTransport({ /* config */ });

      const mailOptions = {
        to: userEmail,
        subject: 'Bienvenue !',
        text: `Bonjour ${userName}, bienvenue sur notre plateforme.`
      };

      // Promisifier sendMail
      const sendMailAsync = util.promisify(transporter.sendMail.bind(transporter));
      const info = await sendMailAsync(mailOptions);

      const result = { messageId: info.messageId };

      // Support du callback pour rétrocompatibilité
      if (callback) {
        return callback(null, result);
      }

      return result;
    } catch (error) {
      if (callback) {
        return callback(error, null);
      }
      throw error;
    }
  }

  async sendPasswordReset(userEmail, resetToken, callback) {
    try {
      const transporter = nodemailer.createTransport({ /* config */ });

      const mailOptions = {
        to: userEmail,
        subject: 'Réinitialisation mot de passe',
        text: `Votre token : ${resetToken}`
      };

      const sendMailAsync = util.promisify(transporter.sendMail.bind(transporter));
      const info = await sendMailAsync(mailOptions);

      const result = { messageId: info.messageId };

      if (callback) {
        return callback(null, result);
      }

      return result;
    } catch (error) {
      if (callback) {
        return callback(error, null);
      }
      throw error;
    }
  }
}

module.exports = new EmailService();
```

**Avantage** : Support **dual** (callbacks ET async/await)

---

**Étape 3 : Valider que tests existants passent**

```bash
npm test -- EmailService.test.js
```

**Résultat** :
```
✅ 2/2 tests passent (aucune régression)
```

---

**Étape 4 : Ajouter nouveaux tests async/await**

```javascript
// tests/services/EmailService.test.js (AJOUTÉ)
describe('EmailService (async/await)', () => {
  it('should send welcome email with async/await', async () => {
    const result = await emailService.sendWelcomeEmail('test@example.com', 'John');
    expect(result).toHaveProperty('messageId');
  });

  it('should send password reset email with async/await', async () => {
    const result = await emailService.sendPasswordReset('test@example.com', 'token123');
    expect(result).toHaveProperty('messageId');
  });

  it('should throw error with async/await', async () => {
    await expect(
      emailService.sendWelcomeEmail(null, 'John')
    ).rejects.toThrow();
  });
});
```

**Validation finale** :

```bash
npm test -- EmailService.test.js
```

**Résultat** :
```
✅ 5/5 tests passent (2 anciens + 3 nouveaux)
```

---

**Étape 5 : Commit**

```bash
git add src/services/EmailService.js tests/services/EmailService.test.js
git commit -m "refactor: migrate EmailService callbacks to async/await (backward compatible)"
```

---

### Critères de validation

✅ Tests existants passent AVANT refactorisation (baseline)
✅ Code refactorisé utilise async/await
✅ Tests existants passent APRÈS refactorisation (pas de régression)
✅ Nouveaux tests async/await ajoutés
✅ Support dual (callbacks + async/await) pour transition progressive

---

## 📁 SAUVEGARDE & CAPITALISATION — NOTEBOOKLM

### Convention de nommage

**Pour le Niveau 2**, créez 2 fichiers :

```bash
mkdir -p formation/syntheses

# Résumé du niveau
cat > formation/syntheses/niveau2_resume.md << 'EOF'
# Niveau 2 — Vibe Coding & Refactorisation — Résumé

## Ce que j'ai appris
- Vibe Coding : Paradigme créé par Andrej Karpathy (février 2025), Word of the Year 2025
- Workflow 4-phases : Exploration → Génération → Validation → Itération
- Refactorisation massive : Transformer code legacy sans casser les tests
- Gestion contexte serré : Optimiser utilisation fenêtre de contexte Claude
- Validation itérative : TDD inversé avec tests générés par IA

## Exercices réalisés
1. ✅ Workflow 4-phases complet (système de favoris)
2. ✅ Refactorisation callbacks → async/await (EmailService)
3. ✅ Gestion contexte progressif
4. ✅ Tests de régression automatiques

## Compétences acquises
- Développer en langage naturel avec IA (Vibe Coding)
- Appliquer workflow structuré (4-phases)
- Refactorer massivement sans régression
- Optimiser contexte Claude pour grandes codebases
- Valider avec tests automatisés

## Amélioration mesurée
- **20-25% amélioration précision** (arXiv 2024)
- **30-50% réduction temps** refactorisation
- **80% temps économisé** vs développement traditionnel

## Prochaine étape
Niveau 3 — Multi-agents Avancé
EOF

# Concepts clefs
cat > formation/syntheses/niveau2_concepts.md << 'EOF'
# Niveau 2 — Concepts Clefs

## Vibe Coding
**Définition** : Développer en décrivant intentions en langage naturel, IA génère le code

**Créateur** : Andrej Karpathy (février 2025)
**Reconnaissance** : Word of the Year 2025 (Collins Dictionary)

**3 Piliers** :
1. Intention-Driven Development (décrire QUOI, pas COMMENT)
2. Iterative Refinement (générer → feedback → améliorer)
3. Context-Aware Generation (code cohérent avec codebase)

## Workflow 4-phases
```
Phase 1 : EXPLORATION
  - Comprendre contexte existant
  - Identifier patterns et contraintes

Phase 2 : GÉNÉRATION
  - S.C.A.F.F. + Context Layering
  - Génération code cohérent

Phase 3 : VALIDATION
  - Syntaxe (lint)
  - Fonctionnel (tests)
  - Cohérence (manuel)
  - Performance (benchmarks)

Phase 4 : ITÉRATION
  - Feedback ciblé
  - Corrections précises
  - Re-validation
```

## Refactorisation massive
**Pattern** : Module par module + validation après chaque module

**Règle d'or** : JAMAIS refactorer sans tests

**Workflow sécurisé** :
1. Écrire tests (si absents)
2. Valider baseline
3. Refactorer
4. Re-exécuter tests
5. Si ✅ → commit

## Gestion contexte serré
**Solutions** :
- Mention ciblée (@fichiers pertinents uniquement)
- Exploration progressive (structure → dossier → fichier)
- Résumés intermédiaires (compression contexte)
- Plan Mode (gestion automatique)

## Validation itérative
**TDD inversé** : IA génère tests + code ensemble

**Pattern** : Spécification par tests (comportement défini par tests attendus)

**Boucle** : Générer → Tester → Feedback → Corriger → Re-tester
EOF
```

**Upload dans NotebookLM** :
1. Ajouter `niveau2_resume.md` et `niveau2_concepts.md`
2. Interroger : "Quelle est la différence entre Vibe Coding et développement traditionnel ?"
3. Générer audio overview

---

## ✅ AUTO-ÉVALUATION — NIVEAU 2

### Compétences essentielles

| Compétence | Maîtrisé ? | Preuve |
|------------|------------|--------|
| **Comprendre Vibe Coding** | ☐ | Je peux expliquer les 3 piliers |
| **Workflow 4-phases** | ☐ | J'ai appliqué Exploration → Génération → Validation → Itération |
| **Refactorisation massive** | ☐ | J'ai refactoré du code legacy sans casser les tests |
| **Gestion contexte** | ☐ | J'optimise mes mentions @fichiers |
| **Validation itérative** | ☐ | Je génère tests + code ensemble |
| **Tests de régression** | ☐ | Je valide avant/après chaque refactorisation |
| **Gain mesurable** | ☐ | Je constate 50%+ de temps économisé |
| **Intention-Driven** | ☐ | Je décris QUOI au lieu de COMMENT |

---

### Quiz de validation

**Question 1** : Qui a créé le terme "Vibe Coding" et quand ?
<details>
<summary>Voir la réponse</summary>

**Andrej Karpathy** en **février 2025**

Reconnaissance : Word of the Year 2025 (Collins Dictionary)
</details>

**Question 2** : Quelles sont les 4 phases du workflow Vibe Coding ?
<details>
<summary>Voir la réponse</summary>

1. **EXPLORATION** : Comprendre contexte existant
2. **GÉNÉRATION** : Générer code avec S.C.A.F.F. + Context Layering
3. **VALIDATION** : Tester (syntaxe, fonctionnel, cohérence, perf)
4. **ITÉRATION** : Feedback → corrections → re-validation
</details>

**Question 3** : Quelle est la règle d'or de la refactorisation massive ?
<details>
<summary>Voir la réponse</summary>

**JAMAIS refactorer sans tests**

Workflow :
1. Écrire tests (si absents)
2. Valider baseline (tests passent)
3. Refactorer
4. Re-exécuter tests
5. Si ✅ → commit, sinon → corriger
</details>

**Question 4** : Comment optimiser le contexte Claude sur grande codebase ?
<details>
<summary>Voir la réponse</summary>

4 solutions :
1. **Mention ciblée** : @fichiers pertinents uniquement
2. **Exploration progressive** : structure → dossier → fichier
3. **Résumés intermédiaires** : compression contexte
4. **Plan Mode** : gestion automatique
</details>

**Question 5** : Quelle amélioration mesurée apporte le Vibe Coding ?
<details>
<summary>Voir la réponse</summary>

- **20-25% amélioration précision** (arXiv 2024)
- **30-50% réduction temps refactorisation**
- **60-70% réduction temps tâches répétitives**

Source : arXiv 2510.12399
</details>

---

## 📚 RESSOURCES COMPLÉMENTAIRES

### Documentation officielle

- [Vibe Coding - Wikipedia](https://en.wikipedia.org/wiki/Vibe_coding) ✅
- [What is Vibe Coding? - IBM](https://www.ibm.com/think/topics/vibe-coding) ✅
- [8 Vibe Coding Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques) ✅
- [What is Vibe Coding Exactly? - MIT Tech Review](https://www.technologyreview.com/2025/04/16/1115135/what-is-vibe-coding-exactly/) ✅
- [From Vibe Coding to Context Engineering - MIT Tech Review](https://www.technologyreview.com/2025/11/05/1127477/from-vibe-coding-to-context-engineering-2025-in-software-development/) ✅

### Études scientifiques

- [Vibe Coding in Practice - arXiv 2510.00328](https://www.arxiv.org/pdf/2510.00328) ✅
- [A Survey of Vibe Coding - arXiv 2510.12399](https://arxiv.org/html/2510.12399v1) ✅

---

## 🎯 PROCHAINE ÉTAPE : NIVEAU 3

**Vous avez terminé le Niveau 2 !** 🎉

**Ce que vous avez appris :**
- ✅ Vibe Coding (Karpathy 2025, Word of the Year)
- ✅ Workflow 4-phases pour développement structuré
- ✅ Refactorisation massive sans régression
- ✅ Gestion optimale du contexte Claude
- ✅ Validation itérative avec tests automatisés

**Au Niveau 3, vous apprendrez :**
- 🎯 Multi-agents avancé (5+ agents orchestrés)
- 🎯 NLOD (Natural Language Orchestrated Development)
- 🎯 Patterns agentiques (Architecte, Critique, Scribe, TDD-Master)
- 🎯 Orchestration complexe de tâches
- 🎯 Simulations d'équipe complète

**Commande pour accéder au Niveau 3 :**

```bash
Je suis prêt pour le Niveau 3 — Multi-agents Avancé
```

---

**📌 Niveau créé par l'équipe d'agents (ARCHITECTE + PÉDAGOGUE + SCRIBE)**

**Date de création** : 27/11/2025
**Version** : 1.0
**Durée estimée** : 5-7 heures
**Prérequis** : Niveau 0 et Niveau 1 terminés
**Statut** : ✅ PRÊT POUR UTILISATION

**Toutes les sources ont été vérifiées le 27/11/2025.**
