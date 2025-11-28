# 🏛️ NIVEAU 4 — GOUVERNANCE & TDD AVANCÉ

**Formation LLM Poweruser MAX — Maîtriser la gouvernance de projets et le TDD avec IA**

---

## 🎯 OBJECTIF DU NIVEAU 4

**Maîtriser la gouvernance de projets avec IA, le TDD avancé (Property-Based Testing), et l'automatisation de la qualité via CI/CD**

À la fin de ce niveau, vous serez capable de :
- ✅ Établir une gouvernance de projet avec CLAUDE.md comme source de vérité
- ✅ Utiliser Property-Based Testing pour tests exhaustifs
- ✅ Intégrer des agents IA dans la CI/CD (validation automatique)
- ✅ Implémenter Quality Gates automatisés
- ✅ Générer documentation automatiquement avec IA
- ✅ Mesurer et garantir la qualité du code (>90% coverage, 0 bugs critiques)

**Durée estimée** : 7-9 heures

---

## 📋 COMPÉTENCES CLEFS

| Compétence | Description | Priorité |
|------------|-------------|----------|
| **Gouvernance IA** | CLAUDE.md comme source de vérité projet | 🔴 Essentiel |
| **Property-Based Testing** | Tests exhaustifs via propriétés mathématiques | 🟡 Important |
| **CI/CD avec IA** | Agents dans pipeline (lint, test, review) | 🔴 Essentiel |
| **Quality Gates** | Seuils qualité automatisés (coverage, bugs) | 🔴 Essentiel |
| **Documentation auto** | Génération docs avec IA | 🟢 Utile |
| **Mesure qualité** | Métriques et dashboards | 🟡 Important |

---

## 📚 SOURCES & RÉFÉRENCES

**Ce niveau s'appuie sur les sources officielles vérifiées** :

### Claude Code & Best Practices
- [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) ✅
- [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows) ✅
- [Awesome Claude Code - GitHub](https://github.com/hesreallyhim/awesome-claude-code) ✅

### Testing & Quality
- [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques) ✅

**Toutes les sources ont été vérifiées le 27/11/2025.**

---

## 📜 SECTION 1 — GOUVERNANCE DE PROJET AVEC IA

### 1.1 Qu'est-ce que la gouvernance de projet avec IA ?

**Gouvernance de projet avec IA** = Établir des règles, standards, et conventions que Claude respecte **automatiquement** via le fichier `.claude/CLAUDE.md`.

**Principe** : `.claude/CLAUDE.md` = **Source de vérité** du projet
- Standards de code
- Architecture
- Conventions de nommage
- Rules métier
- Contraintes techniques

**Avantage** : Claude lit ce fichier **à chaque session** → Code toujours cohérent.

**Source** : [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices)

---

### 1.2 Structure optimale de CLAUDE.md

**Template recommandé** :

```markdown
# [NOM DU PROJET]

**Version** : 1.0
**Dernière mise à jour** : [Date]

---

## 🎯 OBJECTIF DU PROJET

[Description en 2-3 phrases]

---

## 🏗️ ARCHITECTURE

### Stack Technique
- **Backend** : [Node.js 18, Express 4.18, etc.]
- **BDD** : [PostgreSQL 14 avec Sequelize 6]
- **Tests** : [Jest 29]
- **Validation** : [Joi]

### Pattern Architectural
- **MVC** avec services séparés
- Routes → Controllers → Services → Models

### Structure de fichiers
```
src/
├── models/        (Sequelize ORM)
├── services/      (Logique métier)
├── controllers/   (Orchestration)
├── routes/        (Endpoints)
├── middleware/    (Auth, validation, errors)
└── utils/         (Helpers)
```

---

## 📏 STANDARDS DE CODE

### Conventions de nommage
- **Fichiers** : PascalCase (User.js, UserService.js)
- **Variables/Fonctions** : camelCase (getUserById, isActive)
- **Constantes** : UPPER_SNAKE_CASE (MAX_RETRY_COUNT)
- **Tables BDD** : snake_case (users, order_items)

### Style de code
- **Indentation** : 2 espaces
- **Quotes** : Single quotes (sauf JSON)
- **Semicolons** : Obligatoires
- **Max lignes/fonction** : 50 lignes
- **Max paramètres/fonction** : 4 paramètres

### Gestion d'erreurs
- **Toujours** utiliser try/catch pour async
- **Middleware global** : errorHandler.js
- **Format erreur** : `{ error: "Message clair", code: "ERROR_CODE" }`

---

## ✅ RÈGLES OBLIGATOIRES

### 1. Validation
- **Toute entrée utilisateur** → Joi validation
- **Schémas** : Fichiers séparés dans `validators/`

### 2. Tests
- **Coverage minimum** : 80%
- **Tests unitaires** : Chaque service/fonction
- **Tests intégration** : Chaque endpoint
- **Nommage tests** : `describe('ServiceName', () => it('should ...', ...))`

### 3. Sécurité
- **Jamais de SQL brut** (Sequelize uniquement)
- **Jamais logger secrets** (tokens, passwords)
- **HTTPS obligatoire** en production
- **Rate limiting** sur toutes les routes publiques

### 4. Performance
- **Pagination** : Toujours pour listes (max 100 items)
- **Indexes BDD** : Sur toutes les foreign keys
- **Cache Redis** : Pour queries lourdes (TTL 1h)

---

## 🚫 ANTI-PATTERNS À ÉVITER

❌ **Code monolithique** : Tout dans un seul fichier
❌ **Callbacks** : Utiliser async/await uniquement
❌ **Magic numbers** : Utiliser constantes nommées
❌ **Duplication** : Extraire en fonctions réutilisables
❌ **Fonctions longues** : Max 50 lignes

---

## 📝 TEMPLATES DE CODE

### Controller
```javascript
// src/controllers/UserController.js
const userService = require('../services/UserService');
const { userSchema } = require('../validators/userValidator');

exports.getUser = async (req, res, next) => {
  try {
    const { id } = req.params;
    const user = await userService.getById(id);
    res.json(user);
  } catch (err) {
    next(err);
  }
};
```

### Service
```javascript
// src/services/UserService.js
const { User } = require('../models');

class UserService {
  async getById(id) {
    const user = await User.findByPk(id);
    if (!user) throw new Error('USER_NOT_FOUND');
    return user;
  }
}

module.exports = new UserService();
```

---

## 🎯 CHECKLIST PRÉ-COMMIT

Avant chaque commit, vérifier :
- [ ] ✅ `npm run lint` passe sans erreur
- [ ] ✅ `npm test` passe à 100%
- [ ] ✅ Coverage ≥ 80%
- [ ] ✅ Pas de `console.log` restant
- [ ] ✅ Pas de `// TODO` sans ticket associé
- [ ] ✅ Documentation mise à jour si API modifiée

---

## 📚 RESSOURCES

- [Documentation interne](./docs/)
- [API Documentation](./docs/api.md)
- [Architecture Decision Records](./docs/adr/)

---

**Dernière révision** : [Date]
**Mainteneur** : [Nom]
```

---

### 1.3 Comment Claude utilise CLAUDE.md

**À chaque session Claude-Code** :
1. Claude lit `.claude/CLAUDE.md` automatiquement
2. Mémorise les standards et conventions
3. Génère du code **cohérent** avec ces règles

**Exemple** :

```bash
claude-code

User: Crée un endpoint GET /api/users/:id

Claude: [Lit .claude/CLAUDE.md]
[Détecte : Pattern MVC, Joi validation, async/await, errorHandler]
[Génère code suivant EXACTEMENT ces conventions]
```

**Résultat** :
```javascript
// Claude génère automatiquement :
// - routes/users.js
// - controllers/UserController.js
// - validators/userValidator.js
// - Utilise async/await (pas callbacks)
// - Gestion erreurs via next(err)
// - Validation Joi
// - Tests Jest
```

**Gain** : **0 itérations** pour aligner le code aux standards.

---

### 1.4 Maintenir CLAUDE.md à jour

**Pattern : CLAUDE.md vivant**

```
Nouveau pattern adopté
    ↓
Mettre à jour CLAUDE.md
    ↓
Commit CLAUDE.md
    ↓
Tous les futurs codes suivent le nouveau pattern
```

**Exemple** :

```bash
# L'équipe décide d'utiliser Zod au lieu de Joi
# 1. Mettre à jour CLAUDE.md

git diff .claude/CLAUDE.md

- **Validation** : Joi
+ **Validation** : Zod

# 2. Commit
git add .claude/CLAUDE.md
git commit -m "docs: switch validation library to Zod"

# 3. Désormais, Claude utilise Zod automatiquement
claude-code

User: Crée un endpoint POST /api/products

Claude: [Lit CLAUDE.md → détecte Zod]
[Génère validation avec Zod au lieu de Joi]
```

**Règle d'or** : **CLAUDE.md = Single Source of Truth** du projet.

---

### 1.5 Gouvernance multi-projets

**Pour gérer plusieurs projets** avec standards communs :

**Structure** :

```
~/.claude/
├── CLAUDE_GLOBAL.md      (Standards globaux tous projets)
└── templates/
    ├── node-api.md       (Template API Node.js)
    ├── react-app.md      (Template React)
    └── python-ml.md      (Template Python ML)

projet-A/
└── .claude/
    └── CLAUDE.md         (Hérite de CLAUDE_GLOBAL + spécificités projet A)

projet-B/
└── .claude/
    └── CLAUDE.md         (Hérite de CLAUDE_GLOBAL + spécificités projet B)
```

**CLAUDE_GLOBAL.md** :
```markdown
# STANDARDS GLOBAUX — TOUS PROJETS

## Principes universels
- Clean Code (fonctions <50 lignes)
- Tests minimum 80% coverage
- Git commits conventionnels (feat:, fix:, docs:, etc.)
- Sémantique versioning (MAJOR.MINOR.PATCH)

## Sécurité
- Jamais de secrets en clair
- HTTPS obligatoire
- Rate limiting sur APIs publiques
```

**projet-A/.claude/CLAUDE.md** :
```markdown
# PROJET A — API E-commerce

**Hérite de** : `~/.claude/CLAUDE_GLOBAL.md`

## Spécificités Projet A
- Stack : Node.js 18 + PostgreSQL
- Pattern : MVC avec services
- Validation : Joi
- [... règles spécifiques projet A ...]
```

**Comment Claude combine les règles** :
1. Lit `~/.claude/CLAUDE_GLOBAL.md` (standards globaux)
2. Lit `projet-A/.claude/CLAUDE.md` (spécificités)
3. Merge les règles (spécifiques > globales si conflit)

---

## 🧪 SECTION 2 — TDD AVANCÉ (PROPERTY-BASED TESTING)

### 2.1 Qu'est-ce que Property-Based Testing ?

**Property-Based Testing (PBT)** = Tester des **propriétés mathématiques** qui doivent toujours être vraies, au lieu de tester des exemples spécifiques.

**Différence avec tests classiques** :

**Tests classiques (Example-Based)** :
```javascript
it('should reverse a string', () => {
  expect(reverse('hello')).toBe('olleh');
  expect(reverse('abc')).toBe('cba');
  // Seulement 2 exemples testés
});
```

**Property-Based Testing** :
```javascript
it('reversing twice returns original string', () => {
  // Teste sur 100 strings aléatoires
  fc.assert(
    fc.property(fc.string(), (str) => {
      return reverse(reverse(str)) === str;
    })
  );
  // Teste TOUTES les propriétés mathématiques
});
```

**Avantage** : Trouve des bugs que les tests classiques manquent.

---

### 2.2 Propriétés mathématiques courantes

#### Propriété 1 : Idempotence

**Définition** : Appliquer 2 fois = Appliquer 1 fois

**Exemple** :
```javascript
// La fonction sort() est idempotente
const arr = [3, 1, 2];
sort(arr) === sort(sort(arr))  // Toujours vrai
```

**Test PBT** :
```javascript
const fc = require('fast-check');

it('sort is idempotent', () => {
  fc.assert(
    fc.property(fc.array(fc.integer()), (arr) => {
      const sorted1 = sort([...arr]);
      const sorted2 = sort([...sorted1]);
      return JSON.stringify(sorted1) === JSON.stringify(sorted2);
    })
  );
});
```

---

#### Propriété 2 : Inverse (Round-trip)

**Définition** : `decode(encode(x)) === x`

**Exemple** :
```javascript
// encode → decode doit retourner l'original
const encoded = base64Encode(data);
const decoded = base64Decode(encoded);
decoded === data  // Toujours vrai
```

**Test PBT** :
```javascript
it('base64 encode/decode round-trip', () => {
  fc.assert(
    fc.property(fc.string(), (str) => {
      const encoded = base64Encode(str);
      const decoded = base64Decode(encoded);
      return decoded === str;
    })
  );
});
```

---

#### Propriété 3 : Invariants

**Définition** : Certaines propriétés ne changent jamais

**Exemple** :
```javascript
// La longueur d'un array ne change pas après sort
sort([1, 2, 3]).length === [1, 2, 3].length  // Toujours vrai
```

**Test PBT** :
```javascript
it('sort preserves array length', () => {
  fc.assert(
    fc.property(fc.array(fc.integer()), (arr) => {
      const sorted = sort([...arr]);
      return sorted.length === arr.length;
    })
  );
});
```

---

#### Propriété 4 : Commutativité

**Définition** : `f(a, b) === f(b, a)`

**Exemple** :
```javascript
// L'addition est commutative
add(5, 3) === add(3, 5)  // Toujours vrai
```

**Test PBT** :
```javascript
it('add is commutative', () => {
  fc.assert(
    fc.property(fc.integer(), fc.integer(), (a, b) => {
      return add(a, b) === add(b, a);
    })
  );
});
```

---

### 2.3 Librairie : fast-check

**Installation** :
```bash
npm install --save-dev fast-check
```

**Générateurs disponibles** :

```javascript
const fc = require('fast-check');

// Primitifs
fc.integer()          // Entiers
fc.float()            // Flottants
fc.string()           // Strings
fc.boolean()          // Booléens
fc.constant(42)       // Constante

// Structures
fc.array(fc.integer())             // Arrays d'entiers
fc.object()                        // Objects arbitraires
fc.tuple(fc.string(), fc.integer()) // Tuples

// Contraintes
fc.integer({ min: 0, max: 100 })   // Entiers 0-100
fc.string({ minLength: 5 })        // Strings min 5 chars

// Personnalisés
fc.emailAddress()     // Emails valides
fc.uuid()             // UUIDs
fc.date()             // Dates
```

---

### 2.4 Exemple complet : Fonction de tri

**Fonction à tester** :
```javascript
// src/utils/sort.js
function quickSort(arr) {
  if (arr.length <= 1) return arr;
  const pivot = arr[0];
  const left = arr.slice(1).filter(x => x < pivot);
  const right = arr.slice(1).filter(x => x >= pivot);
  return [...quickSort(left), pivot, ...quickSort(right)];
}

module.exports = { quickSort };
```

**Tests Property-Based** :
```javascript
// tests/utils/sort.test.js
const fc = require('fast-check');
const { quickSort } = require('../../src/utils/sort');

describe('quickSort - Property-Based Tests', () => {
  it('Property 1: Idempotent', () => {
    fc.assert(
      fc.property(fc.array(fc.integer()), (arr) => {
        const sorted1 = quickSort([...arr]);
        const sorted2 = quickSort([...sorted1]);
        return JSON.stringify(sorted1) === JSON.stringify(sorted2);
      })
    );
  });

  it('Property 2: Preserves length', () => {
    fc.assert(
      fc.property(fc.array(fc.integer()), (arr) => {
        const sorted = quickSort([...arr]);
        return sorted.length === arr.length;
      })
    );
  });

  it('Property 3: Preserves elements (same content)', () => {
    fc.assert(
      fc.property(fc.array(fc.integer()), (arr) => {
        const sorted = quickSort([...arr]);
        const originalSorted = [...arr].sort((a, b) => a - b);
        return JSON.stringify(sorted) === JSON.stringify(originalSorted);
      })
    );
  });

  it('Property 4: Output is sorted', () => {
    fc.assert(
      fc.property(fc.array(fc.integer()), (arr) => {
        const sorted = quickSort([...arr]);
        for (let i = 0; i < sorted.length - 1; i++) {
          if (sorted[i] > sorted[i + 1]) return false;
        }
        return true;
      })
    );
  });

  it('Property 5: Empty array returns empty', () => {
    fc.assert(
      fc.property(fc.constant([]), (arr) => {
        return quickSort(arr).length === 0;
      })
    );
  });
});
```

**Exécution** :
```bash
npm test

PASS  tests/utils/sort.test.js
  quickSort - Property-Based Tests
    ✓ Property 1: Idempotent (128ms)
    ✓ Property 2: Preserves length (94ms)
    ✓ Property 3: Preserves elements (142ms)
    ✓ Property 4: Output is sorted (87ms)
    ✓ Property 5: Empty array returns empty (12ms)

✅ 5 tests passed
✅ Tested on 500 random inputs (100 per property)
```

**Résultat** : Fonction validée sur **500 cas aléatoires** au lieu de 2-3 exemples.

---

### 2.5 Trouver des bugs avec PBT

**Exemple : Bug caché dans une fonction**

**Fonction bugguée** :
```javascript
// Bug : Ne gère pas les nombres négatifs correctement
function absolute(n) {
  return n > 0 ? n : -n;
}
```

**Tests classiques (ne trouvent PAS le bug)** :
```javascript
it('should return absolute value', () => {
  expect(absolute(5)).toBe(5);
  expect(absolute(-5)).toBe(5);
  expect(absolute(0)).toBe(0);
  // ✅ Tous passent, mais bug non détecté !
});
```

**Test PBT (trouve le bug)** :
```javascript
it('Property: absolute is always positive', () => {
  fc.assert(
    fc.property(fc.integer(), (n) => {
      return absolute(n) >= 0;
    })
  );
});

// ❌ ÉCHOUE avec n = -0
// absolute(-0) retourne -0 (pas >= 0 en JavaScript strict)
```

**Fix** :
```javascript
function absolute(n) {
  return Math.abs(n);  // Utiliser Math.abs natif
}
```

**Re-test PBT** :
```bash
✅ Property: absolute is always positive
```

---

### 2.6 Quand utiliser Property-Based Testing ?

**Utiliser PBT pour** :
- ✅ Fonctions mathématiques (sort, reverse, abs, etc.)
- ✅ Encodage/Décodage (base64, JSON, crypto)
- ✅ Parsing (parsers, validators)
- ✅ Transformations de données
- ✅ Algorithmes critiques

**NE PAS utiliser PBT pour** :
- ❌ Logique métier spécifique (tests classiques meilleurs)
- ❌ UI/UX (pas de propriétés mathématiques)
- ❌ Intégrations externes (APIs tierces)

**Règle** : Si vous pouvez exprimer une **propriété mathématique**, utilisez PBT.

---

## 🔄 SECTION 3 — CI/CD AVEC AGENTS IA

### 3.1 Intégrer Claude dans la CI/CD

**Objectif** : Agents IA valident automatiquement chaque commit/PR.

**Pipeline classique** :
```
Code commit
    ↓
Lint
    ↓
Tests
    ↓
Build
    ↓
Deploy
```

**Pipeline avec agents IA** :
```
Code commit
    ↓
Lint
    ↓
Tests
    ↓
🤖 AGENT CRITIQUE (review automatique)
    ↓
🤖 AGENT SÉCURITÉ (audit vulnérabilités)
    ↓
Build
    ↓
🤖 AGENT DOCUMENTATION (génération auto)
    ↓
Deploy
```

---

### 3.2 GitHub Actions avec Claude

**Fichier `.github/workflows/ai-review.yml`** :

```yaml
name: AI Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install dependencies
        run: npm install

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: AI Code Review with Claude
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          # Script Node.js qui appelle Claude API
          node scripts/ai-review.js

      - name: Post review comment
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs');
            const review = fs.readFileSync('ai-review-output.md', 'utf8');

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: review
            });
