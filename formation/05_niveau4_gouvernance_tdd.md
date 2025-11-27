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

## 🎓 EXERCICE 4.3 — CI/CD AVEC IA

### Objectif
Mettre en place pipeline CI/CD avec agents IA.

### Énoncé

**Tâche** :
1. Créer workflow GitHub Actions `.github/workflows/ci.yml`
2. Inclure : lint, tests, coverage, AI review
3. Créer script `scripts/ai-review.js` qui appelle Claude
4. Configurer Quality Gates (coverage ≥ 80%, complexity ≤ 10)
5. Tester sur une PR fictive

### Solution

Utiliser les templates de la Section 3.

### Critères de validation

✅ Workflow CI complet
✅ AI review automatique sur PR
✅ Quality Gates configurés
✅ Merge bloqué si quality gates échouent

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