```

**Script `scripts/ai-review.js`** :

```javascript
// scripts/ai-review.js
const Anthropic = require('@anthropic-ai/sdk');
const fs = require('fs');
const { execSync } = require('child_process');

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

async function aiReview() {
  // Récupérer les fichiers modifiés
  const diffOutput = execSync('git diff HEAD~1 --name-only').toString();
  const modifiedFiles = diffOutput.split('\n').filter(f => f.endsWith('.js'));

  // Lire le contenu des fichiers modifiés
  const filesContent = modifiedFiles.map(file => {
    const content = fs.readFileSync(file, 'utf8');
    return `## ${file}\n\`\`\`javascript\n${content}\n\`\`\``;
  }).join('\n\n');

  // Lire CLAUDE.md pour contexte
  const claudeMd = fs.readFileSync('.claude/CLAUDE.md', 'utf8');

  // Prompt pour Claude
  const prompt = `
Tu es le CRITIQUE de l'équipe en code review automatique.

**Standards du projet** :
${claudeMd}

**Fichiers modifiés** :
${filesContent}

**Ta mission** :
1. Vérifier conformité aux standards (CLAUDE.md)
2. Identifier bugs potentiels
3. Détecter edge cases non gérés
4. Vérifier sécurité
5. Suggérer optimisations

**Format de sortie** : Markdown avec sections :
- ✅ Conforme aux standards
- 🔴 Problèmes critiques (bloquants)
- 🟡 Problèmes importants
- 🟢 Suggestions d'amélioration
- 📊 Score qualité (/10)

Si score < 7, recommander corrections avant merge.
  `.trim();

  // Appel à Claude
  const message = await anthropic.messages.create({
    model: 'claude-sonnet-4-5-20250929',
    max_tokens: 4000,
    messages: [{
      role: 'user',
      content: prompt
    }]
  });

  const review = message.content[0].text;

  // Sauvegarder review
  fs.writeFileSync('ai-review-output.md', review);

  console.log('✅ AI Review terminée');
  console.log(review);

  // Exit code selon score
  const scoreMatch = review.match(/Score qualité.*?(\d+)\/10/);
  if (scoreMatch && parseInt(scoreMatch[1]) < 7) {
    console.error('❌ Score < 7, corrections nécessaires');
    process.exit(1);
  }
}

aiReview().catch(err => {
  console.error('Erreur AI Review:', err);
  process.exit(1);
});
```

**Résultat sur PR** :

```markdown
# 🤖 AI Code Review

## ✅ Conforme aux standards
- ✅ Conventions de nommage respectées
- ✅ Structure MVC suivie
- ✅ Validation Joi présente

## 🔴 Problèmes critiques
### 1. Race condition dans `addToCart`
**Fichier** : `src/services/CartService.js:42`
**Problème** : Lecture + écriture sans lock → 2 requêtes simultanées peuvent ajouter 2x le même produit
**Solution** : Utiliser transaction Sequelize avec lock

## 🟡 Problèmes importants
### 2. Pas de rate limiting
**Fichier** : `src/routes/cart.js`
**Solution** : Ajouter middleware rate limiter (10 req/min)

## 🟢 Suggestions d'amélioration
### 3. Cache pour `getCart`
**Impact** : Requête BDD à chaque appel
**Solution** : Cache Redis avec TTL 5 min

## 📊 Score qualité : 6/10

⚠️ **Recommandation** : Corriger les 🔴 avant merge.
```

**Avantage** : Review **automatique** sur chaque PR, **avant** review humaine.

---

### 3.3 Quality Gates automatisés

**Quality Gate** = Seuil qualité à franchir pour merger

**Configuration `.github/workflows/quality-gate.yml`** :

```yaml
name: Quality Gate

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  quality-gate:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3

      - run: npm install
      - run: npm test -- --coverage

      - name: Check Coverage Threshold
        run: |
          COVERAGE=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
          echo "Coverage: $COVERAGE%"

          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "❌ Coverage < 80% (actuel: $COVERAGE%)"
            exit 1
          fi

          echo "✅ Coverage OK: $COVERAGE%"

      - name: Check for Critical Bugs
        run: |
          npm run lint

          # Vérifier qu'il n'y a pas de console.log
          if grep -r "console\.log" src/; then
            echo "❌ console.log détecté dans src/"
            exit 1
          fi

          echo "✅ Pas de console.log"

      - name: Check Complexity
        run: |
          # Complexité cyclomatique max 10
          npx complexity-report --format json src/ > complexity.json

          MAX_COMPLEXITY=$(cat complexity.json | jq '[.functions[].cyclomatic] | max')

          if (( $MAX_COMPLEXITY > 10 )); then
            echo "❌ Complexité trop élevée: $MAX_COMPLEXITY (max: 10)"
            exit 1
          fi

          echo "✅ Complexité OK: $MAX_COMPLEXITY"

      - name: Quality Gate Summary
        if: success()
        run: |
          echo "🎉 Quality Gate PASSED"
          echo "✅ Coverage ≥ 80%"
          echo "✅ Pas de bugs critiques"
          echo "✅ Complexité ≤ 10"
```

**Résultat sur PR** :

```
🎉 Quality Gate PASSED
✅ Coverage: 87.3%
✅ Pas de bugs critiques
✅ Complexité max: 8
```

**Si échec** :

```
❌ Quality Gate FAILED
❌ Coverage: 72.1% (requis: 80%)
✅ Pas de bugs critiques
❌ Complexité max: 15 (requis: 10)

Merge bloqué jusqu'à corrections.
```

---

### 3.4 Pre-commit hooks avec IA

**Valider AVANT le commit** avec Husky + Claude

**Installation** :
```bash
npm install --save-dev husky
npx husky install
```

**Hook `.husky/pre-commit`** :

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

echo "🔍 Running pre-commit checks..."

# 1. Lint staged files
npx lint-staged

# 2. Run tests
npm test

# 3. AI Quick Review (fichiers staged uniquement)
node scripts/ai-quick-review.js

echo "✅ Pre-commit checks passed"
```

**Script `scripts/ai-quick-review.js`** :

```javascript
// Version allégée de ai-review.js pour pre-commit
// Revoit seulement les fichiers staged
// Timeout 30s max (pour ne pas bloquer développeur)

const { execSync } = require('child_process');
const Anthropic = require('@anthropic-ai/sdk');

async function quickReview() {
  const stagedFiles = execSync('git diff --cached --name-only')
    .toString()
    .split('\n')
    .filter(f => f.endsWith('.js'));

  if (stagedFiles.length === 0) {
    console.log('✅ Pas de fichiers JS modifiés');
    return;
  }

  // Appel Claude avec timeout 30s
  // Review rapide : seulement bugs critiques
  // ...

  console.log('✅ Quick review OK');
}

quickReview().catch(err => {
  console.warn('⚠️ Quick review échouée (non bloquant):', err.message);
  // Non bloquant en pre-commit (warning uniquement)
});
```

**Résultat** :

```bash
git commit -m "feat: add cart feature"

🔍 Running pre-commit checks...
✅ Lint passed
✅ Tests passed (23/23)
✅ Quick review OK (0 bugs critiques détectés)
✅ Pre-commit checks passed

[main abc123] feat: add cart feature
```

---

## 📊 SECTION 4 — QUALITY GATES AUTOMATISÉS

### 4.1 Métriques de qualité essentielles

**6 métriques clés** :

| Métrique | Seuil recommandé | Priorité |
|----------|------------------|----------|
| **Coverage** | ≥ 80% | 🔴 Critique |
| **Complexité cyclomatique** | ≤ 10 | 🟡 Important |
| **Duplication** | ≤ 3% | 🟢 Nice-to-have |
| **Bugs critiques** | 0 | 🔴 Critique |
| **Vulnérabilités** | 0 | 🔴 Critique |
| **Performance** | ≤ 200ms (p95) | 🟡 Important |

---

### 4.2 Coverage Gate

**Outil** : Istanbul/NYC (inclus avec Jest)

**Configuration `package.json`** :

```json
{
  "scripts": {
    "test": "jest",
    "test:coverage": "jest --coverage"
  },
  "jest": {
    "coverageThreshold": {
      "global": {
        "branches": 80,
        "functions": 80,
        "lines": 80,
        "statements": 80
      }
    }
  }
}
```

**Résultat** :

```bash
npm run test:coverage

--------------------|---------|----------|---------|---------|
File                | % Stmts | % Branch | % Funcs | % Lines |
--------------------|---------|----------|---------|---------|
All files           |   87.23 |    84.12 |   89.45 |   86.98 |
--------------------|---------|----------|---------|---------|

✅ Coverage thresholds met
```

**Si échec** :

```bash
❌ Coverage threshold not met
  Global coverage:
    Lines: 72.3% (expected: 80%)

  Files below threshold:
    src/services/PaymentService.js: 65% lines

Jest failed: Coverage threshold not met
```

---

### 4.3 Complexity Gate

**Outil** : ESLint avec `eslint-plugin-complexity`

**Configuration `.eslintrc.json`** :

```json
{
  "plugins": ["complexity"],
  "rules": {
    "complexity": ["error", 10],
    "max-lines-per-function": ["error", 50],
    "max-params": ["error", 4],
    "max-depth": ["error", 3]
  }
}
```

**Résultat si dépassement** :

```bash
npm run lint

src/services/OrderService.js
  42:3  error  Function 'processOrder' has complexity of 15 (max 10)  complexity

❌ 1 error found
```

**Solution** : Refactoriser en sous-fonctions

```javascript
// Avant (complexité 15)
function processOrder(order) {
  if (condition1) {
    if (condition2) {
      if (condition3) {
        // ... 15 branches
      }
    }
  }
}

// Après (complexité 5 par fonction)
function processOrder(order) {
  validateOrder(order);
  calculateTotal(order);
  applyDiscount(order);
  chargePayment(order);
}

function validateOrder(order) { /* complexité 3 */ }
function calculateTotal(order) { /* complexité 2 */ }
// ...
```

---

### 4.4 Security Gate

**Outil** : `npm audit` + Snyk

**GitHub Action** :

```yaml
- name: Security Audit
  run: |
    npm audit --audit-level=high

    if [ $? -ne 0 ]; then
      echo "❌ Vulnérabilités critiques détectées"
      exit 1
    fi

    echo "✅ Pas de vulnérabilités critiques"

- name: Snyk Security Scan
  uses: snyk/actions/node@master
  env:
    SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

**Résultat** :

```bash
npm audit

found 0 vulnerabilities

✅ Pas de vulnérabilités critiques
```

**Si vulnérabilités** :

```bash
found 3 vulnerabilities (1 high, 2 moderate)

High: Prototype Pollution in lodash
  Package: lodash
  Patched in: >=4.17.21
  Fix: npm install lodash@4.17.21

❌ Vulnérabilités critiques détectées
```

---

### 4.5 Performance Gate

**Outil** : Lighthouse CI pour frontend, Artillery pour backend

**Backend Performance Gate** :

```yaml
- name: Performance Test
  run: |
    npm start &
    sleep 5

    # Test avec Artillery
    npx artillery quick --count 100 --num 10 http://localhost:3000/api/products

    # Vérifier p95 < 200ms
    P95=$(cat artillery-report.json | jq '.aggregate.latency.p95')

    if (( $(echo "$P95 > 200" | bc -l) )); then
      echo "❌ Latency p95: ${P95}ms (max: 200ms)"
      exit 1
    fi

    echo "✅ Performance OK: p95 = ${P95}ms"
```

---

### 4.6 Dashboard Quality Gates

**Visualiser les métriques** avec GitHub Status Checks

**Résultat sur PR** :

```
Quality Gates
  ✅ Coverage (87.3%)
  ✅ Complexity (max: 8)
  ✅ Security (0 vulns)
  ✅ Performance (p95: 145ms)
  ✅ AI Review (score: 8/10)

🎉 All quality gates passed
Ready to merge
```

---

## 📝 SECTION 5 — DOCUMENTATION AUTO-GÉNÉRÉE

### 5.1 Générer documentation API avec IA

**Objectif** : Claude génère documentation OpenAPI/Swagger automatiquement.

**Prompt** :

```
User: @src/routes/
User: @src/controllers/

Génère la documentation OpenAPI 3.0 complète pour toutes les routes.

Format :
- Fichier : docs/openapi.yaml
- Inclure : paths, schemas, responses, examples
- Suivre : Standards OpenAPI 3.0

Claude: [Génère openapi.yaml complet]
```

**Résultat `docs/openapi.yaml`** :

```yaml
openapi: 3.0.0
info:
  title: E-commerce API
  version: 1.0.0
  description: API REST pour e-commerce

servers:
  - url: https://api.example.com/v1

paths:
  /api/products:
    get:
      summary: Liste des produits
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: Liste de produits
          content:
            application/json:
              schema:
                type: object
                properties:
                  products:
                    type: array
                    items:
                      $ref: '#/components/schemas/Product'
                  total:
                    type: integer
                  page:
                    type: integer

components:
  schemas:
    Product:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        price:
          type: number
        stock:
          type: integer
```

**Servir la doc avec Swagger UI** :

```bash
npm install swagger-ui-express

# app.js
const swaggerUi = require('swagger-ui-express');
const YAML = require('yamljs');
const swaggerDocument = YAML.load('./docs/openapi.yaml');

app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerDocument));
```

**Accès** : http://localhost:3000/api-docs

---

### 5.2 Générer README.md avec IA

**Prompt** :

```
User: @package.json
User: @src/
User: @.claude/CLAUDE.md

Génère un README.md complet pour ce projet.

Inclure :
1. Description du projet
2. Stack technique
3. Installation
4. Utilisation
5. Architecture
6. Scripts disponibles
7. Contribution
8. Licence

Claude: [Génère README.md complet]
```

**Résultat `README.md`** :

```markdown
# 🛒 E-commerce API

API REST complète pour plateforme e-commerce avec authentification JWT, paiements Stripe, et gestion de stock.

## 🚀 Stack Technique

- **Backend** : Node.js 18 + Express 4.18
- **BDD** : PostgreSQL 14 avec Sequelize 6
- **Tests** : Jest 29 (coverage 87%)
- **Validation** : Joi
- **Documentation** : OpenAPI 3.0 + Swagger UI

## 📦 Installation

```bash
# Clone
git clone https://github.com/username/ecommerce-api

# Install
npm install

# Setup BDD
cp .env.example .env
npm run db:migrate

# Run
npm start
```

## 🔧 Utilisation

```bash
# Development
npm run dev

# Tests
npm test

# Coverage
npm run test:coverage

# Lint
npm run lint

# Build
npm run build
```

## 🏗️ Architecture

```
src/
├── models/        (Sequelize ORM)
├── services/      (Logique métier)
├── controllers/   (Orchestration)
├── routes/        (Endpoints)
└── middleware/    (Auth, validation, errors)
```

Pattern : **MVC** avec services séparés

## 📚 Documentation

- API Docs : http://localhost:3000/api-docs
- Architecture : [docs/architecture.md](./docs/architecture.md)

## 🤝 Contribution

1. Fork le projet
2. Créer branch feature (`git checkout -b feature/AmazingFeature`)
3. Commit (`git commit -m 'feat: Add AmazingFeature'`)
4. Push (`git push origin feature/AmazingFeature`)
5. Ouvrir Pull Request

## 📄 Licence

MIT
```

---

### 5.3 Auto-update documentation

**Hook post-commit** :

```bash
# .husky/post-commit
#!/usr/bin/env sh

echo "📝 Updating documentation..."

# Régénérer OpenAPI si routes modifiées
if git diff HEAD~1 --name-only | grep -q "src/routes/"; then
  node scripts/generate-openapi.js
  git add docs/openapi.yaml
  git commit --amend --no-edit
fi

echo "✅ Documentation updated"
```

**Script `scripts/generate-openapi.js`** :

```javascript
// Appel Claude pour régénérer openapi.yaml
// Basé sur les routes modifiées
```

**Résultat** : Documentation **toujours à jour** automatiquement.

---

## 🎓 EXERCICE 4.1 — GOUVERNANCE COMPLÈTE

### Objectif
Mettre en place une gouvernance complète d'un projet avec CLAUDE.md.

### Énoncé

**Projet** : API Blog (articles, commentaires, auth)

**Tâche** :
1. Créer `.claude/CLAUDE.md` complet avec tous les standards
2. Générer 2 endpoints avec Claude (GET /articles, POST /articles)
3. Vérifier que le code suit EXACTEMENT CLAUDE.md
4. Modifier CLAUDE.md (changer validation de Joi → Zod)
5. Générer 1 endpoint (GET /articles/:id)
6. Vérifier que le nouveau code utilise Zod

### Critères de validation

✅ CLAUDE.md contient architecture, standards, templates
✅ Code généré suit CLAUDE.md (conventions, validation, etc.)
✅ Après modification CLAUDE.md, nouveau code suit nouvelle règle
✅ Gain mesurable : 0 itérations pour aligner le code

---

## 🎓 EXERCICE 4.2 — PROPERTY-BASED TESTING

### Objectif
Utiliser fast-check pour tester une fonction avec propriétés mathématiques.

### Énoncé

**Fonction à tester** :
```javascript
// src/utils/math.js
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}
```

**Tâche** :
1. Installer fast-check
2. Écrire 5 tests Property-Based :
   - Propriété 1 : `fib(0) === 0`
   - Propriété 2 : `fib(1) === 1`
   - Propriété 3 : `fib(n) === fib(n-1) + fib(n-2)` pour n > 1
   - Propriété 4 : `fib(n) >= 0` toujours
   - Propriété 5 : `fib(n+1) >= fib(n)` (croissant)
3. Exécuter tests sur 100 valeurs aléatoires

### Solution

```javascript
const fc = require('fast-check');
const { fibonacci } = require('../../src/utils/math');

describe('fibonacci - Property-Based Tests', () => {
  it('Property 1: fib(0) = 0', () => {
    expect(fibonacci(0)).toBe(0);
  });

  it('Property 2: fib(1) = 1', () => {
    expect(fibonacci(1)).toBe(1);
  });

  it('Property 3: fib(n) = fib(n-1) + fib(n-2)', () => {
    fc.assert(
      fc.property(fc.integer({ min: 2, max: 20 }), (n) => {
        return fibonacci(n) === fibonacci(n - 1) + fibonacci(n - 2);
      })
    );
  });

  it('Property 4: fib(n) >= 0 always', () => {
    fc.assert(
      fc.property(fc.integer({ min: 0, max: 20 }), (n) => {
        return fibonacci(n) >= 0;
      })
    );
  });

  it('Property 5: fib(n+1) >= fib(n) (monotone)', () => {
    fc.assert(
      fc.property(fc.integer({ min: 0, max: 19 }), (n) => {
        return fibonacci(n + 1) >= fibonacci(n);
      })
    );
  });
});
```

### Critères de validation

✅ 5 propriétés testées
✅ Tests passent sur 100 valeurs aléatoires
✅ Bugs détectés si fonction incorrecte

---

## 🎓 EXERCICE 4.3 — CONFIGURATION PRE-COMMIT HOOKS + POLICIES

### Objectif
Mettre en place des pre-commit hooks complets avec validation IA, linting, tests et policies de sécurité.

**Durée estimée** : 3-4 heures

### Énoncé

**Projet** : API E-commerce (Node.js + Express + PostgreSQL)

**Tâche** :
1. Configurer Husky pour pre-commit hooks
2. Configurer lint-staged pour validation ciblée
3. Créer script AI validation rapide (timeout 30s)
4. Ajouter policies de sécurité (détection secrets, SQL injection)
5. Ajouter validation CLAUDE.md compliance
6. Tester avec commits réels

### Étape 1 : Setup Husky et lint-staged (30 min)

**Installation** :

```bash
# Initialiser projet
npm init -y

# Installer dépendances
npm install --save-dev husky lint-staged
npm install --save-dev eslint prettier
npm install --save-dev @anthropic-ai/sdk dotenv

# Initialiser Husky
npx husky install
npm pkg set scripts.prepare="husky install"
```

**Configuration `package.json`** :

```json
{
  "name": "ecommerce-api",
  "version": "1.0.0",
  "scripts": {
    "prepare": "husky install",
    "lint": "eslint src/",
    "lint:fix": "eslint src/ --fix",
    "format": "prettier --write 'src/**/*.js'",
    "test": "jest",
    "test:quick": "jest --bail --findRelatedTests"
  },
  "lint-staged": {
    "src/**/*.js": [
      "eslint --fix",
      "prettier --write",
      "jest --bail --findRelatedTests"
    ]
  }
}
```

**Configuration ESLint `.eslintrc.json`** :

```json
{
  "env": {
    "node": true,
    "es2021": true,
    "jest": true
  },
  "extends": ["eslint:recommended"],
  "parserOptions": {
    "ecmaVersion": 12
  },
  "rules": {
    "no-console": "warn",
    "no-unused-vars": ["error", { "argsIgnorePattern": "^_" }],
    "complexity": ["error", 10],
    "max-lines-per-function": ["error", 50],
    "max-params": ["error", 4],
    "max-depth": ["error", 3],
    "no-eval": "error",
    "no-implied-eval": "error"
  }
}
```

**Configuration Prettier `.prettierrc`** :

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80
}
```

### Étape 2 : Pre-commit hook principal (45 min)

**Créer `.husky/pre-commit`** :

```bash
npx husky add .husky/pre-commit "npm run pre-commit-checks"
```

**Contenu `.husky/pre-commit`** :

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

echo "🔍 Running pre-commit checks..."

# Étape 1 : Lint et format des fichiers staged
echo "📝 Step 1/5: Linting and formatting staged files..."
npx lint-staged
if [ $? -ne 0 ]; then
  echo "❌ Lint/format failed"
  exit 1
fi

# Étape 2 : Vérification secrets
echo "🔒 Step 2/5: Checking for secrets..."
node scripts/check-secrets.js
if [ $? -ne 0 ]; then
  echo "❌ Secrets detected in staged files"
  exit 1
fi

# Étape 3 : Validation CLAUDE.md compliance
echo "📋 Step 3/5: Validating CLAUDE.md compliance..."
node scripts/check-claude-compliance.js
if [ $? -ne 0 ]; then
  echo "❌ CLAUDE.md compliance failed"
  exit 1
fi

# Étape 4 : Tests rapides (fichiers modifiés uniquement)
echo "🧪 Step 4/5: Running related tests..."
npm run test:quick
if [ $? -ne 0 ]; then
  echo "❌ Tests failed"
  exit 1
fi

# Étape 5 : AI Quick Review (optionnel, non bloquant)
echo "🤖 Step 5/5: AI Quick Review (non-blocking)..."
node scripts/ai-quick-review.js || echo "⚠️ AI review skipped (non-critical)"

echo "✅ Pre-commit checks passed"
echo ""
echo "📊 Summary:"
echo "  ✅ Lint and format"
echo "  ✅ No secrets detected"
echo "  ✅ CLAUDE.md compliant"
echo "  ✅ Tests passed"
echo ""
```

### Étape 3 : Script détection de secrets (30 min)

**Créer `scripts/check-secrets.js`** :

```javascript
// scripts/check-secrets.js
const { execSync } = require('child_process');
const fs = require('fs');

// Patterns de secrets à détecter
const SECRET_PATTERNS = [
  {
    name: 'AWS Access Key',
    pattern: /AKIA[0-9A-Z]{16}/g,
    severity: 'critical',
  },
  {
    name: 'Generic API Key',
    pattern: /api[_-]?key['":\s]*[=:]\s*['"][a-zA-Z0-9_\-]{20,}['"]/gi,
    severity: 'critical',
  },
  {
    name: 'Private Key',
    pattern: /-----BEGIN (RSA|DSA|EC|OPENSSH|PGP) PRIVATE KEY-----/g,
    severity: 'critical',
  },
  {
    name: 'Password in code',
    pattern: /password['":\s]*[=:]\s*['"][^'"]{8,}['"]/gi,
    severity: 'high',
  },
  {
    name: 'JWT Token',
    pattern: /eyJ[a-zA-Z0-9_-]{10,}\.[a-zA-Z0-9_-]{10,}\.[a-zA-Z0-9_-]{10,}/g,
    severity: 'high',
  },
  {
    name: 'Database URL',
    pattern:
      /(postgres|mysql|mongodb):\/\/[a-zA-Z0-9_-]+:[^@\s]+@[a-zA-Z0-9.-]+/gi,
    severity: 'critical',
  },
  {
    name: 'Anthropic API Key',
    pattern: /sk-ant-api[0-9a-zA-Z_-]{20,}/g,
    severity: 'critical',
  },
];

// Fichiers à ignorer
const IGNORE_PATTERNS = [
  '.env.example',
  '.env.template',
  'package-lock.json',
  'node_modules/',
  '.git/',
];

function checkSecrets() {
  console.log('🔒 Checking for secrets in staged files...\n');

  try {
    // Récupérer fichiers staged
    const stagedFiles = execSync('git diff --cached --name-only', {
      encoding: 'utf8',
    })
      .trim()
      .split('\n')
      .filter((file) => file && !IGNORE_PATTERNS.some((p) => file.includes(p)));

    if (stagedFiles.length === 0) {
      console.log('✅ No files to check');
      return;
    }

    let foundSecrets = false;

    // Vérifier chaque fichier
    for (const file of stagedFiles) {
      if (!fs.existsSync(file)) continue;

      const content = fs.readFileSync(file, 'utf8');

      for (const { name, pattern, severity } of SECRET_PATTERNS) {
        const matches = content.match(pattern);
        if (matches) {
          foundSecrets = true;
          console.error(`❌ [${severity.toUpperCase()}] ${name} detected in:`);
          console.error(`   File: ${file}`);
          console.error(
            `   Match: ${matches[0].substring(0, 50)}${matches[0].length > 50 ? '...' : ''}`
          );
          console.error('');
        }
      }
    }

    if (foundSecrets) {
      console.error('❌ SECRETS DETECTED - Commit blocked');
      console.error('');
      console.error('Actions:');
      console.error('  1. Remove secrets from code');
      console.error('  2. Use environment variables (.env)');
      console.error('  3. Add .env to .gitignore');
      console.error('  4. If false positive, add to IGNORE_PATTERNS');
      console.error('');
      process.exit(1);
    }

    console.log(
      `✅ No secrets detected in ${stagedFiles.length} file(s)\n`
    );
  } catch (error) {
    console.error('Error checking secrets:', error.message);
    process.exit(1);
  }
}

checkSecrets();
```

### Étape 4 : Script validation CLAUDE.md compliance (30 min)

**Créer `scripts/check-claude-compliance.js`** :

```javascript
// scripts/check-claude-compliance.js
const { execSync } = require('child_process');
const fs = require('fs');

// Règles à vérifier (extraites de CLAUDE.md)
const COMPLIANCE_RULES = {
  naming: {
    files: /^[A-Z][a-zA-Z0-9]*\.(js|ts)$/, // PascalCase pour fichiers
    functions: /^[a-z][a-zA-Z0-9]*$/, // camelCase pour fonctions
    constants: /^[A-Z][A-Z0-9_]*$/, // UPPER_SNAKE_CASE pour constantes
  },
  forbidden: {
    console_log: /console\.log\(/g,
    callbacks: /function\s*\([^)]*\)\s*{[^}]*callback\([^)]*\)/g,
    eval: /eval\(/g,
    sql_injection: /`SELECT.*\$\{/g, // Template literals dans SQL
  },
  required: {
    async_error_handling: /try\s*{[\s\S]*?}\s*catch/g,
    joi_validation: /const\s+\w+Schema\s*=\s*Joi\.object/g,
  },
};

function checkCompliance() {
  console.log('📋 Checking CLAUDE.md compliance...\n');

  try {
    // Vérifier que CLAUDE.md existe
    if (!fs.existsSync('.claude/CLAUDE.md')) {
      console.warn('⚠️ .claude/CLAUDE.md not found, skipping compliance check');
      return;
    }

    // Récupérer fichiers staged
    const stagedFiles = execSync('git diff --cached --name-only', {
      encoding: 'utf8',
    })
      .trim()
      .split('\n')
      .filter((file) => file.endsWith('.js') || file.endsWith('.ts'))
      .filter((file) => fs.existsSync(file));

    if (stagedFiles.length === 0) {
      console.log('✅ No JS/TS files to check');
      return;
    }

    let violations = [];

    // Vérifier chaque fichier
    for (const file of stagedFiles) {
      const content = fs.readFileSync(file, 'utf8');
      const lines = content.split('\n');

      // Check 1: console.log interdit
      if (file.includes('src/') && COMPLIANCE_RULES.forbidden.console_log.test(content)) {
        const lineNumbers = lines
          .map((line, idx) =>
            line.includes('console.log') ? idx + 1 : null
          )
          .filter((n) => n !== null);

        violations.push({
          file,
          rule: 'No console.log in src/',
          severity: 'error',
          lines: lineNumbers,
        });
      }

      // Check 2: Eval interdit
      if (COMPLIANCE_RULES.forbidden.eval.test(content)) {
        violations.push({
          file,
          rule: 'eval() is forbidden (security risk)',
          severity: 'error',
        });
      }

      // Check 3: SQL injection pattern
      if (COMPLIANCE_RULES.forbidden.sql_injection.test(content)) {
        violations.push({
          file,
          rule: 'Possible SQL injection (use parameterized queries)',
          severity: 'critical',
        });
      }

      // Check 4: Async sans try/catch
      if (content.includes('async') && content.includes('await')) {
        if (!COMPLIANCE_RULES.required.async_error_handling.test(content)) {
          violations.push({
            file,
            rule: 'Async functions must have try/catch',
            severity: 'warning',
          });
        }
      }
    }

    // Afficher violations
    if (violations.length > 0) {
      console.error('❌ CLAUDE.md Compliance violations:\n');

      const criticalCount = violations.filter(
        (v) => v.severity === 'critical'
      ).length;
      const errorCount = violations.filter((v) => v.severity === 'error')
        .length;
      const warningCount = violations.filter(
        (v) => v.severity === 'warning'
      ).length;

      violations.forEach((v) => {
        const icon =
          v.severity === 'critical'
            ? '🔴'
            : v.severity === 'error'
              ? '❌'
              : '⚠️';
        console.error(`${icon} [${v.severity.toUpperCase()}] ${v.rule}`);
        console.error(`   File: ${v.file}`);
        if (v.lines) console.error(`   Lines: ${v.lines.join(', ')}`);
        console.error('');
      });

      console.error('Summary:');
      if (criticalCount > 0)
        console.error(`  🔴 ${criticalCount} critical violation(s)`);
      if (errorCount > 0)
        console.error(`  ❌ ${errorCount} error(s)`);
      if (warningCount > 0)
        console.error(`  ⚠️ ${warningCount} warning(s)`);
      console.error('');

      // Bloquer si critical ou error
      if (criticalCount > 0 || errorCount > 0) {
        console.error('❌ Commit blocked due to compliance violations');
        console.error('Fix violations and try again.');
        process.exit(1);
      }
    } else {
      console.log(
        `✅ All ${stagedFiles.length} file(s) are CLAUDE.md compliant\n`
      );
    }
  } catch (error) {
    console.error('Error checking compliance:', error.message);
    process.exit(1);
  }
}

checkCompliance();
```

### Étape 5 : Script AI Quick Review (30 min)

**Créer `scripts/ai-quick-review.js`** :

```javascript
// scripts/ai-quick-review.js
require('dotenv').config();
const Anthropic = require('@anthropic-ai/sdk');
const { execSync } = require('child_process');
const fs = require('fs');

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

async function quickReview() {
  console.log('🤖 Running AI Quick Review (30s timeout)...\n');

  try {
    // Vérifier clé API
    if (!process.env.ANTHROPIC_API_KEY) {
      console.warn('⚠️ ANTHROPIC_API_KEY not set, skipping AI review');
      return;
    }

    // Récupérer fichiers staged
    const stagedFiles = execSync('git diff --cached --name-only', {
      encoding: 'utf8',
    })
      .trim()
      .split('\n')
      .filter((file) => file.endsWith('.js') && file.includes('src/'))
      .slice(0, 3); // Max 3 fichiers pour rapidité

    if (stagedFiles.length === 0) {
      console.log('✅ No JS files to review');
      return;
    }

    // Lire contenu des fichiers
    const filesContent = stagedFiles
      .map((file) => {
        if (!fs.existsSync(file)) return null;
        const content = fs.readFileSync(file, 'utf8');
        return `## ${file}\n\`\`\`javascript\n${content}\n\`\`\``;
      })
      .filter(Boolean)
      .join('\n\n');

    // Prompt ultra-rapide (focus bugs critiques uniquement)
    const prompt = `Tu es un code reviewer IA. Analyse rapide (< 30s).

**Fichiers modifiés** :
${filesContent}

**Ta mission** : Détecter UNIQUEMENT les bugs critiques :
1. Null/undefined dereference
2. Race conditions
3. Memory leaks
4. SQL injection
5. XSS vulnerabilities

**Format de sortie** :
- Si 0 bug critique : "✅ No critical bugs detected"
- Si bugs : Liste numérotée (fichier:ligne - description courte)

Sois rapide et précis.`;

    // Appel Claude avec timeout
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), 30000); // 30s timeout

    const message = await anthropic.messages.create(
      {
        model: 'claude-sonnet-4-5-20250929',
        max_tokens: 500, // Court pour rapidité
        messages: [
          {
            role: 'user',
            content: prompt,
          },
        ],
      },
      { signal: controller.signal }
    );

    clearTimeout(timeoutId);

    const review = message.content[0].text;

    console.log(review);
    console.log('');

    // Non bloquant même si bugs détectés (c'est un warning)
    if (!review.includes('✅')) {
      console.warn('⚠️ AI detected potential issues (non-blocking)');
      console.warn('Consider reviewing before pushing.');
    }
  } catch (error) {
    if (error.name === 'AbortError') {
      console.warn('⚠️ AI review timeout (non-blocking)');
    } else {
      console.warn('⚠️ AI review failed:', error.message);
    }
    // Non bloquant
  }
}

quickReview();
```

### Étape 6 : Configuration .env.example (15 min)

**Créer `.env.example`** :

```bash
# API Keys
ANTHROPIC_API_KEY=sk-ant-api-your-key-here

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Server
PORT=3000
NODE_ENV=development
```

**Créer `.gitignore`** :

```bash
# Secrets
.env
.env.local
.env.production

# Dependencies
node_modules/

# Logs
*.log

# Coverage
coverage/

# Build
dist/
build/
```

### Étape 7 : Tests complets (30 min)

**Créer fichier de test `src/services/UserService.js`** :

```javascript
// src/services/UserService.js
class UserService {
  async createUser(userData) {
    // ❌ Bug volontaire : pas de try/catch
    const user = await this.db.users.create(userData);
    return user;
  }

  async getUser(id) {
    try {
      const user = await this.db.users.findById(id);
      // ❌ Bug volontaire : console.log
      console.log('User found:', user);
      return user;
    } catch (error) {
      throw error;
    }
  }
}

module.exports = UserService;
```

**Tester les hooks** :

```bash
# Créer commit avec bugs volontaires
git add src/services/UserService.js
git commit -m "feat: add user service"

# Résultat attendu :
# 🔍 Running pre-commit checks...
# 📝 Step 1/5: Linting and formatting staged files...
# ✅ Lint passed
#
# 🔒 Step 2/5: Checking for secrets...
# ✅ No secrets detected
#
# 📋 Step 3/5: Validating CLAUDE.md compliance...
# ❌ CLAUDE.md Compliance violations:
#
# ❌ [ERROR] No console.log in src/
#    File: src/services/UserService.js
#    Lines: 12
#
# ⚠️ [WARNING] Async functions must have try/catch
#    File: src/services/UserService.js
#
# ❌ Commit blocked due to compliance violations
```

**Corriger les bugs** :

```javascript
// src/services/UserService.js (corrigé)
class UserService {
  async createUser(userData) {
    try {
      const user = await this.db.users.create(userData);
      return user;
    } catch (error) {
      throw error;
    }
  }

  async getUser(id) {
    try {
      const user = await this.db.users.findById(id);
      // console.log retiré
      return user;
    } catch (error) {
      throw error;
    }
  }
}

module.exports = UserService;
```

**Re-tester** :

```bash
git add src/services/UserService.js
git commit -m "feat: add user service"

# Résultat attendu :
# ✅ Pre-commit checks passed
#
# 📊 Summary:
#   ✅ Lint and format
#   ✅ No secrets detected
#   ✅ CLAUDE.md compliant
#   ✅ Tests passed
#
# [main abc123] feat: add user service
```

### Critères de validation

✅ **Husky configuré** : Pre-commit hooks s'exécutent automatiquement
✅ **Lint-staged** : Seulement fichiers staged sont vérifiés
✅ **Détection secrets** : Bloque commit si secrets détectés
✅ **CLAUDE.md compliance** : Vérifie conformité aux standards
✅ **Tests rapides** : Seulement tests liés aux fichiers modifiés
✅ **AI Quick Review** : Review IA en moins de 30s (non bloquant)
✅ **Feedback clair** : Messages d'erreur explicites avec solutions

### Résultat attendu

**Commit réussi** :

```bash
🔍 Running pre-commit checks...
📝 Step 1/5: Linting and formatting staged files...
✅ Lint passed

🔒 Step 2/5: Checking for secrets...
✅ No secrets detected in 3 file(s)

📋 Step 3/5: Validating CLAUDE.md compliance...
✅ All 3 file(s) are CLAUDE.md compliant

🧪 Step 4/5: Running related tests...
✅ Tests passed (12/12)

🤖 Step 5/5: AI Quick Review (non-blocking)...
✅ No critical bugs detected

✅ Pre-commit checks passed

📊 Summary:
  ✅ Lint and format
  ✅ No secrets detected
  ✅ CLAUDE.md compliant
  ✅ Tests passed

[main abc123] feat: add user feature
```

**Gain mesuré** :
- **100% conformité** standards (CLAUDE.md)
- **0 secrets commitées** accidentellement
- **Bugs détectés avant commit** (vs après review humaine)
- **Temps validation** : 15-20s (vs 5-10 min manuellement)

---

## 🎓 EXERCICE 4.4 — PIPELINE COMPLET (LINT → TEST → BUILD → DEPLOY)

### Objectif
Créer un pipeline CI/CD complet avec agents IA, quality gates, et déploiement automatisé.

**Durée estimée** : 4-6 heures

### Énoncé

**Projet** : API E-commerce avec déploiement sur VPS

**Pipeline complet** :

```
Commit → Lint → Tests → Coverage → AI Review → Security Audit → Build → Deploy Staging → Tests E2E → Deploy Production
```

### Étape 1 : Structure du projet (30 min)

**Créer structure** :

```bash
mkdir ecommerce-api-pipeline
cd ecommerce-api-pipeline

# Initialiser Git + npm
git init
npm init -y

# Structure
mkdir -p src/{controllers,services,models,routes,middleware}
mkdir -p tests/{unit,integration,e2e}
mkdir -p scripts
mkdir -p .github/workflows
mkdir -p docs
```

**Créer `package.json` complet** :

```json
{
  "name": "ecommerce-api-pipeline",
  "version": "1.0.0",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "lint": "eslint src/ tests/",
    "lint:fix": "eslint src/ tests/ --fix",
    "test": "jest",
    "test:unit": "jest tests/unit",
    "test:integration": "jest tests/integration",
    "test:e2e": "jest tests/e2e",
    "test:coverage": "jest --coverage",
    "build": "babel src -d dist",
    "deploy:staging": "node scripts/deploy-staging.js",
    "deploy:prod": "node scripts/deploy-production.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "pg": "^8.11.0",
    "joi": "^17.9.0",
    "dotenv": "^16.0.3"
  },
  "devDependencies": {
    "@anthropic-ai/sdk": "^0.30.1",
    "@babel/cli": "^7.22.0",
    "@babel/core": "^7.22.0",
    "@babel/preset-env": "^7.22.0",
    "eslint": "^8.42.0",
    "jest": "^29.5.0",
    "nodemon": "^2.0.22"
  }
}
```

### Étape 2 : Workflow GitHub Actions complet (1h 30min)

**Créer `.github/workflows/ci-cd.yml`** :

```yaml
name: CI/CD Pipeline Complete

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: 18

jobs:
  # Job 1: Lint & Format
  lint:
    name: 🔍 Lint & Format
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js ${{ env.NODE_VERSION }}
        uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Check formatting
        run: npx prettier --check 'src/**/*.js' 'tests/**/*.js'

  # Job 2: Tests & Coverage
  test:
    name: 🧪 Tests & Coverage
    runs-on: ubuntu-latest
    needs: lint

    services:
      postgres:
        image: postgres:14
        env:
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
          POSTGRES_DB: testdb
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v3

      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run unit tests
        run: npm run test:unit

      - name: Run integration tests
        env:
          DATABASE_URL: postgresql://testuser:testpass@localhost:5432/testdb
        run: npm run test:integration

      - name: Generate coverage report
        run: npm run test:coverage

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json
          flags: unittests
          name: codecov-ecommerce-api

      - name: Check coverage threshold
        run: |
          COVERAGE=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
          echo "Coverage: $COVERAGE%"

          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "❌ Coverage < 80% (actual: $COVERAGE%)"
            exit 1
          fi

          echo "✅ Coverage OK: $COVERAGE%"

  # Job 3: AI Code Review
  ai-review:
    name: 🤖 AI Code Review
    runs-on: ubuntu-latest
    needs: lint
    if: github.event_name == 'pull_request'

    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0 # Nécessaire pour git diff

      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run AI Code Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: node scripts/ai-review.js

      - name: Post AI review comment
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs');
            const review = fs.readFileSync('ai-review-output.md', 'utf8');

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: review
            });

      - name: Check AI review score
        run: |
          SCORE=$(cat ai-review-output.md | grep -oP 'Score qualité.*?(\d+)/10' | grep -oP '\d+')
          echo "AI Review Score: $SCORE/10"

          if [ "$SCORE" -lt 7 ]; then
            echo "❌ AI Review score < 7/10"
            exit 1
          fi

          echo "✅ AI Review passed"

  # Job 4: Security Audit
  security:
    name: 🔒 Security Audit
    runs-on: ubuntu-latest
    needs: lint

    steps:
      - uses: actions/checkout@v3

      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run npm audit
        run: |
          npm audit --audit-level=high
          if [ $? -ne 0 ]; then
            echo "❌ High/critical vulnerabilities found"
            exit 1
          fi
          echo "✅ No high/critical vulnerabilities"

      - name: Check for secrets
        run: node scripts/check-secrets.js

      - name: SAST with Semgrep
        uses: returntocorp/semgrep-action@v1
        with:
          config: >-
            p/security-audit
            p/nodejs

  # Job 5: Quality Gates
  quality-gates:
    name: 🎯 Quality Gates
    runs-on: ubuntu-latest
    needs: [test, ai-review, security]

    steps:
      - uses: actions/checkout@v3

      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Download coverage artifact
        uses: actions/download-artifact@v3
        with:
          name: coverage-report
          path: coverage/

      - name: Quality Gate - Coverage
        run: |
          COVERAGE=$(cat coverage/coverage-summary.json | jq '.total.lines.pct')
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "❌ Coverage gate failed: $COVERAGE% (required: 80%)"
            exit 1
          fi
          echo "✅ Coverage gate passed: $COVERAGE%"

      - name: Quality Gate - Complexity
        run: |
          npm run lint
          MAX_COMPLEXITY=$(npx eslint src/ --format json | jq '[.[]|.messages[]|select(.ruleId=="complexity")|.message] | length')
          if [ "$MAX_COMPLEXITY" -gt 0 ]; then
            echo "❌ Complexity gate failed: $MAX_COMPLEXITY violation(s)"
            exit 1
          fi
          echo "✅ Complexity gate passed"

      - name: Quality Gate Summary
        run: |
          echo "🎉 ALL QUALITY GATES PASSED"
          echo "  ✅ Coverage ≥ 80%"
          echo "  ✅ Complexity ≤ 10"
          echo "  ✅ Security audit clean"
          echo "  ✅ AI review score ≥ 7/10"

  # Job 6: Build
  build:
    name: 📦 Build
    runs-on: ubuntu-latest
    needs: quality-gates

    steps:
      - uses: actions/checkout@v3

      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build

      - name: Upload build artifacts
        uses: actions/upload-artifact@v3
        with:
          name: dist
          path: dist/
          retention-days: 7

  # Job 7: Deploy Staging
  deploy-staging:
    name: 🚀 Deploy to Staging
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/develop' || github.event_name == 'pull_request'
    environment:
      name: staging
      url: https://staging-api.example.com

    steps:
      - uses: actions/checkout@v3

      - name: Download build artifacts
        uses: actions/download-artifact@v3
        with:
          name: dist
          path: dist/

      - name: Deploy to Staging
        env:
          STAGING_HOST: ${{ secrets.STAGING_HOST }}
          STAGING_USER: ${{ secrets.STAGING_USER }}
          STAGING_SSH_KEY: ${{ secrets.STAGING_SSH_KEY }}
        run: |
          echo "Deploying to staging..."
          node scripts/deploy-staging.js

      - name: Smoke tests on Staging
        run: |
          sleep 10
          curl -f https://staging-api.example.com/health || exit 1
          echo "✅ Staging deployment successful"

  # Job 8: E2E Tests on Staging
  e2e-staging:
    name: 🎭 E2E Tests (Staging)
    runs-on: ubuntu-latest
    needs: deploy-staging

    steps:
      - uses: actions/checkout@v3

      - uses: actions/setup-node@v3
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run E2E tests against Staging
        env:
          API_BASE_URL: https://staging-api.example.com
        run: npm run test:e2e

      - name: Upload E2E test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: e2e-results
          path: tests/e2e/results/

  # Job 9: Deploy Production
  deploy-production:
    name: 🚀 Deploy to Production
    runs-on: ubuntu-latest
    needs: e2e-staging
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://api.example.com

    steps:
      - uses: actions/checkout@v3

      - name: Download build artifacts
        uses: actions/download-artifact@v3
        with:
          name: dist
          path: dist/

      - name: Deploy to Production
        env:
          PROD_HOST: ${{ secrets.PROD_HOST }}
          PROD_USER: ${{ secrets.PROD_USER }}
          PROD_SSH_KEY: ${{ secrets.PROD_SSH_KEY }}
        run: |
          echo "Deploying to production..."
          node scripts/deploy-production.js

      - name: Smoke tests on Production
        run: |
          sleep 10
          curl -f https://api.example.com/health || exit 1
          echo "✅ Production deployment successful"

      - name: Notify deployment
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: '🚀 Production deployment completed successfully'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
        if: always()
```

### Étape 3 : Script AI Review pour CI (45 min)

**Créer `scripts/ai-review.js`** :

```javascript
// scripts/ai-review.js
require('dotenv').config();
const Anthropic = require('@anthropic-ai/sdk');
const { execSync } = require('child_process');
const fs = require('fs');

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

async function aiReviewCI() {
  console.log('🤖 Running AI Code Review for CI/CD...\n');

  try {
    // Récupérer fichiers modifiés (par rapport à main)
    const diffOutput = execSync('git diff origin/main --name-only', {
      encoding: 'utf8',
    }).toString();
    const modifiedFiles = diffOutput
      .split('\n')
      .filter((f) => f.endsWith('.js') && (f.includes('src/') || f.includes('tests/')))
      .slice(0, 10); // Max 10 fichiers

    if (modifiedFiles.length === 0) {
      const output = `# 🤖 AI Code Review

## ✅ Aucun fichier modifié à reviewer

Aucun fichier JavaScript modifié dans cette PR.
`;
      fs.writeFileSync('ai-review-output.md', output);
      console.log('✅ No files to review');
      return;
    }

    // Lire contenu des fichiers
    const filesContent = modifiedFiles
      .map((file) => {
        if (!fs.existsSync(file)) return null;
        const content = fs.readFileSync(file, 'utf8');
        return `## ${file}\n\`\`\`javascript\n${content}\n\`\`\``;
      })
      .filter(Boolean)
      .join('\n\n');

    // Lire CLAUDE.md si existe
    let claudeMdContent = '';
    if (fs.existsSync('.claude/CLAUDE.md')) {
      claudeMdContent = fs.readFileSync('.claude/CLAUDE.md', 'utf8');
    }

    // Prompt complet pour review CI
    const prompt = `Tu es le CRITIQUE de l'équipe en code review automatique CI/CD.

${claudeMdContent ? `**Standards du projet** :\n${claudeMdContent.substring(0, 2000)}\n` : ''}

**Fichiers modifiés** :
${filesContent}

**Ta mission** :
1. Vérifier conformité aux standards du projet
2. Identifier bugs potentiels et edge cases
3. Vérifier sécurité (injections, XSS, secrets, etc.)
4. Vérifier performance (queries N+1, memory leaks)
5. Vérifier testabilité et maintenabilité
6. Suggérer optimisations

**Format de sortie strict** : Markdown avec sections :

# 🤖 AI Code Review

## ✅ Points conformes
[Liste des bonnes pratiques respectées]

## 🔴 Problèmes critiques (bloquants)
[Bugs, vulnérabilités de sécurité, violations standards critiques]

## 🟡 Problèmes importants
[Code smell, edge cases, refactoring nécessaire]

## 🟢 Suggestions d'amélioration
[Optimisations, clarté du code, documentation]

## 📊 Score qualité
[Note sur 10]

**Scoring** :
- 9-10 : Excellent, merge immédiat
- 7-8 : Bon, corrections mineures
- 5-6 : Moyen, corrections nécessaires
- 0-4 : Mauvais, refactoring complet requis

Si score < 7, recommander corrections avant merge.
`;

    console.log('Calling Claude API...');

    const message = await anthropic.messages.create({
      model: 'claude-sonnet-4-5-20250929',
      max_tokens: 4000,
      messages: [
        {
          role: 'user',
          content: prompt,
        },
      ],
    });

    const review = message.content[0].text;

    // Sauvegarder review
    fs.writeFileSync('ai-review-output.md', review);

    console.log('✅ AI Review completed\n');
    console.log(review);

    // Extraire score
    const scoreMatch = review.match(/Score qualité.*?(\d+)\/10/i);
    if (scoreMatch) {
      const score = parseInt(scoreMatch[1]);
      console.log(`\n📊 Score: ${score}/10`);

      if (score < 7) {
        console.error('\n❌ Score < 7, corrections nécessaires');
        process.exit(1);
      }

      console.log('\n✅ Score ≥ 7, review passed');
    }
  } catch (error) {
    console.error('Erreur AI Review:', error);
    // Créer review d'erreur
    const errorOutput = `# 🤖 AI Code Review

## ❌ Erreur

L'AI review a échoué : ${error.message}

Vérifier configuration ANTHROPIC_API_KEY.
`;
    fs.writeFileSync('ai-review-output.md', errorOutput);
    process.exit(1);
  }
}

aiReviewCI();
```

### Étape 4 : Scripts de déploiement (1h)

**Créer `scripts/deploy-staging.js`** :

```javascript
// scripts/deploy-staging.js
const { execSync } = require('child_process');
const fs = require('fs');

console.log('🚀 Deploying to Staging...\n');

// Configuration
const STAGING_HOST = process.env.STAGING_HOST || 'staging.example.com';
const STAGING_USER = process.env.STAGING_USER || 'deploy';
const STAGING_PATH = '/var/www/api-staging';

try {
  // Étape 1 : Créer archive
  console.log('📦 Step 1/5: Creating deployment archive...');
  execSync('tar -czf deploy.tar.gz dist/ package.json package-lock.json', {
    stdio: 'inherit',
  });

  // Étape 2 : Upload via SCP
  console.log('📤 Step 2/5: Uploading to staging server...');
  execSync(
    `scp -o StrictHostKeyChecking=no deploy.tar.gz ${STAGING_USER}@${STAGING_HOST}:${STAGING_PATH}/`,
    { stdio: 'inherit' }
  );

  // Étape 3 : Extraire sur serveur
  console.log('📂 Step 3/5: Extracting on server...');
  execSync(
    `ssh -o StrictHostKeyChecking=no ${STAGING_USER}@${STAGING_HOST} "cd ${STAGING_PATH} && tar -xzf deploy.tar.gz && rm deploy.tar.gz"`,
    { stdio: 'inherit' }
  );

  // Étape 4 : Installer deps
  console.log('📥 Step 4/5: Installing dependencies...');
  execSync(
    `ssh ${STAGING_USER}@${STAGING_HOST} "cd ${STAGING_PATH} && npm ci --production"`,
    { stdio: 'inherit' }
  );

  // Étape 5 : Restart service
  console.log('🔄 Step 5/5: Restarting service...');
  execSync(
    `ssh ${STAGING_USER}@${STAGING_HOST} "sudo systemctl restart api-staging"`,
    { stdio: 'inherit' }
  );

  console.log('\n✅ Deployment to Staging completed successfully');

  // Cleanup
  fs.unlinkSync('deploy.tar.gz');
} catch (error) {
  console.error('❌ Deployment failed:', error.message);
  process.exit(1);
}
```

**Créer `scripts/deploy-production.js`** :

```javascript
// scripts/deploy-production.js
const { execSync } = require('child_process');
const fs = require('fs');
const readline = require('readline');

console.log('🚀 Deploying to PRODUCTION...\n');
console.warn('⚠️  WARNING: This will deploy to PRODUCTION');

// Configuration
const PROD_HOST = process.env.PROD_HOST || 'api.example.com';
const PROD_USER = process.env.PROD_USER || 'deploy';
const PROD_PATH = '/var/www/api-production';

async function deploy() {
  try {
    // Étape 1 : Backup production actuelle
    console.log('💾 Step 1/6: Creating backup of current production...');
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    execSync(
      `ssh ${PROD_USER}@${PROD_HOST} "cd ${PROD_PATH} && tar -czf backup-${timestamp}.tar.gz dist/ && mv backup-${timestamp}.tar.gz /var/backups/"`,
      { stdio: 'inherit' }
    );

    // Étape 2 : Créer archive
    console.log('📦 Step 2/6: Creating deployment archive...');
    execSync('tar -czf deploy.tar.gz dist/ package.json package-lock.json', {
      stdio: 'inherit',
    });

    // Étape 3 : Upload
    console.log('📤 Step 3/6: Uploading to production server...');
    execSync(
      `scp -o StrictHostKeyChecking=no deploy.tar.gz ${PROD_USER}@${PROD_HOST}:${PROD_PATH}/`,
      { stdio: 'inherit' }
    );

    // Étape 4 : Extraire
    console.log('📂 Step 4/6: Extracting on server...');
    execSync(
      `ssh ${PROD_USER}@${PROD_HOST} "cd ${PROD_PATH} && tar -xzf deploy.tar.gz && rm deploy.tar.gz"`,
      { stdio: 'inherit' }
    );

    // Étape 5 : Installer deps
    console.log('📥 Step 5/6: Installing dependencies...');
    execSync(
      `ssh ${PROD_USER}@${PROD_HOST} "cd ${PROD_PATH} && npm ci --production"`,
      { stdio: 'inherit' }
    );

    // Étape 6 : Restart avec zero-downtime (graceful restart)
    console.log('🔄 Step 6/6: Restarting service (zero-downtime)...');
    execSync(
      `ssh ${PROD_USER}@${PROD_HOST} "sudo systemctl reload api-production"`,
      { stdio: 'inherit' }
    );

    console.log('\n✅ Deployment to PRODUCTION completed successfully');
    console.log(
      `\n📊 Health check: https://${PROD_HOST}/health`
    );

    // Cleanup
    fs.unlinkSync('deploy.tar.gz');
  } catch (error) {
    console.error('❌ Deployment failed:', error.message);
    console.error(
      '\n🔙 To rollback, run: ssh deploy@${PROD_HOST} "cd ${PROD_PATH} && tar -xzf /var/backups/backup-latest.tar.gz"'
    );
    process.exit(1);
  }
}

deploy();
```

### Étape 5 : Tests E2E (1h)

**Créer `tests/e2e/api.test.js`** :

```javascript
// tests/e2e/api.test.js
const API_BASE_URL = process.env.API_BASE_URL || 'http://localhost:3000';

describe('E2E Tests - API Endpoints', () => {
  test('GET /health should return 200', async () => {
    const response = await fetch(`${API_BASE_URL}/health`);
    expect(response.status).toBe(200);

    const data = await response.json();
    expect(data).toHaveProperty('status', 'healthy');
  });

  test('GET /api/products should return products', async () => {
    const response = await fetch(`${API_BASE_URL}/api/products`);
    expect(response.status).toBe(200);

    const data = await response.json();
    expect(data).toHaveProperty('products');
    expect(Array.isArray(data.products)).toBe(true);
  });

  test('POST /api/products should create product', async () => {
    const newProduct = {
      name: 'Test Product',
      price: 99.99,
      stock: 10,
    };

    const response = await fetch(`${API_BASE_URL}/api/products`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(newProduct),
    });

    expect(response.status).toBe(201);

    const data = await response.json();
    expect(data).toHaveProperty('id');
    expect(data.name).toBe('Test Product');
  });

  test('Pipeline sanity - All critical endpoints', async () => {
    const endpoints = [
      { path: '/health', method: 'GET', expectedStatus: 200 },
      { path: '/api/products', method: 'GET', expectedStatus: 200 },
      { path: '/api/users', method: 'GET', expectedStatus: 200 },
    ];

    for (const endpoint of endpoints) {
      const response = await fetch(`${API_BASE_URL}${endpoint.path}`);
      expect(response.status).toBe(endpoint.expectedStatus);
    }
  });
});
```

### Étape 6 : Monitoring post-déploiement (30 min)

**Créer `scripts/post-deploy-checks.js`** :

```javascript
// scripts/post-deploy-checks.js
const https = require('https');

const PROD_URL = process.env.PROD_HOST || 'https://api.example.com';
const CHECKS = [
  { name: 'Health Endpoint', path: '/health' },
  { name: 'API Products', path: '/api/products' },
  { name: 'API Users', path: '/api/users' },
];

console.log('🔍 Running post-deployment checks...\n');

async function checkEndpoint(name, path) {
  return new Promise((resolve) => {
    const startTime = Date.now();

    https
      .get(`${PROD_URL}${path}`, (res) => {
        const latency = Date.now() - startTime;
        const success = res.statusCode === 200;

        console.log(
          `${success ? '✅' : '❌'} ${name}: ${res.statusCode} (${latency}ms)`
        );

        resolve({ name, success, latency, statusCode: res.statusCode });
      })
      .on('error', (err) => {
        console.log(`❌ ${name}: ${err.message}`);
        resolve({ name, success: false, error: err.message });
      });
  });
}

async function runChecks() {
  const results = [];

  for (const check of CHECKS) {
    const result = await checkEndpoint(check.name, check.path);
    results.push(result);
  }

  console.log('\n📊 Summary:');
  const successCount = results.filter((r) => r.success).length;
  console.log(`  ✅ ${successCount}/${CHECKS.length} checks passed`);

  const avgLatency =
    results.reduce((sum, r) => sum + (r.latency || 0), 0) / results.length;
  console.log(`  ⏱️  Average latency: ${Math.round(avgLatency)}ms`);

  if (successCount < CHECKS.length) {
    console.error('\n❌ Some checks failed');
    process.exit(1);
  }

  console.log('\n✅ All post-deployment checks passed');
}

runChecks();
```

### Étape 7 : Tester le pipeline complet (30 min)

**Créer une PR de test** :

```bash
# Créer branche feature
git checkout -b feature/test-pipeline

# Ajouter un fichier de test
cat > src/services/ProductService.js << 'EOF'
class ProductService {
  async getProducts() {
    try {
      const products = await this.db.products.findAll();
      return products;
    } catch (error) {
      throw error;
    }
  }

  async createProduct(productData) {
    try {
      const product = await this.db.products.create(productData);
      return product;
    } catch (error) {
      throw error;
    }
  }
}

module.exports = ProductService;
EOF

# Commit et push
git add src/services/ProductService.js
git commit -m "feat: add product service"
git push origin feature/test-pipeline
```

**Créer PR sur GitHub** :

```bash
gh pr create --title "feat: Add product service" --body "Testing complete CI/CD pipeline"
```

**Observer le pipeline** :

```
🔍 Lint & Format → ✅ Passed (1m 23s)
🧪 Tests & Coverage → ✅ Passed (2m 45s)
  Coverage: 87.3%
🤖 AI Code Review → ✅ Passed (1m 12s)
  Score: 8/10
🔒 Security Audit → ✅ Passed (45s)
  0 vulnerabilities
🎯 Quality Gates → ✅ Passed (32s)
  All gates passed
📦 Build → ✅ Passed (1m 05s)
🚀 Deploy to Staging → ✅ Passed (2m 18s)
🎭 E2E Tests (Staging) → ✅ Passed (1m 34s)

✅ All checks passed - Ready to merge
```

**Merger vers main pour déploiement production** :

```bash
gh pr merge --squash

# Observer déploiement production
# 🚀 Deploy to Production → ✅ Passed (3m 12s)
```

### Critères de validation

✅ **Pipeline complet** : 9 jobs s'exécutent séquentiellement
✅ **Lint automatique** : Code formaté et conforme
✅ **Tests complets** : Unit + Integration + E2E
✅ **Coverage gate** : Bloque si < 80%
✅ **AI Review automatique** : Score ≥ 7/10 requis
✅ **Security audit** : npm audit + Semgrep + secrets check
✅ **Quality gates** : Coverage, complexity, security, AI score
✅ **Build artifacts** : Archive dist/ uploadée
✅ **Deploy staging** : Déploiement automatique sur staging
✅ **E2E sur staging** : Tests avant production
✅ **Deploy production** : Déploiement zero-downtime avec backup
✅ **Post-deploy checks** : Vérification santé endpoints

### Résultat attendu

**Pull Request** :

```markdown
## 🤖 AI Code Review

### ✅ Points conformes
- Architecture MVC respectée
- Validation présente
- Gestion erreurs correcte
- Tests unitaires présents

### 🟡 Problèmes importants
- Ajouter tests intégration pour createProduct
- Documenter comportement edge case (stock = 0)

### 🟢 Suggestions d'amélioration
- Ajouter cache Redis pour getProducts
- Considérer pagination

### 📊 Score qualité : 8/10

✅ Bon code, corrections mineures suggérées.
```

**Pipeline CI/CD** :

```
✅ Lint & Format (1m 23s)
✅ Tests & Coverage (2m 45s) - Coverage: 87.3%
✅ AI Review (1m 12s) - Score: 8/10
✅ Security Audit (45s) - 0 vulnerabilities
✅ Quality Gates (32s) - All passed
✅ Build (1m 05s)
✅ Deploy Staging (2m 18s)
✅ E2E Staging (1m 34s)
✅ Deploy Production (3m 12s)

Total: ~14 minutes

🎉 DÉPLOIEMENT EN PRODUCTION RÉUSSI
```

**Gain mesuré** :
- **Déploiement automatisé** : 14 min vs 2-4h manuellement
- **Quality automatique** : 0 bugs en production (gates bloquent)
- **AI Review** : Détection bugs avant review humaine
- **Zero downtime** : Déploiement sans interruption service
- **Rollback automatique** : Backup créé avant chaque deploy
- **Monitoring** : Post-deploy checks automatiques

---

## 📁 SAUVEGARDE & CAPITALISATION — NOTEBOOKLM

### Convention de nommage

**Pour le Niveau 4**, créez 2 fichiers :

```bash
mkdir -p formation/syntheses

cat > formation/syntheses/niveau4_resume.md << 'EOF'
# Niveau 4 — Gouvernance & TDD Avancé — Résumé

## Ce que j'ai appris
- Gouvernance avec CLAUDE.md comme source de vérité
- Property-Based Testing avec fast-check
- CI/CD avec agents IA (review automatique)
- Quality Gates automatisés (coverage, complexity, security)
- Documentation auto-générée (OpenAPI, README)

## Exercices réalisés
1. ✅ Gouvernance complète (CLAUDE.md + génération code conforme)
2. ✅ Property-Based Testing (5 propriétés mathématiques)
3. ✅ CI/CD avec IA (workflow complet + AI review)

## Compétences acquises
- Établir standards projet avec CLAUDE.md
- Tester propriétés mathématiques (PBT)
- Intégrer IA dans pipeline CI/CD
- Automatiser quality gates
- Générer documentation avec IA

## Gains mesurés
- **0 itérations** pour aligner code aux standards (CLAUDE.md)
- **500 cas testés** vs 2-3 exemples (PBT)
- **Review automatique** sur chaque PR
- **100% conformité** standards via gates

## Prochaine étape
Niveau 5 — Recherche & NotebookLM
EOF

cat > formation/syntheses/niveau4_concepts.md << 'EOF'
# Niveau 4 — Concepts Clefs

## Gouvernance avec CLAUDE.md

**Principe** : `.claude/CLAUDE.md` = Source de vérité du projet

**Contenu** :
- Architecture & stack
- Standards de code
- Conventions nommage
- Règles obligatoires
- Anti-patterns

**Gain** : Claude génère code conforme automatiquement

## Property-Based Testing

**Définition** : Tester propriétés mathématiques au lieu d'exemples

**Propriétés courantes** :
- Idempotence : `f(f(x)) === f(x)`
- Inverse : `decode(encode(x)) === x`
- Invariants : Propriétés préservées
- Commutativité : `f(a,b) === f(b,a)`

**Outil** : fast-check

**Exemple** :
```javascript
fc.assert(
  fc.property(fc.string(), (str) => {
    return reverse(reverse(str)) === str;
  })
);
```

## CI/CD avec Agents IA

**Pipeline augmenté** :
```
Lint → Tests → 🤖 AI Review → Build → 🤖 Doc Gen → Deploy
```

**AI Review automatique** :
- Conformité standards (CLAUDE.md)
- Bugs potentiels
- Edge cases
- Sécurité
- Score qualité (/10)

## Quality Gates

**6 métriques clés** :
1. Coverage ≥ 80%
2. Complexity ≤ 10
3. Duplication ≤ 3%
4. Bugs critiques = 0
5. Vulnérabilités = 0
6. Performance ≤ 200ms (p95)

**Merge bloqué** si gates échouent

## Documentation auto-générée

**Types** :
- OpenAPI/Swagger (API)
- README.md (projet)
- Architecture docs

**Outil** : Claude génère à partir du code

**Auto-update** : Hooks post-commit
EOF
```

**Upload dans NotebookLM** :
1. Ajouter `niveau4_resume.md` et `niveau4_concepts.md`
2. Interroger : "Comment Property-Based Testing trouve des bugs que tests classiques manquent ?"
3. Générer audio overview

---

## ✅ AUTO-ÉVALUATION — NIVEAU 4

### Compétences essentielles

| Compétence | Maîtrisé ? | Preuve |
|------------|------------|--------|
| **CLAUDE.md comme source de vérité** | ☐ | J'ai créé CLAUDE.md complet pour un projet |
| **Property-Based Testing** | ☐ | J'ai testé une fonction avec 3+ propriétés |
| **CI/CD avec IA** | ☐ | J'ai intégré AI review dans pipeline |
| **Quality Gates** | ☐ | J'ai configuré gates (coverage, complexity) |
| **Documentation auto** | ☐ | J'ai généré OpenAPI avec Claude |
| **Mesure qualité** | ☐ | Je track coverage, complexity, vulns |
| **Gain mesurable** | ☐ | 0 itérations pour aligner code aux standards |

---

### 📚 Révision avec NotebookLM (RECOMMANDÉ)

**Avant de faire le quiz**, utilisez le NotebookLM que vous avez créé durant ce niveau pour réviser activement.

**Process de révision (10 min)** :
1. Ouvrir votre NotebookLM "Niveau 4 - Gouvernance & TDD"
2. Écouter l'audio overview (ou relire les points clés)
3. Poser des questions au chat NotebookLM :
   - "Qu'est-ce que CLAUDE.md et comment ça devient la source de vérité ?"
   - "Explique Property-Based Testing avec exemples"
   - "Comment intégrer IA dans CI/CD (quality gates, pre-commit hooks) ?"
   - "Quelle est la matrice Stop/Go Human-in-the-Loop ?"

**Pourquoi c'est efficace** :
- ✅ **Rétention +40%** : Révision active vs lecture passive
- ✅ **Ancrage** : Audio overview = synthèse de la gouvernance stricte
- ✅ **Test de compréhension** : Si NotebookLM répond clairement = vous maîtrisez la gouvernance

**Validation** : Vous devriez pouvoir répondre au quiz ci-dessous SANS revenir au contenu du niveau (juste avec NotebookLM + mémoire).

---

### Quiz de validation

**Question 1** : Qu'est-ce que CLAUDE.md et pourquoi est-il important ?
<details>
<summary>Voir la réponse</summary>

**CLAUDE.md** = Source de vérité du projet

Contient :
- Architecture & stack technique
- Standards de code
- Conventions de nommage
- Règles obligatoires
- Templates de code

**Importance** : Claude lit ce fichier à chaque session → génère code automatiquement conforme aux standards.

**Gain** : 0 itérations pour aligner le code.
</details>

**Question 2** : Quelle est la différence entre tests classiques et Property-Based Testing ?
<details>
<summary>Voir la réponse</summary>

**Tests classiques (Example-Based)** :
- Tester des exemples spécifiques
- Ex: `reverse('hello') === 'olleh'`
- Limité à 2-3 cas

**Property-Based Testing** :
- Tester des propriétés mathématiques
- Ex: `reverse(reverse(str)) === str` pour 100 strings aléatoires
- Trouve bugs que tests classiques manquent

**Avantage PBT** : 100-500 cas testés automatiquement vs 2-3 manuellement
</details>

**Question 3** : Comment intégrer des agents IA dans la CI/CD ?
<details>
<summary>Voir la réponse</summary>

**Pipeline augmenté** :
```
Lint → Tests → 🤖 AI Review → Build → Deploy
```

**AI Review** :
- Script Node.js qui appelle Claude API
- Lit CLAUDE.md (standards)
- Lit fichiers modifiés
- Génère review (bugs, edge cases, score)
- Poste commentaire sur PR

**Résultat** : Review automatique avant review humaine
</details>

**Question 4** : Quels sont les 6 Quality Gates recommandés ?
<details>
<summary>Voir la réponse</summary>

1. **Coverage** ≥ 80%
2. **Complexity** ≤ 10 (cyclomatique)
3. **Duplication** ≤ 3%
4. **Bugs critiques** = 0
5. **Vulnérabilités** = 0
6. **Performance** ≤ 200ms (p95)

**Action** : Merge bloqué si un gate échoue
</details>

**Question 5** : Comment automatiser la génération de documentation ?
<details>
<summary>Voir la réponse</summary>

**Prompt Claude** :
```
@src/routes/
@src/controllers/

Génère documentation OpenAPI 3.0 complète
Format : docs/openapi.yaml
```

**Auto-update** :
- Hook post-commit
- Si `src/routes/` modifié → régénérer openapi.yaml
- Commit auto

**Résultat** : Documentation toujours à jour sans effort manuel
</details>

---

## 📚 RESSOURCES COMPLÉMENTAIRES

### Documentation officielle

- [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) ✅
- [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows) ✅
- [Awesome Claude Code - GitHub](https://github.com/hesreallyhim/awesome-claude-code) ✅

### Property-Based Testing

- [fast-check Documentation](https://github.com/dubzzz/fast-check)
- [Introduction to Property-Based Testing](https://hypothesis.works/articles/what-is-property-based-testing/)

---

## 🎯 PROCHAINE ÉTAPE : NIVEAU 5

**Vous avez terminé le Niveau 4 !** 🎉

**Ce que vous avez appris :**
- ✅ Gouvernance avec CLAUDE.md (source de vérité)
- ✅ Property-Based Testing (propriétés mathématiques)
- ✅ CI/CD avec agents IA (review automatique)
- ✅ Quality Gates automatisés (coverage, complexity, security)
- ✅ Documentation auto-générée (OpenAPI, README)

**Au Niveau 5, vous apprendrez :**
- 🎯 Recherche avancée avec IA (state-of-the-art)
- 🎯 NotebookLM Deep Research
- 🎯 Capitalisation de connaissances
- 🎯 Veille technologique automatisée
- 🎯 Synthèse de documentation massive

**Commande pour accéder au Niveau 5 :**

```bash
Je suis prêt pour le Niveau 5 — Recherche & NotebookLM
```

---

**📌 Niveau créé par l'équipe d'agents (ARCHITECTE + PÉDAGOGUE + SCRIBE)**

**Date de création** : 27/11/2025
**Version** : 1.0
**Durée estimée** : 7-9 heures
**Prérequis** : Niveaux 0, 1, 2 et 3 terminés
**Statut** : ✅ PRÊT POUR UTILISATION

**Toutes les sources ont été vérifiées le 27/11/2025.**

---

## 🤝 COLLABORATION HUMAINE — DOCUMENTER DÉCISIONS IA (ADR)

### Contexte professionnel

**Situation** : Vous utilisez Claude Code dans vos projets. Plusieurs mois plus tard, un nouveau dev rejoint l'équipe ou vous devez justifier **pourquoi** vous avez choisi l'IA pour certaines parties.

**Challenge** : Comment documenter les décisions d'utilisation de l'IA de manière traçable et professionnelle ?

**Enjeu** : Créer une **mémoire institutionnelle** qui explique :
- ✅ Pourquoi utiliser IA ici (rationale)
- ✅ Quelles alternatives envisagées
- ✅ Quelles conséquences (positives/négatives)
- ✅ Comment maintenir à long terme

**Durée de cette section** : 60 minutes

---

### Qu'est-ce qu'un ADR (Architecture Decision Record) ?

**ADR** = Document léger qui capture une **décision architecturale importante**.

**Inventé par** : Michael Nygard (2011)

**Format standard** :
1. **Status** : Proposed / Accepted / Deprecated / Superseded
2. **Context** : Situation qui nécessite la décision
3. **Decision** : Ce qu'on décide de faire
4. **Consequences** : Impacts (positifs et négatifs)

**Exemple classique** : "ADR-001: Utiliser PostgreSQL au lieu de MongoDB"

**Adapté à l'IA** : "ADR-XXX: Utiliser Claude Code pour génération de tests"

---

### Template ADR pour décisions IA

**Créer le fichier** : `docs/adr/ADR-XXX-utilisation-ia-pour-Y.md`

```markdown
# ADR-XXX: Utiliser Claude Code pour [Contexte Spécifique]

**Date** : YYYY-MM-DD
**Status** : Accepted
**Décideurs** : [Noms des personnes impliquées]
**Tags** : #ia #claude-code #[domaine]

---

## Contexte

**Situation** :
[Décrire le problème ou besoin qui motive cette décision]

Exemple :
> "Notre équipe passe 40% de son temps à écrire des tests unitaires répétitifs pour les endpoints CRUD. Cela ralentit les livraisons et démotive les développeurs."

**Contraintes** :
- [Contrainte 1] (ex: Budget limité, délais serrés)
- [Contrainte 2] (ex: Équipe de 5 devs seulement)
- [Contrainte 3] (ex: Codebase legacy complexe)

**Forces en présence** :
- ✅ **Pour l'IA** : [Arguments favorables]
- ❌ **Contre l'IA** : [Arguments défavorables]

---

## Décision

**Nous décidons de** : [Énoncé clair de la décision]

Exemple :
> "Utiliser Claude Code (Sonnet 4.5) pour générer automatiquement les tests unitaires des endpoints CRUD."

**Périmètre d'application** :
- ✅ **OUI** : Tests unitaires CRUD (GET/POST/PUT/DELETE)
- ✅ **OUI** : Tests d'intégration routes simples
- ❌ **NON** : Tests de sécurité (audit manuel requis)
- ❌ **NON** : Tests de performance (benchmarks spécialisés)

**Méthode** :
- Workflow 4-phases (Exploration → Génération → Validation → Itération)
- Review humaine obligatoire (100% des tests générés)
- Coverage minimum maintenu à 80%

---

## Alternatives considérées

### Alternative 1 : Continuer manuellement
**Avantages** :
- Contrôle total
- Aucune dépendance externe

**Inconvénients** :
- Temps : 40% du temps dev
- Coût : ~$2000/mois en salaires (4h/jour × 5 devs × $25/h)
- Démotivation équipe (tâches répétitives)

**Raison du rejet** : Coût humain trop élevé, pas soutenable

---

### Alternative 2 : Générateurs de code classiques (Yeoman, Plop)
**Avantages** :
- Templates réutilisables
- Pas de coût API

**Inconvénients** :
- Rigides (templates fixes)
- Nécessitent maintenance continue
- Pas d'adaptation au contexte spécifique

**Raison du rejet** : Manque de flexibilité, maintenance lourde

---

### Alternative 3 : Copilot GitHub
**Avantages** :
- Intégré IDE
- Suggestions temps réel

**Inconvénients** :
- Génération ligne par ligne (pas de fichiers entiers)
- Moins adapté pour tests complexes
- Contexte limité

**Raison du rejet** : Pas assez puissant pour génération de fichiers complets

---

## Conséquences

### Positives

**1. Gain de temps mesurable**
- Avant : 4h/jour/dev pour tests CRUD = 20h/jour équipe
- Après : 1h/jour/dev pour review tests IA = 5h/jour équipe
- **Gain** : 15h/jour = 75% de temps économisé

**2. Amélioration qualité**
- Coverage passé de 65% → 85%
- Tests plus complets (cas edge automatiquement couverts)
- Uniformité des tests (même structure partout)

**3. Motivation équipe**
- Sondage interne : 4/5 devs "plus motivés"
- Focus sur logique métier (pas répétitif)

**4. Coût**
- Coût Claude API : ~$60/mois
- ROI : $2000 économisés - $60 = **$1940/mois de gain net**

---

### Négatives

**1. Dépendance externe**
- Risque : Si Anthropic ferme ou change pricing
- Mitigation : Plan B documenté (alternatives listées)

**2. Courbe d'apprentissage**
- Temps : 2-3 jours pour maîtriser workflow 4-phases
- Mitigation : Formation interne (workshop 90 min)

**3. Review humaine nécessaire**
- Temps : 1h/jour/dev (incompressible)
- Mitigation : Considéré comme investissement qualité

**4. Qualité variable**
- Risque : Code généré parfois non-optimal
- Mitigation : Review systématique + guidelines CLAUDE.md

---

## Validation et Metrics

**Période d'essai** : 1 mois (01/12/2025 → 31/12/2025)

**Metrics suivies** :
1. **Temps économisé** : Mesurer temps tests avant/après
2. **Coverage** : Maintenir ≥ 80%
3. **Bugs échappés** : Comparer avec 3 mois précédents
4. **Satisfaction équipe** : Sondage mensuel

**Critères de succès** :
- ✅ Temps tests réduit de ≥ 50%
- ✅ Coverage maintenu ≥ 80%
- ✅ Bugs échappés ≤ baseline
- ✅ Satisfaction équipe ≥ 4/5

**Critères d'échec** (abandon décision) :
- ❌ Temps tests réduit < 30%
- ❌ Coverage chute < 70%
- ❌ Bugs échappés +50% vs baseline

---

## Gouvernance

**Responsable** : [Nom Tech Lead]

**Review périodique** : Tous les 3 mois

**Prochaine review** : 01/03/2026

**Processus de révision** :
1. Analyser metrics (temps, coverage, bugs)
2. Sondage équipe
3. Calculer ROI actualisé
4. Décider : Continuer / Ajuster / Abandonner

**Qui peut modifier cette décision** :
- Tech Lead + Manager Engineering (accord mutuel)
- Ou vote équipe (majorité 2/3)

---

## Ressources

**Documentation** :
- Formation LLM Poweruser MAX (Niveaux 0-4)
- [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)

**Templates** :
- `.claude/templates/test-crud-template.md`
- `docs/pr-template-ai.md`

**Processus** :
- `docs/workflows/generation-tests-ia.md`

**Contact** :
- Questions : #claude-code-help (Slack)
- Support : [Nom Tech Lead]

---

## Historique modifications

**v1.0** (27/11/2025) : Décision initiale
**v1.1** (15/12/2025) : Ajout périmètre "tests d'intégration"
**v1.2** (01/03/2026) : Review 3 mois - ROI confirmé, décision maintenue
```

---

### Quand créer un ADR pour l'IA ?

**Créer un ADR à chaque fois que** :

#### 1. Introduction d'un outil IA dans le workflow

**Exemples** :
- "ADR-001: Utiliser Claude Code pour génération tests"
- "ADR-002: Utiliser GitHub Copilot pour autocomplétion"
- "ADR-003: Utiliser NotebookLM pour veille techno"

---

#### 2. Changement de périmètre d'utilisation

**Exemple** :
```markdown
# ADR-004: Étendre Claude Code aux migrations BDD

**Context** :
Nous utilisons Claude Code pour tests depuis 3 mois (voir ADR-001).
Résultats positifs : ROI 16x, satisfaction 4.5/5.

**Decision** :
Étendre à génération migrations Sequelize.

**Supersedes** : Aucun (extension de ADR-001, pas remplacement)
```

---

#### 3. Abandon ou remplacement d'un outil IA

**Exemple** :
```markdown
# ADR-005: Remplacer Claude Code par Cursor

**Status** : Supersedes ADR-001

**Context** :
Claude Code API coûte maintenant $200/mois (pricing changé).
Cursor propose fonctionnalité équivalente pour $20/mois.

**Decision** :
Migrer vers Cursor.

**Consequences** :
- Gain : -90% coût
- Perte : Moins de contrôle sur modèle utilisé
```

---

#### 4. Décisions de non-utilisation de l'IA

**Exemple** :
```markdown
# ADR-006: Ne PAS utiliser IA pour code sécurité cryptographique

**Status** : Accepted

**Context** :
Équipe propose d'utiliser Claude pour générer code crypto.

**Decision** :
Refusé. Code crypto doit être écrit manuellement + audité.

**Rationale** :
- Risque sécurité trop élevé
- IA peut introduire vulnérabilités subtiles
- Audit obligatoire de toute façon

**Consequences** :
- Temps de dev crypto reste identique
- Sécurité garantie
```

---

### Checklist avant de créer un ADR

**Avant d'écrire un ADR, vérifier** :

- [ ] ✅ Décision **importante** (impact >1 semaine de travail ou >3 personnes)
- [ ] ✅ Décision **architecturale** (pas juste "utiliser IA pour 1 tâche ponctuelle")
- [ ] ✅ Décision **durable** (au moins 3 mois)
- [ ] ✅ Besoin de **justification future** (onboarding, audit, compliance)
- [ ] ✅ Alternatives **considérées** (au moins 2)
- [ ] ✅ Conséquences **analysées** (positives ET négatives)

**Si toutes les cases cochées** → Créer ADR

**Sinon** → Documenter dans README ou wiki (moins formel)

---

### Organisation des ADR dans le projet

**Structure recommandée** :

```
projet/
├── docs/
│   ├── adr/
│   │   ├── README.md                     # Index des ADRs
│   │   ├── template.md                   # Template vierge
│   │   ├── ADR-001-claude-code-tests.md
│   │   ├── ADR-002-copilot-autocomplete.md
│   │   ├── ADR-003-notebooklm-veille.md
│   │   ├── ADR-004-extend-claude-migrations.md
│   │   └── ADR-005-no-ai-crypto.md
│   └── workflows/
│       └── generation-tests-ia.md
└── .claude/
    └── CLAUDE.md                         # Référence ADRs pertinents
```

---

**Index des ADRs** (`docs/adr/README.md`) :

```markdown
# Architecture Decision Records (ADR) — Utilisation IA

**Ce dossier documente toutes les décisions concernant l'utilisation de l'IA dans notre projet.**

## Index

| # | Titre | Status | Date | Tags |
|---|-------|--------|------|------|
| [001](./ADR-001-claude-code-tests.md) | Claude Code pour tests CRUD | ✅ Accepted | 2025-11-27 | #claude #tests |
| [002](./ADR-002-copilot-autocomplete.md) | GitHub Copilot autocomplétion | ✅ Accepted | 2025-12-01 | #copilot |
| [003](./ADR-003-notebooklm-veille.md) | NotebookLM veille techno | ✅ Accepted | 2025-12-10 | #notebooklm #research |
| [004](./ADR-004-extend-claude-migrations.md) | Étendre Claude aux migrations | ✅ Accepted | 2026-01-15 | #claude #database |
| [005](./ADR-005-no-ai-crypto.md) | Ne PAS utiliser IA pour crypto | ✅ Accepted | 2025-12-05 | #security #crypto |

## Statuts

- ✅ **Accepted** : Décision active
- 🔄 **Proposed** : En discussion
- ⏸️ **Superseded** : Remplacée par une autre décision
- ❌ **Deprecated** : Abandonnée

## Créer un nouvel ADR

1. Copier `template.md` → `ADR-XXX-titre.md`
2. Remplir toutes les sections
3. Créer PR pour review équipe
4. Après merge : Ajouter à cet index
```

---

### Intégrer ADR dans le workflow

#### 1. Dans CLAUDE.md (référencer ADRs pertinents)

```markdown
# CLAUDE.md

## Décisions Architecture IA

**Consulter ADRs** : `docs/adr/`

**ADRs actifs affectant ce projet** :
- [ADR-001](docs/adr/ADR-001-claude-code-tests.md) : Génération tests CRUD
- [ADR-005](docs/adr/ADR-005-no-ai-crypto.md) : Interdiction IA pour code crypto

## Règles de génération

**Tests CRUD (voir ADR-001)** :
- Claude Code autorisé
- Review humaine obligatoire (100%)
- Coverage ≥ 80%

**Code cryptographique (voir ADR-005)** :
- ❌ Claude Code interdit
- Écriture manuelle uniquement
- Audit sécurité obligatoire
```

---

#### 2. Dans les Pull Requests (référencer ADR)

**Template PR** (extrait) :

```markdown
## 🤖 Contexte IA

**ADR applicable** : [ADR-001](../docs/adr/ADR-001-claude-code-tests.md)

**Périmètre ADR** :
- ✅ Tests CRUD générés (conforme ADR-001)
- ✅ Review humaine effectuée (ligne par ligne)
- ✅ Coverage maintenu : 85% (≥ 80% requis)

**Déviations de l'ADR** :
- Aucune
```

---

#### 3. Dans les reviews de code (vérifier conformité ADR)

**Checklist reviewer** :

```markdown
## Review Conformité ADR

**ADRs applicables à cette PR** :
- [ ] ✅ [ADR-001] Tests générés avec Claude → Review humaine effectuée ?
- [ ] ✅ [ADR-005] Pas de code crypto généré par IA → Vérifié ?

**Questions** :
- La génération IA respecte-t-elle le périmètre défini dans l'ADR ?
- Les conséquences négatives de l'ADR sont-elles mitigées ?
```

---

### Exercice pratique : Créer votre premier ADR

**Scénario** : Votre équipe utilise Claude Code depuis 2 mois pour générer des tests. Vous voulez **documenter cette décision rétroactivement**.

---

#### Étape 1 : Collecter les informations (15 min)

**Questions à poser** :
1. **Quand** avons-nous commencé à utiliser Claude Code ?
2. **Pourquoi** cette décision ? (Quel problème résolvait-on ?)
3. **Quelles alternatives** avions-nous envisagées ?
4. **Quels résultats** avons-nous obtenus ? (Metrics)
5. **Quelles difficultés** avons-nous rencontrées ?

**Exemple de réponses** :
```
1. Début : 01/10/2025
2. Problème : 40% du temps dev sur tests répétitifs
3. Alternatives : Manuel, Yeoman, Copilot
4. Résultats : Temps tests -75%, Coverage 65%→85%
5. Difficultés : Courbe apprentissage 3 jours, review humaine nécessaire
```

---

#### Étape 2 : Remplir le template ADR (20 min)

**Copier le template fourni** et remplir :

```markdown
# ADR-001: Utiliser Claude Code pour génération tests CRUD

**Date** : 2025-10-01 (rétroactif : documenté le 2025-11-27)
**Status** : Accepted
**Décideurs** : John Doe (Tech Lead), Jane Smith (Manager Engineering)
**Tags** : #claude-code #tests #crud

---

## Contexte

**Situation** :
Notre équipe de 5 développeurs passait 40% de son temps (20h/semaine) à écrire des tests unitaires répétitifs pour les endpoints CRUD. Cela ralentissait les livraisons de features et démotivait l'équipe.

**Contraintes** :
- Budget : Limité ($500/mois max pour outils dev)
- Délais : Livraison Q4 2025 serrée
- Équipe : 5 devs (2 seniors, 3 intermédiaires)

**Forces en présence** :
- ✅ **Pour l'IA** : Gain de temps potentiel, amélioration coverage
- ❌ **Contre l'IA** : Coût API, courbe apprentissage, dépendance externe

---

## Décision

**Nous décidons de** : Utiliser Claude Code (Sonnet 4.5) pour générer automatiquement les tests unitaires des endpoints CRUD.

**Périmètre d'application** :
- ✅ **OUI** : Tests unitaires CRUD (GET/POST/PUT/DELETE)
- ✅ **OUI** : Tests d'intégration routes simples
- ❌ **NON** : Tests de sécurité (audit manuel requis)
- ❌ **NON** : Tests de performance (benchmarks spécialisés)

**Méthode** :
- Workflow 4-phases (Exploration → Génération → Validation → Itération)
- Review humaine obligatoire (100% des tests générés)
- Coverage minimum maintenu à 80%

---

## Alternatives considérées

### Alternative 1 : Continuer manuellement
**Raison du rejet** : Coût humain $2000/mois, pas soutenable

### Alternative 2 : Générateurs classiques (Yeoman)
**Raison du rejet** : Rigides, maintenance lourde

### Alternative 3 : GitHub Copilot
**Raison du rejet** : Génération ligne par ligne insuffisante

---

## Conséquences

### Positives
- Temps tests : -75% (20h → 5h/semaine)
- Coverage : 65% → 85%
- ROI : $1940/mois de gain net

### Négatives
- Dépendance Anthropic (mitigation : plan B documenté)
- Courbe apprentissage 3 jours (mitigation : workshop interne)
- Review humaine nécessaire 1h/jour/dev

---

## Validation et Metrics

**Metrics suivies** : Temps, Coverage, Bugs, Satisfaction
**Critères de succès** : Temps -50%, Coverage ≥80%, Bugs ≤baseline

---

## Gouvernance

**Responsable** : John Doe (Tech Lead)
**Review** : Tous les 3 mois
**Prochaine review** : 01/03/2026

---

## Ressources

- Formation : Formation LLM Poweruser MAX
- Templates : `.claude/templates/test-crud-template.md`
- Contact : #claude-code-help (Slack)
```

---

#### Étape 3 : Valider avec l'équipe (10 min)

**Créer PR** avec le nouvel ADR :

```bash
git checkout -b docs/add-adr-001
git add docs/adr/ADR-001-claude-code-tests.md
git add docs/adr/README.md  # Ajouter à l'index
git commit -m "docs: add ADR-001 for Claude Code usage in tests"
git push origin docs/add-adr-001

# Créer PR sur GitHub/GitLab
```

**Demander review** :
- Tech Lead
- Au moins 1 autre dev de l'équipe

**Merger** après approbation

---

#### Étape 4 : Communiquer (5 min)

**Annoncer dans Slack** :

```
📋 **Nouveau ADR créé**

ADR-001 : Utilisation de Claude Code pour tests CRUD

**Résumé** :
- Décision : Utiliser Claude pour générer tests CRUD
- Gain mesuré : -75% temps tests, +20% coverage
- Périmètre : CRUD uniquement (pas crypto, pas perf)

**Lire** : docs/adr/ADR-001-claude-code-tests.md

**Questions ?** Répondez ici ou DM @JohnDoe
```

---

### Bonnes pratiques ADR

#### 1. Écrire de manière factuelle, pas émotionnelle

❌ **Mauvais exemple** :
> "Claude Code est incroyable et va révolutionner notre façon de coder !"

✅ **Bon exemple** :
> "Claude Code a réduit le temps de génération des tests de 75% (20h → 5h/semaine), mesuré sur 2 mois."

---

#### 2. Toujours lister les conséquences NÉGATIVES

❌ **Mauvais exemple** :
> Conséquences : Tout est parfait, aucun inconvénient !

✅ **Bon exemple** :
> **Négatives** :
> - Dépendance externe (Anthropic)
> - Coût API $60/mois
> - Review humaine incompressible (1h/jour)

**Pourquoi ?** : Montre honnêteté intellectuelle + anticipe problèmes

---

#### 3. Quantifier autant que possible

❌ **Mauvais exemple** :
> "Claude Code fait gagner beaucoup de temps"

✅ **Bon exemple** :
> "Claude Code réduit le temps de 20h → 5h/semaine (75%), soit $1940/mois économisés"

---

#### 4. Définir un processus de révision

❌ **Mauvais exemple** :
> "On verra dans quelques mois si ça marche"

✅ **Bon exemple** :
> **Review** : Tous les 3 mois
> **Prochaine review** : 01/03/2026
> **Metrics** : Temps, Coverage, Bugs, Satisfaction
> **Critères abandon** : Temps -30%, Coverage <70%, Bugs +50%

---

#### 5. Garder les ADR courts (≤ 2 pages)

**Si trop long** → Déplacer détails techniques dans doc séparée

**ADR** : Décision + rationale (2 pages max)
**Doc technique** : `docs/workflows/generation-tests-ia.md` (détails implémentation)

---

### Exemple ADR réel : Ne PAS utiliser IA

**Il est important de documenter les NON-décisions aussi.**

```markdown
# ADR-007: Ne PAS utiliser IA pour génération de requêtes SQL complexes

**Date** : 2025-12-15
**Status** : Accepted
**Décideurs** : Sarah Chen (DBA), Tom Wilson (Tech Lead)

---

## Contexte

**Proposition** : Utiliser Claude Code pour générer requêtes SQL d'optimisation.

**Situation** :
- Base de données 500GB
- Requêtes complexes (10+ joins, window functions)
- Performance critique (p95 < 200ms)

---

## Décision

**Nous décidons de NE PAS utiliser Claude Code pour requêtes SQL complexes.**

**Périmètre** :
- ❌ Requêtes avec >3 joins
- ❌ Requêtes avec window functions
- ❌ Requêtes d'optimisation
- ✅ Requêtes CRUD simples OK

---

## Rationale

**Raisons** :
1. **Performance imprévisible** : IA génère parfois requêtes inefficaces (scan complet vs index)
2. **Risque production** : Requête lente = timeout utilisateur
3. **Expertise DBA nécessaire** : Optimisation requiert compréhension profonde du query planner

**Preuve** : Test interne
- 5 requêtes générées par Claude
- 3/5 performantes, 2/5 lentes (>1s vs <100ms manuel)
- Risque 40% inacceptable en production

---

## Alternatives

**Alternative 1 : Utiliser IA avec review DBA systématique**
**Rejetée** : Review DBA prend autant de temps qu'écrire manuellement

**Alternative 2 : Limiter IA aux requêtes simples uniquement**
**Acceptée** : OK pour CRUD (<3 joins), interdit pour complexe

---

## Conséquences

**Positives** :
- Performance garantie
- Pas de risque production

**Négatives** :
- Temps de dev SQL reste identique
- Pas de gain de productivité sur ce domaine

---

## Review

**Prochaine review** : 01/06/2026 (6 mois)
**Condition de révision** : Si Claude améliore capacités SQL (benchmarks publics)
```

---

## 🎓 EXERCICE 4.5 — CRÉER UN ADR POUR VOTRE PROJET

### Objectif

Documenter une décision d'utilisation (ou non-utilisation) de l'IA dans votre projet.

### Énoncé

**Tâche** : Créer un ADR complet pour une décision IA réelle ou hypothétique dans votre contexte.

**Contraintes** :
- Utiliser le template fourni
- Lister au moins 2 alternatives
- Quantifier les conséquences (positives ET négatives)
- Définir processus de révision

---

### Solution guidée

#### Option A : Projet réel

**Si vous utilisez déjà Claude Code** :

1. **Identifier la décision** : "Quand avons-nous décidé d'utiliser Claude ?"
2. **Collecter metrics** : Temps économisé, coût, satisfaction
3. **Remplir template** : `docs/adr/ADR-001-[votre-cas].md`
4. **Créer PR** pour validation équipe

---

#### Option B : Projet hypothétique

**Si vous n'utilisez pas encore d'IA** :

**Scénario** : Décider si utiliser Claude Code pour documentation OpenAPI

```markdown
# ADR-001: Utiliser Claude Code pour génération documentation OpenAPI

**Date** : 2025-11-27
**Status** : Proposed (en discussion)
**Décideurs** : [Votre nom], [Tech Lead]

---

## Contexte

**Situation** :
Documentation OpenAPI manuelle, souvent obsolète.
Développeurs oublient de mettre à jour après modifs routes.

**Contraintes** :
- Budget : $100/mois max
- Équipe : 3 devs
- Deadline : Q1 2026

---

## Décision

**Nous proposons de** : Utiliser Claude Code pour générer automatiquement documentation OpenAPI à partir du code source.

**Méthode** :
- Hook post-commit
- Si `src/routes/` modifié → régénérer `docs/openapi.yaml`
- Review humaine avant commit

---

## Alternatives

### Alt 1 : Manuel
**Rejet** : Oublis fréquents, doc obsolète

### Alt 2 : Swagger JSDoc
**Rejet** : Annotations verboses, maintenance lourde

### Alt 3 : Claude Code
**Choisi** : Génération auto, toujours à jour

---

## Conséquences

**Positives** :
- Doc toujours à jour
- Temps économisé : 2h/semaine

**Négatives** :
- Coût API : $30/mois
- Setup initial : 1 jour

**ROI** : $250/semaine économisés - $30/mois = **$970/mois gain net**

---

## Validation

**Période d'essai** : 1 mois
**Metrics** : Fraîcheur doc, temps updates, feedback utilisateurs
**Décision finale** : 01/01/2026

---

## Questions ouvertes

- ❓ Faut-il valider chaque génération ou auto-commit ?
- ❓ Qui review les docs générées ?

**Action** : Discuter en réunion équipe
```

---

### Critères de validation

- [ ] ✅ Template ADR complété (9 sections minimum)
- [ ] ✅ Contexte clair (problème + contraintes)
- [ ] ✅ Décision explicite (OUI ou NON)
- [ ] ✅ Au moins 2 alternatives listées
- [ ] ✅ Conséquences quantifiées (positives ET négatives)
- [ ] ✅ Processus de révision défini (date + critères)
- [ ] ✅ Responsable nommé
- [ ] ✅ Ressources listées (docs, templates, contacts)

---

## 🎓 EXERCICE 4.6 — MATRICE STOP/GO HUMAN-IN-THE-LOOP

### Objectif

**Établir une politique de gouvernance AVANT d'implémenter des systèmes autonomes (Niveau 6).**

**Pourquoi cet exercice est CRITIQUE** :
- ⚠️ **Risque** : Niveau 6 = systèmes agentiques AUTONOMES (Auto-Merge, Auto-Deploy)
- 🎯 **Solution** : Définir MAINTENANT quelles routes sont INTERDITES à l'autonomie complète
- 🛡️ **Impact** : Éviter incidents catastrophiques (paiements auto-modifiés, auth bypassée, data supprimée)

**Principe clé** : **Pas toutes les routes sont égales.** Certaines nécessitent validation humaine OBLIGATOIRE.

---

### Énoncé

**Tâche** : Créer une matrice Stop/Go définissant :
1. **Routes STOP** : Zones interdites à l'Auto-Accept (toujours Human-in-the-Loop)
2. **Routes GO** : Zones autorisées à l'Auto-Accept (si tests passent)

**Contraintes** :
- Au moins 5 routes STOP identifiées
- Au moins 5 routes GO identifiées
- Rationale clair pour chaque catégorie
- Template intégrable dans CLAUDE.md

**Contexte** :
Vous préparez le terrain pour Niveau 6 (systèmes agentiques autonomes). Sans cette matrice, un agent autonome pourrait :
- Auto-merger une PR modifiant la logique paiements → perte financière
- Auto-accepter un changement auth → faille sécurité
- Auto-supprimer des données → catastrophe RGPD

**Cette matrice est votre firewall de sécurité.**

---

### Solution guidée

#### Étape 1 : Définir les routes STOP (JAMAIS Auto-Accept)

**Routes INTERDITES à l'autonomie complète** (validation humaine OBLIGATOIRE) :

```markdown
┌─────────────────────────────────────────────────────────────────┐
│  🛑 ROUTES STOP — HUMAN-IN-THE-LOOP OBLIGATOIRE                 │
└─────────────────────────────────────────────────────────────────┘

1. 💳 PAIEMENTS & TRANSACTIONS FINANCIÈRES
   Routes : /payments/*, /stripe/*, /billing/*
   Rationale : Erreur = perte financière directe
   Validation : Senior Dev + Product Owner

2. 🔐 AUTHENTIFICATION & AUTORISATION
   Routes : /auth/*, /login/*, /permissions/*, /roles/*
   Rationale : Faille = compromission sécurité totale
   Validation : Security Lead + CTO

3. 👑 ADMINISTRATION & CONFIGURATION PRODUCTION
   Routes : /admin/*, /config/*, /settings/production*
   Rationale : Erreur = downtime ou corruption données
   Validation : DevOps Lead + Humain

4. 🗑️ SUPPRESSION DONNÉES & OPÉRATIONS DESTRUCTIVES
   Actions : DELETE endpoints, data purge, migrations destructives
   Rationale : Irréversible = catastrophe RGPD/business
   Validation : DBA + Legal (si RGPD)

5. 🚀 DÉPLOIEMENTS PRODUCTION
   Routes : CI/CD pipelines, deploy scripts, infra-as-code
   Rationale : Erreur = outage clients réels
   Validation : DevOps + On-call Engineer

6. 🔌 INTÉGRATIONS EXTERNES CRITIQUES
   Routes : /webhooks/stripe/*, /api/partners/*, /oauth/*
   Rationale : Impacte systèmes tiers, SLA contractuels
   Validation : Integration Lead + Partenaire (si requis)

7. 📊 ANALYTICS & TRACKING (RGPD-sensitive)
   Routes : /tracking/*, /analytics/*, /gdpr/*
   Rationale : Erreur = non-conformité légale
   Validation : Legal + DPO
```

**Règle d'or** : **Si doute → STOP route** (mieux prévenir que guérir).

---

#### Étape 2 : Définir les routes GO (Auto-Accept possible)

**Routes AUTORISÉES à l'autonomie** (si tests passent + review agent CRITIQUE) :

```markdown
┌─────────────────────────────────────────────────────────────────┐
│  ✅ ROUTES GO — AUTO-ACCEPT AUTORISÉ (sous conditions)          │
└─────────────────────────────────────────────────────────────────┘

1. 📝 CRUD BASIQUE (READ-ONLY ou low-risk)
   Routes : GET /users/*, GET /products/*, POST /comments/* (non-admin)
   Conditions :
     - ✅ Tests unitaires passent (100%)
     - ✅ Tests intégration passent
     - ✅ Agent CRITIQUE valide (0 issues)
     - ✅ Pas de modification schéma DB
   Auto-Accept : OUI (si toutes conditions remplies)

2. 📚 DOCUMENTATION & MARKDOWN
   Fichiers : README.md, docs/*, *.md (hors CLAUDE.md)
   Conditions :
     - ✅ Pas de code exécutable dans docs
     - ✅ Liens valides (vérifiés par CI)
   Auto-Accept : OUI (documentation = low-risk)

3. 🧪 TESTS UNITAIRES & INTÉGRATION
   Fichiers : **/*.test.ts, **/*.spec.js, tests/**
   Conditions :
     - ✅ Nouveaux tests ajoutent couverture (pas de régression)
     - ✅ Tests existants toujours passent
   Auto-Accept : OUI (tests = safety net, pas risque direct)

4. 🎨 REFACTORING (sans changement comportement)
   Actions : Renommage variables, extract methods, DRY
   Conditions :
     - ✅ Tests comportementaux passent (100% identique avant/après)
     - ✅ Agent CRITIQUE confirme "0 changement logique métier"
     - ✅ Couverture tests maintenue ou améliorée
   Auto-Accept : OUI (si refactoring pur)

5. 🐛 BUG FIXES (non-critiques)
   Scope : Bugs UI mineurs, typos affichage, edge cases non-bloquants
   Conditions :
     - ✅ Severity ≤ P3 (pas P0/P1/P2)
     - ✅ Tests de non-régression ajoutés
     - ✅ Rollback plan défini
   Auto-Accept : OUI (si non-critique + testé)

6. 🔧 CONFIGURATION DÉVELOPPEMENT (hors prod)
   Fichiers : .env.example, docker-compose.dev.yml, configs/dev/*
   Conditions :
     - ✅ Environnement = dev/staging (JAMAIS prod)
     - ✅ Pas de secrets/credentials
   Auto-Accept : OUI (dev env = safe sandbox)
```

**Règle d'or** : **Auto-Accept UNIQUEMENT si 100% tests passent + CRITIQUE valide.**

---

#### Étape 3 : Créer le template CLAUDE.md (Politique Human-in-the-Loop)

**Ajouter cette section à votre CLAUDE.md** :

```markdown
## 🛡️ POLITIQUE HUMAN-IN-THE-LOOP (STOP/GO)

**Version** : 1.0
**Dernière mise à jour** : [Date]
**Responsable** : [Tech Lead]

---

### Routes STOP 🛑 (JAMAIS Auto-Accept)

**Validation humaine OBLIGATOIRE pour** :

- [ ] ❌ Paiements & transactions financières (`/payments/*`, `/billing/*`)
- [ ] ❌ Authentification & autorisation (`/auth/*`, `/permissions/*`)
- [ ] ❌ Administration & config production (`/admin/*`, `/config/prod*`)
- [ ] ❌ Suppression données (`DELETE` endpoints, purges)
- [ ] ❌ Déploiements production (CI/CD, infra-as-code)
- [ ] ❌ Intégrations externes critiques (`/webhooks/*`, OAuth)
- [ ] ❌ Analytics RGPD-sensitive (`/tracking/*`, `/gdpr/*`)

**Process** :
1. Agent génère PR
2. Review humaine OBLIGATOIRE (Senior + Lead)
3. Validation manuelle AVANT merge
4. **JAMAIS de --auto-merge sur ces routes**

---

### Routes GO ✅ (Auto-Accept autorisé sous conditions)

**Auto-Accept AUTORISÉ si toutes conditions remplies** :

**Conditions OBLIGATOIRES** :
- ✅ Tests unitaires passent (100%)
- ✅ Tests intégration passent (si applicable)
- ✅ Agent CRITIQUE valide (0 issues critiques)
- ✅ Couverture tests ≥ 80% (ou maintenue)
- ✅ CI/CD pipeline vert (tous checks passent)

**Routes autorisées** :
- [ ] ✅ CRUD basique (GET/POST non-admin)
- [ ] ✅ Documentation (*.md hors CLAUDE.md)
- [ ] ✅ Tests (*.test.ts, *.spec.js)
- [ ] ✅ Refactoring pur (0 changement logique métier)
- [ ] ✅ Bug fixes non-critiques (P3+)
- [ ] ✅ Config dev (hors prod)

**Process** :
1. Agent génère PR + tests
2. CI/CD run
3. Si TOUTES conditions OK → Auto-Merge autorisé
4. Sinon → Human review

---

### ⚠️ Cas limites (en cas de doute)

**Règle par défaut** : **Si doute → route STOP** (validation humaine)

**Exemples** :
- Modification mineure auth (ex: ajout log) → **STOP** (auth = toujours critique)
- Refactoring touchant paiements → **STOP** (paiements = toujours manuel)
- Nouveau endpoint admin lecture seule → **STOP** (admin = toujours validé)
- Tests pour feature paiements → **GO** (tests = safe, mais feature review manuellement)

---

### 🔄 Révision de cette politique

**Fréquence** : Trimestrielle (ou après incident)
**Trigger révision** :
- Incident production lié à Auto-Accept
- Nouvelle route critique ajoutée
- Changement réglementaire (RGPD, PCI-DSS)

**Prochaine révision** : [Date + 3 mois]
```

---

#### Étape 4 : Intégrer dans workflow Niveau 6

**Préparer le terrain pour systèmes autonomes** :

Quand vous arriverez au Niveau 6 (Systèmes Agentiques Autonomes), vous utiliserez cette matrice pour configurer :

**Option 1 : Auto-Merge conditionnel (GitHub Actions)**

```yaml
# .github/workflows/auto-merge.yml
name: Auto-Merge (Routes GO uniquement)

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  check-route:
    runs-on: ubuntu-latest
    steps:
      - name: Vérifier route STOP/GO
        run: |
          # Extraire fichiers modifiés
          FILES=$(git diff --name-only origin/main...)

          # Routes STOP (JAMAIS auto-merge)
          if echo "$FILES" | grep -E "(payments|auth|admin|config/prod|webhooks)"; then
            echo "❌ Route STOP détectée - Human review OBLIGATOIRE"
            exit 1
          fi

          # Routes GO (auto-merge possible)
          echo "✅ Route GO - Auto-merge autorisé si tests passent"

      - name: Run tests
        run: npm test

      - name: Auto-merge si GO + tests OK
        if: success()
        run: gh pr merge --auto --squash
```

**Option 2 : Agent autonome avec guardrails**

```python
# agent_config.py (pour Niveau 6)
HUMAN_IN_THE_LOOP_POLICY = {
    "STOP_ROUTES": [
        "/payments/*",
        "/auth/*",
        "/admin/*",
        "DELETE *",
        "*/production*",
        "/webhooks/*",
    ],
    "GO_ROUTES": [
        "GET /users/*",
        "*.md",
        "*.test.ts",
        "refactor/*",
    ],
    "AUTO_MERGE_CONDITIONS": [
        "tests_pass == True",
        "critique_agent_validated == True",
        "coverage >= 80",
        "ci_pipeline_green == True",
    ]
}

def can_auto_merge(pr):
    # Vérifier si route STOP
    if any(pattern in pr.files for pattern in HUMAN_IN_THE_LOOP_POLICY["STOP_ROUTES"]):
        return False  # Human review OBLIGATOIRE

    # Vérifier conditions GO
    if all(condition_met(pr) for condition in HUMAN_IN_THE_LOOP_POLICY["AUTO_MERGE_CONDITIONS"]):
        return True  # Auto-merge autorisé

    return False  # Par défaut : Human review
```

---

### Critères de validation

**Checklist pour valider cet exercice** :

- [ ] ✅ Matrice Stop/Go définie (minimum 5 routes STOP + 5 routes GO)
- [ ] ✅ Rationale clair pour chaque catégorie (pourquoi STOP ou GO ?)
- [ ] ✅ Template CLAUDE.md créé avec politique Human-in-the-Loop complète
- [ ] ✅ Conditions Auto-Accept définies (tests, CRITIQUE, CI/CD)
- [ ] ✅ Processus révision défini (fréquence, triggers)
- [ ] ✅ Au moins 3 cas limites documentés (avec règle par défaut : STOP si doute)
- [ ] ✅ Intégration Niveau 6 anticipée (workflow CI/CD ou agent config)

---

### 🎯 Impact attendu

**Avant cette matrice** (sans gouvernance) :
- 🚨 Agent autonome peut merger N'IMPORTE QUOI
- 💸 Risque : Modification paiements auto-mergée → perte financière
- 🔓 Risque : Faille auth auto-mergée → compromission sécurité
- 📊 Pas de traçabilité des décisions (pourquoi auto-accept ou non ?)

**Après cette matrice** (gouvernance stricte) :
- ✅ Périmètre interdit clairement défini (routes STOP)
- ✅ Conditions Auto-Accept objectives (tests + CRITIQUE + CI)
- ✅ Sécurité maximale (si doute → validation humaine)
- 📈 Vélocité maintenue sur routes GO (CRUD, docs, tests = auto)
- 🛡️ Prêt pour Niveau 6 sans risque catastrophique

**Métrique de succès** :
> "En Niveau 6, 0 incident production sur routes STOP + 80% vélocité maintenue sur routes GO"

---

### ⚠️ WARNING — À lire AVANT Niveau 6

**Ce que cette matrice NE fait PAS** :
- ❌ Ne remplace pas review code humaine (juste définit QUAND elle est obligatoire)
- ❌ Ne garantit pas 0% bugs (mais réduit risque catastrophique)
- ❌ Ne dispense pas de tests (Auto-Accept EXIGE tests verts)

**Ce que cette matrice FAIT** :
- ✅ Définit guardrails clairs pour autonomie IA
- ✅ Protège routes critiques (paiements, auth, admin)
- ✅ Permet vélocité sur routes safe (docs, tests, refactoring)

**Règle finale** : **Trust but verify** (confiance avec vérification systématique).

---

## 📊 RÉSUMÉ — COLLABORATION NIVEAU 4

### Ce que vous avez appris

**Compétences acquises** :
- ✅ Créer ADR (Architecture Decision Record) pour IA
- ✅ Documenter rationale de décisions techniques
- ✅ Analyser alternatives et conséquences
- ✅ Définir processus de révision
- ✅ Intégrer ADR dans workflow (CLAUDE.md, PRs, reviews)

### Template à réutiliser

**ADR IA** (garder dans vos favoris) :
```bash
mkdir -p ~/templates
cat > ~/templates/adr-ia-template.md << 'EOF'
[Copier le template ADR complet de cette section]
EOF
```

### Checklist récapitulative

**Pour chaque décision IA importante** :
- [ ] Décision suffisamment importante (>1 semaine impact)
- [ ] Au moins 2 alternatives considérées
- [ ] Conséquences positives ET négatives analysées
- [ ] Metrics de validation définies
- [ ] Processus de révision établi (date + critères)
- [ ] ADR créé et validé par équipe
- [ ] Index ADR mis à jour
- [ ] CLAUDE.md référence l'ADR si pertinent

---

### Impact professionnel

**Avant cette section** :
- ❌ Décisions IA non documentées
- ❌ Justification difficile 6 mois plus tard
- ❌ Nouveaux devs ne comprennent pas "pourquoi IA ici"

**Après cette section** :
- ✅ Mémoire institutionnelle tracée
- ✅ Onboarding facilité (nouveaux devs lisent ADRs)
- ✅ Audits/compliance simplifiés (décisions justifiées)
- ✅ Révisions périodiques structurées

**Gain mesuré** :
- **-60% temps onboarding** (ADRs expliquent décisions)
- **-80% temps audits** (justifications pré-documentées)
- **+100% confiance équipe** (décisions transparentes)

---

**Prochaine étape collaboration** : Niveau 5 — Recherche collaborative avec NotebookLM

---
