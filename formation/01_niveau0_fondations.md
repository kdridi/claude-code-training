# 📚 NIVEAU 0 — FONDATIONS & SETUP

**Formation LLM Poweruser MAX — Module de base**

---

## 🎯 OBJECTIF DU NIVEAU 0

**Installer et configurer Claude-Code, comprendre les bases CLI et premiers patterns**

À la fin de ce niveau, vous serez capable de :
- ✅ Installer et lancer Claude-Code sur votre machine
- ✅ Comprendre les 3 modes de permissions (Normal, Auto-Accept, Plan)
- ✅ Créer et utiliser des commandes slash personnalisées
- ✅ Configurer votre premier fichier CLAUDE.md
- ✅ Intégrer un serveur MCP (Model Context Protocol)

**Durée estimée** : 2-4 heures

---

## 📋 COMPÉTENCES CLEFS

| Compétence | Description | Priorité |
|------------|-------------|----------|
| **Installation** | Installer Claude-Code via npm/binary | 🔴 Essentiel |
| **Modes CLI** | Normal, Auto-Accept (⏵⏵), Plan Mode (⏸) | 🔴 Essentiel |
| **Commandes de base** | `--continue`, `--print`, `/clear` | 🔴 Essentiel |
| **Structure .claude/** | CLAUDE.md, commands/, .mcp.json | 🟡 Important |
| **Gestion du contexte** | Research → Plan → Implement → Validate | 🟡 Important |

---

## 📚 SOURCES & RÉFÉRENCES

**Ce niveau s'appuie sur les sources officielles vérifiées** :

- [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) ✅
- [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows) ✅
- [Awesome Claude Code - GitHub](https://github.com/hesreallyhim/awesome-claude-code) ✅ 17.3k ⭐
- [Claude Code Repository - Anthropic GitHub](https://github.com/anthropics/claude-code) ✅

**Toutes les sources ont été vérifiées le 27/11/2025.**

---

## 🚀 SECTION 1 — INSTALLATION DE CLAUDE-CODE

### 1.1 Pré-requis

Avant d'installer Claude-Code, assurez-vous d'avoir :

```bash
# Vérifier Node.js (v18+ recommandé)
node --version

# Vérifier npm
npm --version

# Vérifier Git
git --version
```

**Configuration minimale** :
- Node.js 18+ ou 20+
- npm 9+
- Git 2.x
- Compte Anthropic (pour API key)

---

### 1.2 Installation

**Option 1 : Installation via npm (recommandé)**

```bash
# Installation globale
npm install -g @anthropic-ai/claude-code

# Vérifier l'installation
claude-code --version
```

**Option 2 : Installation depuis le repository GitHub**

```bash
# Cloner le repository officiel
git clone https://github.com/anthropics/claude-code.git
cd claude-code

# Installer les dépendances
npm install

# Build
npm run build

# Lier globalement (optionnel)
npm link
```

---

### 1.3 Configuration initiale

**Étape 1 : Configurer l'API key Anthropic**

```bash
# Définir la variable d'environnement (Linux/macOS)
export ANTHROPIC_API_KEY="your-api-key-here"

# Ou ajouter dans ~/.bashrc ou ~/.zshrc pour persistance
echo 'export ANTHROPIC_API_KEY="your-api-key-here"' >> ~/.zshrc
source ~/.zshrc

# Windows (PowerShell)
$env:ANTHROPIC_API_KEY="your-api-key-here"

# Windows (permanente)
setx ANTHROPIC_API_KEY "your-api-key-here"
```

**Étape 2 : Premier lancement**

```bash
# Lancer Claude-Code dans un nouveau projet
mkdir mon-premier-projet
cd mon-premier-projet
claude-code

# Ou lancer dans un projet existant
cd /chemin/vers/projet
claude-code
```

**Étape 3 : Vérification**

```bash
# Tester avec une commande simple
# Dans l'interface Claude-Code, taper :
Bonjour, peux-tu créer un fichier hello.txt avec "Hello World" ?
```

Si le fichier est créé, **installation réussie** ✅

---

## 🎛️ SECTION 2 — MODES DE PERMISSIONS

Claude-Code propose **3 modes** pour contrôler l'exécution des actions.

### 2.1 Normal Mode (mode par défaut)

**Comportement** :
- Claude demande **confirmation avant chaque action**
- Vous devez approuver manuellement les lectures/écritures de fichiers
- Sécurité maximale

**Quand l'utiliser** :
- Projets sensibles
- Première utilisation
- Code en production

**Indicateur visuel** : Aucun (mode par défaut)

**Exemple** :
```
User: Crée un fichier test.js
Claude: Je vais créer test.js avec ce contenu...
[ATTEND CONFIRMATION]
User: [Approuve] ✅
Claude: [Exécute l'action]
```

---

### 2.2 Auto-Accept Mode (⏵⏵)

**Comportement** :
- Claude **exécute automatiquement** les actions sans confirmation
- Workflow fluide et rapide
- **Attention** : Moins de contrôle manuel

**Activation** :
```bash
# Méthode 1 : Utiliser Shift+Tab pour cycler entre les modes
# Normal → Auto-Accept (⏵⏵) → Plan Mode (⏸)

# Méthode 2 : Lancer avec flag
claude-code --auto-accept
```

**Indicateur visuel** : **⏵⏵** dans le prompt

**Quand l'utiliser** :
- Prototypage rapide
- Projets personnels
- Confiance établie avec Claude

**⚠️ Avertissement** :
> En mode Auto-Accept, Claude peut écrire/supprimer des fichiers sans confirmation. Utilisez avec précaution.

**Exemple** :
```
User: Crée 10 fichiers de test
Claude: [Crée les 10 fichiers immédiatement] ⏵⏵
```

---

### 2.3 Plan Mode (⏸)

**Comportement** :
- Claude crée d'abord un **plan détaillé**
- Extended Thinking activé (réflexion approfondie)
- Vous validez le plan AVANT exécution

**Activation** :
```bash
# Méthode 1 : Shift+Tab pour cycler
# Méthode 2 : Dans le prompt
User: [passe en Plan Mode]

# Méthode 3 : Utiliser les mots-clés
User: think hard about this: [votre demande]
```

**Indicateur visuel** : **⏸** dans le prompt

**Quand l'utiliser** :
- Nouvelles fonctionnalités complexes
- Refactorisation massive
- Décisions d'architecture
- Apprentissage des patterns

**Niveaux de réflexion** :
```
"think"         → Réflexion de base
"think hard"    → Réflexion approfondie
"think harder"  → Réflexion très approfondie
"ultrathink"    → Réflexion maximale
```

**Exemple** :
```
User: [Plan Mode activé] ⏸
User: Refactoriser l'architecture pour supporter le multi-tenant
Claude: [Génère un plan en 8 étapes avec analyse approfondie]
Claude: Voici mon plan :
  1. Analyser l'architecture actuelle...
  2. Identifier les points de séparation...
  3. Créer un middleware d'isolation...
  [...]
Claude: Voulez-vous que je procède ?
User: Oui, exécute le plan
Claude: [Exécute étape par étape]
```

**Source** : [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows)

---

## 📂 SECTION 3 — STRUCTURE .claude/

La structure `.claude/` est le **cœur de la configuration** de votre projet.

### 3.1 Arborescence recommandée

```
mon-projet/
│
├── .claude/
│   ├── CLAUDE.md              # Contexte global du projet
│   ├── commands/              # Commandes slash personnalisées
│   │   ├── fix-bug.md
│   │   ├── create-test.md
│   │   ├── deploy.md
│   │   └── review-code.md
│   └── .mcp.json              # Configuration MCP servers
│
├── src/
├── tests/
└── README.md
```

---

### 3.2 CLAUDE.md — Contexte global

Le fichier `CLAUDE.md` définit le **contexte permanent** de votre projet.

**Exemple de CLAUDE.md** :

```markdown
# Contexte du Projet : API E-Commerce

## Architecture
- Backend : Node.js + Express
- Base de données : PostgreSQL
- API : REST (migration vers GraphQL prévue)
- Tests : Jest + Supertest

## Conventions de code
- Style : ESLint + Prettier
- Commits : Conventional Commits (feat, fix, docs, etc.)
- Branches : GitFlow (main, develop, feature/*, hotfix/*)

## Règles importantes
1. ❌ JAMAIS de console.log en production
2. ✅ TOUJOURS écrire des tests pour les endpoints
3. ✅ Utiliser async/await (pas de callbacks)
4. ✅ Valider toutes les entrées utilisateur avec Joi

## Structure des fichiers
- `/src/routes/` — Définitions des routes
- `/src/controllers/` — Logique métier
- `/src/models/` — Modèles de données (Sequelize)
- `/src/middleware/` — Middlewares Express
- `/tests/` — Tests unitaires et d'intégration

## Patterns à suivre
- Repository Pattern pour l'accès BDD
- Middleware de validation pour toutes les routes
- Gestion d'erreurs centralisée (errorHandler.js)

## Dépendances principales
- express: ^4.18.0
- sequelize: ^6.32.0
- joi: ^17.9.0
- jsonwebtoken: ^9.0.0
```

**Source** : [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices)

**Avantages** :
- ✅ Claude comprend votre stack instantanément
- ✅ Respect automatique de vos conventions
- ✅ Génération de code cohérente
- ✅ Contexte partagé en équipe (via Git)

---

### 3.3 Subfolder Overrides

Vous pouvez créer des **CLAUDE.md dans des sous-dossiers** pour contexte spécifique.

**Exemple** :

```
mon-projet/
├── .claude/
│   └── CLAUDE.md              # Contexte global
├── src/
│   └── auth/
│       └── .claude/
│           └── CLAUDE.md      # Contexte spécifique auth
```

**`src/auth/.claude/CLAUDE.md`** :

```markdown
# Module Authentication

## Règles spécifiques
- Toujours hasher les mots de passe avec bcrypt (12 rounds)
- Sessions JWT avec expiration 24h
- Refresh tokens stockés en BDD (table refresh_tokens)
- Rate limiting : 5 tentatives / 15 minutes

## Fichiers importants
- `authController.js` — Login, register, refresh
- `authMiddleware.js` — Vérification JWT
- `passwordUtils.js` — Hashing, validation
```

**Avantage** : Contexte ultra-précis pour chaque module.

---

## 🔧 SECTION 4 — COMMANDES DE BASE

### 4.1 Commandes CLI

| Commande | Description | Exemple |
|----------|-------------|---------|
| `claude-code` | Lancer dans le dossier courant | `cd projet && claude-code` |
| `claude-code --continue` | Continuer la dernière conversation | `claude-code --continue` |
| `claude-code --print` | Mode non-interactif (scripts) | `claude-code --print --continue` |
| `claude-code --auto-accept` | Lancer en mode Auto-Accept | `claude-code --auto-accept` |

**Source** : [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows)

---

### 4.2 Commandes dans la session

| Commande | Description | Raccourci |
|----------|-------------|-----------|
| `/clear` | Nettoyer le contexte | - |
| `/help` | Afficher l'aide | - |
| `Shift+Tab` | Cycler entre modes | ⏸ → Normal → ⏵⏵ |
| `@fichier` | Mentionner un fichier | `@src/app.js` |
| `@dossier` | Mentionner un dossier | `@src/controllers` |

**Exemple d'utilisation de @** :

```
User: Explique la logique dans @src/utils/auth.js
Claude: [Inclut automatiquement le contenu du fichier dans le contexte]
```

---

### 4.3 Workflow recommandé (4 phases)

**Pattern officiel Anthropic** :

```
1. RESEARCH    → Explorer le code existant
2. PLAN        → Créer un plan d'action
3. IMPLEMENT   → Exécuter le code
4. VALIDATE    → Tester et vérifier
```

**Exemple pratique** :

```bash
# Phase 1: RESEARCH
User: @src/routes/users.js Analyse cette route
Claude: [Analyse le code]

# Phase 2: PLAN
User: [Active Plan Mode] ⏸
User: Ajoute une route POST /users avec validation Joi
Claude: [Génère un plan détaillé]

# Phase 3: IMPLEMENT
User: Exécute le plan
Claude: [Crée les fichiers nécessaires]

# Phase 4: VALIDATE
User: Lance les tests
Claude: [Exécute npm test]

# NETTOYER LE CONTEXTE
User: /clear
```

**Source** : [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices)

---

## 🤖 SECTION 5 — PREMIER PATTERN NLOD / MULTI-AGENTS

### 5.1 Qu'est-ce que le NLOD ?

**NLOD** = **Natural Language Orchestrated Development** (Développement Orchestré par Langage Naturel)

**Principe** : Vous dirigez Claude comme une **équipe de développeurs virtuels**, chacun avec un rôle spécifique.

**Exemple d'équipe virtuelle** :
- 👨‍💼 **ARCHITECTE** — Conçoit la structure
- 👨‍💻 **DEV** — Implémente le code
- 🧪 **TDD-MASTER** — Crée les tests
- 🔍 **CRITIQUE** — Review de code
- 📝 **SCRIBE** — Documentation

**Pourquoi ?**

Au lieu de dire :
```
User: Crée un projet avec tests
```

Vous dites :
```
User: Tu es une ÉQUIPE de 3 personas :
1. ARCHITECTE — propose la structure
2. DEV — implémente
3. TDD-MASTER — crée les tests

Crée un mini projet de calculatrice.
```

**Résultat** : Claude adopte chaque rôle et produit un travail plus structuré.

---

### 5.2 Premier pattern simple : 3 agents

**Template de base** :

```
think:
Tu es une ÉQUIPE de 3 agents qui travaillent ensemble :

🏗️ ARCHITECTE :
- Analyse le besoin
- Propose une structure de fichiers
- Définit les patterns à utiliser

💻 DEV :
- Implémente le code selon les specs de l'Architecte
- Suit les conventions définies
- Crée du code propre et commenté

🧪 TDD-MASTER :
- Crée les tests AVANT le code (Red-Green-Refactor)
- Vérifie la couverture de tests
- Valide que tout fonctionne

Demande :
[Votre tâche ici]

Format de réponse :
1. [ARCHITECTE] présente son plan
2. [TDD-MASTER] crée les tests
3. [DEV] implémente le code
4. [TDD-MASTER] valide
```

---

### 5.3 Exercice pratique : Mini calculatrice avec 3 agents

**Prompt à utiliser** :

```
think:
Tu es une ÉQUIPE de 3 agents :

🏗️ ARCHITECTE : Structure du projet
💻 DEV : Implémentation
🧪 TDD-MASTER : Tests et validation

Demande :
Crée une calculatrice simple (add, subtract, multiply, divide)
avec tests Jest.

Format :
1. [ARCHITECTE] Plan
2. [TDD-MASTER] Tests (AVANT code)
3. [DEV] Implémentation
4. [TDD-MASTER] Validation
```

**Réponse attendue de Claude** :

```
[ARCHITECTE] 🏗️
Plan proposé :
- calculator.js (fonctions)
- calculator.test.js (tests Jest)
- package.json (avec script test)

Structure :
calculator/
├── src/
│   └── calculator.js
├── tests/
│   └── calculator.test.js
└── package.json

[TDD-MASTER] 🧪
Voici les tests (Red phase — vont échouer au début) :

// tests/calculator.test.js
const { add, subtract, multiply, divide } = require('../src/calculator');

describe('Calculator', () => {
  test('add: 2 + 3 = 5', () => {
    expect(add(2, 3)).toBe(5);
  });

  test('subtract: 5 - 3 = 2', () => {
    expect(subtract(5, 3)).toBe(2);
  });

  test('multiply: 4 * 3 = 12', () => {
    expect(multiply(4, 3)).toBe(12);
  });

  test('divide: 10 / 2 = 5', () => {
    expect(divide(10, 2)).toBe(5);
  });

  test('divide by zero throws error', () => {
    expect(() => divide(10, 0)).toThrow('Division by zero');
  });
});

[DEV] 💻
Implémentation (Green phase) :

// src/calculator.js
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

function multiply(a, b) {
  return a * b;
}

function divide(a, b) {
  if (b === 0) {
    throw new Error('Division by zero');
  }
  return a / b;
}

module.exports = { add, subtract, multiply, divide };

[TDD-MASTER] 🧪
Validation :
npm test

✅ Tous les tests passent (5/5)
✅ Couverture : 100%
✅ Pattern TDD respecté (Red → Green → Refactor)
```

**Testez-le** :

```bash
mkdir niveau0-multi-agents
cd niveau0-multi-agents
claude-code

# Copiez le prompt ci-dessus dans Claude
```

---

### 5.4 Quand utiliser le pattern multi-agents ?

| Situation | Pattern recommandé |
|-----------|-------------------|
| **Petit bug fix** | 1 agent (DEV seul) |
| **Nouvelle feature simple** | 2 agents (ARCHITECTE + DEV) |
| **Feature avec tests** | 3 agents (ARCHITECTE + DEV + TDD) |
| **Refactorisation** | 4 agents (+CRITIQUE pour review) |
| **Projet complet** | 5+ agents (+SCRIBE pour docs) |

---

### 5.5 Pourquoi c'est puissant ?

**Sans multi-agents** :
```
User: Crée une API REST
Claude: [Crée le code direct, possiblement incomplet]
```

**Avec multi-agents** :
```
User: [Équipe ARCHITECTE + DEV + TDD]
Claude:
[ARCHITECTE] Analyse → 5 endpoints, structure MVC, validation Joi
[TDD-MASTER] Tests d'intégration pour chaque endpoint
[DEV] Implémentation avec gestion d'erreurs
[TDD-MASTER] ✅ 15/15 tests passent
```

**Résultat** : Code plus robuste, mieux testé, mieux structuré.

**Vous apprendrez** :
- **Niveau 1** : Patterns de prompting avancés (S.C.A.F.F.)
- **Niveau 3** : Multi-agents avancé (jusqu'à 5-6 agents)
- **Niveau 6** : Système agentique autonome 24/7

**Pour l'instant** : Pratiquez le pattern 3-agents (ARCHITECTE + DEV + TDD).

---

## 🎓 EXERCICE 0.1 — INSTALLER CLAUDE-CODE ET CRÉER SON PREMIER PROJET

### Objectif
Installer Claude-Code et créer un projet "Hello World" fonctionnel.

### Énoncé

**Étape 1** : Installer Claude-Code globalement via npm

**Étape 2** : Créer un nouveau dossier `niveau0-ex1-hello`

**Étape 3** : Lancer Claude-Code dans ce dossier

**Étape 4** : Demander à Claude de :
1. Créer un fichier `hello.js` qui affiche "Hello, Claude Code!"
2. Créer un `package.json` avec un script `start`
3. Créer un `README.md` expliquant le projet

**Étape 5** : Tester l'exécution avec `npm start`

---

### Solution détaillée

```bash
# ÉTAPE 1 : Installation
npm install -g @anthropic-ai/claude-code

# Vérifier
claude-code --version
# Sortie attendue : @anthropic-ai/claude-code@x.x.x

# ÉTAPE 2 : Créer le dossier
mkdir niveau0-ex1-hello
cd niveau0-ex1-hello

# ÉTAPE 3 : Lancer Claude-Code
export ANTHROPIC_API_KEY="votre-clef-api"
claude-code

# ÉTAPE 4 : Dans l'interface Claude-Code
```

**Prompt à utiliser** :

```
Crée un projet Hello World complet avec :
1. Un fichier hello.js qui affiche "Hello, Claude Code!"
2. Un package.json avec script "start" qui lance hello.js
3. Un README.md expliquant le projet
```

**Résultat attendu** :

**`hello.js`** :
```javascript
console.log("Hello, Claude Code!");
```

**`package.json`** :
```json
{
  "name": "niveau0-ex1-hello",
  "version": "1.0.0",
  "description": "Premier projet avec Claude Code",
  "main": "hello.js",
  "scripts": {
    "start": "node hello.js"
  }
}
```

**`README.md`** :
```markdown
# Hello Claude Code

Premier projet créé avec Claude Code.

## Installation
Aucune dépendance.

## Lancement
npm start

## Résultat attendu
Hello, Claude Code!
```

**ÉTAPE 5 : Test**

```bash
npm start

# Sortie attendue :
# Hello, Claude Code!
```

---

### Critères de validation

✅ Claude-Code installé et fonctionnel
✅ Projet créé avec 3 fichiers (hello.js, package.json, README.md)
✅ `npm start` affiche "Hello, Claude Code!"
✅ Vous avez compris le workflow de base

**Si échec** : Vérifiez votre API key Anthropic et votre version de Node.js (18+).

---

## 🎓 EXERCICE 0.2 — CRÉER UNE COMMANDE SLASH PERSONNALISÉE `/fix-bug`

### Objectif
Créer votre première commande slash réutilisable pour déboguer du code.

### Énoncé

**Étape 1** : Dans votre projet, créer la structure `.claude/commands/`

**Étape 2** : Créer un fichier `fix-bug.md` avec le template de débogage

**Étape 3** : Tester la commande `/fix-bug` sur du code bugué

**Étape 4** : Vérifier que la commande apparaît dans le menu `/`

---

### Solution détaillée

```bash
# ÉTAPE 1 : Créer la structure
mkdir -p .claude/commands
cd .claude/commands

# ÉTAPE 2 : Créer fix-bug.md
```

**`.claude/commands/fix-bug.md`** :

```markdown
# Commande : Fix Bug

Tu es un expert debugger. Je vais te fournir du code qui contient un bug.

## Ta mission :
1. **Analyser** le code et identifier le bug
2. **Expliquer** la cause du bug en 2-3 phrases
3. **Proposer** une correction avec code corrigé
4. **Vérifier** s'il y a d'autres bugs potentiels

## Format de réponse :
### 🐛 Bug identifié
[Description du bug]

### 🔍 Cause
[Explication de la cause]

### ✅ Correction
```[langage]
[Code corrigé]
```

### ⚠️ Autres problèmes potentiels
[Liste des autres bugs potentiels]

## Règles importantes :
- Ne propose PAS de solutions "quick fix" sans expliquer
- Teste mentalement le code avant de proposer
- Signale TOUS les problèmes (pas seulement le premier)
```

**ÉTAPE 3 : Tester la commande**

Créez un fichier bugué pour tester :

**`buggy-code.js`** :
```javascript
function calculateAverage(numbers) {
  let sum = 0;
  for (let i = 0; i <= numbers.length; i++) {
    sum += numbers[i];
  }
  return sum / numbers.length;
}

console.log(calculateAverage([1, 2, 3, 4, 5]));
```

**Dans Claude-Code** :

```
User: /fix-bug

Voici le code bugué :
@buggy-code.js
```

**Réponse attendue de Claude** :

```
### 🐛 Bug identifié
Dépassement de tableau (off-by-one error) dans la boucle for

### 🔍 Cause
La condition `i <= numbers.length` fait que la boucle itère une fois de trop.
Avec un tableau de 5 éléments (index 0-4), la boucle va jusqu'à i=5, causant
`numbers[5]` qui vaut `undefined`. L'addition de undefined à sum donne NaN.

### ✅ Correction
```javascript
function calculateAverage(numbers) {
  let sum = 0;
  for (let i = 0; i < numbers.length; i++) {  // Changé <= en <
    sum += numbers[i];
  }
  return sum / numbers.length;
}

console.log(calculateAverage([1, 2, 3, 4, 5]));
// Résultat : 3 (au lieu de NaN)
```

### ⚠️ Autres problèmes potentiels
1. Pas de validation : que se passe-t-il si numbers est vide ? (division par 0)
2. Pas de vérification de type : si numbers n'est pas un tableau ?
3. Pas de gestion si numbers contient des non-nombres

Correction robuste recommandée :
```javascript
function calculateAverage(numbers) {
  if (!Array.isArray(numbers) || numbers.length === 0) {
    throw new Error('Input must be a non-empty array');
  }

  let sum = 0;
  for (let i = 0; i < numbers.length; i++) {
    if (typeof numbers[i] !== 'number') {
      throw new Error('Array must contain only numbers');
    }
    sum += numbers[i];
  }
  return sum / numbers.length;
}
```
```

**ÉTAPE 4 : Vérifier le menu**

```bash
# Dans Claude-Code, taper :
/

# Vous devriez voir :
# /fix-bug
# /help
# /clear
# ...
```

---

### Critères de validation

✅ Fichier `.claude/commands/fix-bug.md` créé
✅ Commande `/fix-bug` apparaît dans le menu `/`
✅ La commande fonctionne et identifie le bug
✅ Vous comprenez comment créer des commandes custom

**Bonus** : Créez `/create-test` et `/review-code` de la même manière !

**Source** : [Awesome Claude Code - GitHub](https://github.com/hesreallyhim/awesome-claude-code) (voir section Slash-Commands)

---

## 🎓 EXERCICE 0.3 — UTILISER PLAN MODE POUR CONCEVOIR UNE FEATURE

### Objectif
Maîtriser le Plan Mode pour concevoir une feature complexe avant implémentation.

### Énoncé

Vous devez ajouter un **système d'authentification JWT** à une API Express existante.

**Étape 1** : Activer Plan Mode (⏸)

**Étape 2** : Demander à Claude de créer un plan détaillé

**Étape 3** : Analyser le plan et demander des ajustements si nécessaire

**Étape 4** : Valider et exécuter le plan étape par étape

---

### Solution détaillée

**Setup initial** :

```bash
# Créer un projet Express basique
mkdir niveau0-ex3-auth
cd niveau0-ex3-auth
npm init -y
npm install express

# Créer app.js basique
```

**`app.js`** :
```javascript
const express = require('express');
const app = express();

app.use(express.json());

app.get('/', (req, res) => {
  res.json({ message: 'API sans auth' });
});

app.listen(3000, () => {
  console.log('Server on port 3000');
});
```

**Dans Claude-Code** :

```bash
claude-code

# ÉTAPE 1 : Activer Plan Mode
# Appuyer sur Shift+Tab jusqu'à voir ⏸
```

**ÉTAPE 2 : Prompt avec Plan Mode activé (⏸)**

```
think hard about this:

Je dois ajouter un système d'authentification JWT complet à cette API Express.

Contexte actuel :
@app.js

Besoins :
1. Route POST /auth/register (inscription)
2. Route POST /auth/login (connexion → JWT)
3. Middleware de vérification JWT
4. Protection des routes sensibles
5. Gestion des erreurs

Crée un plan détaillé AVANT d'implémenter.
```

**ÉTAPE 3 : Plan attendu de Claude**

```
# Plan d'implémentation : Système JWT

## 🎯 Analyse de l'existant
- API Express basique sans authentification
- Pas de base de données (à ajouter)
- Pas de gestion d'erreurs centralisée

## 📋 Plan en 8 étapes

### Étape 1 : Installation des dépendances
- jsonwebtoken (génération/vérification JWT)
- bcrypt (hashage mots de passe)
- dotenv (variables d'environnement)
- Utiliser une BDD simple (sqlite3 pour développement)

### Étape 2 : Configuration environnement
Créer `.env` :
- JWT_SECRET (clé secrète)
- JWT_EXPIRES_IN (durée de vie token)
- PORT

### Étape 3 : Base de données utilisateurs
Créer `db.js` :
- Table users (id, email, password_hash, created_at)
- Fonctions : createUser, findUserByEmail

### Étape 4 : Utilitaires auth
Créer `utils/auth.js` :
- hashPassword(password)
- comparePassword(password, hash)
- generateToken(userId)
- verifyToken(token)

### Étape 5 : Middleware de vérification
Créer `middleware/authMiddleware.js` :
- Extraire token du header Authorization
- Vérifier et décoder le token
- Ajouter req.user
- Gestion erreurs (401)

### Étape 6 : Routes d'authentification
Créer `routes/auth.js` :
- POST /auth/register
  - Valider email + password
  - Vérifier si email existe déjà
  - Hasher le password
  - Créer l'utilisateur
  - Retourner token JWT
- POST /auth/login
  - Trouver user par email
  - Comparer password
  - Retourner token JWT si OK

### Étape 7 : Protéger une route existante
Modifier `app.js` :
- Créer GET /protected (nécessite authMiddleware)
- Retourner les infos du user connecté

### Étape 8 : Gestion d'erreurs
Créer `middleware/errorHandler.js` :
- Middleware global d'erreurs
- Formater les réponses d'erreur

## 🔍 Décisions d'architecture

### Choix techniques :
✅ JWT stocké côté client (localStorage/sessionStorage)
✅ Pas de refresh token (simplification)
✅ SQLite pour dev (migrer vers PostgreSQL en prod)
✅ Bcrypt avec 12 rounds (balance sécurité/performance)

### Sécurité :
- ✅ HTTPS obligatoire en production
- ✅ Rate limiting à ajouter (recommandé)
- ✅ Validation des entrées (email format, password strength)
- ✅ CORS à configurer selon besoins

## ⚠️ Points d'attention
1. Ne JAMAIS loguer le JWT ou les passwords
2. JWT_SECRET doit être complexe (min 256 bits)
3. Mettre .env dans .gitignore
4. En production : sessions côté serveur ou refresh tokens

## 🚀 Prochaines étapes après validation
Si vous validez ce plan, je vais :
1. Créer les fichiers dans l'ordre
2. Tester chaque route avec curl
3. Créer un fichier TEST.md avec exemples d'utilisation

Voulez-vous que je procède ? Ou souhaitez-vous des ajustements ?
```

**ÉTAPE 4 : Validation et exécution**

```
User: Le plan est excellent. Procède étape par étape.

Claude: [Exécute le plan]
Étape 1/8 : Installation des dépendances...
[Exécute npm install jsonwebtoken bcrypt dotenv sqlite3]

Étape 2/8 : Configuration environnement...
[Crée .env avec valeurs par défaut]

Étape 3/8 : Base de données...
[Crée db.js avec SQLite]

[...]

Étape 8/8 : Gestion d'erreurs...
[Crée errorHandler.js]

✅ Implémentation terminée !

Voulez-vous que je crée les tests curl ?
```

---

### Critères de validation

✅ Plan Mode activé (⏸ visible)
✅ Claude a généré un plan détaillé AVANT d'implémenter
✅ Plan contient : analyse, étapes, décisions, points d'attention
✅ Vous avez pu valider/ajuster le plan avant exécution
✅ L'implémentation suit exactement le plan

**Apprentissage clef** :
> Plan Mode = Réflexion AVANT action. Essentiel pour features complexes.

**Source** : [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows)

---

## 🎓 EXERCICE 0.4 — CONFIGURER UN SERVEUR MCP (PUPPETEER)

### Objectif
Intégrer un MCP server (Model Context Protocol) pour étendre les capacités de Claude.

### Énoncé

**MCP** permet à Claude d'accéder à des outils externes (navigateur, base de données, APIs, etc.).

Vous allez configurer le **MCP Puppeteer** pour permettre à Claude de :
- Naviguer sur le web
- Extraire des données de sites
- Automatiser des actions web

**Étape 1** : Installer le MCP Puppeteer

**Étape 2** : Créer le fichier `.claude/.mcp.json`

**Étape 3** : Tester en demandant à Claude de fetch une page web

**Étape 4** : Automatiser un scraping simple

---

### Solution détaillée

**ÉTAPE 1 : Installation**

```bash
# Créer un nouveau projet
mkdir niveau0-ex4-mcp
cd niveau0-ex4-mcp

# Installer Puppeteer MCP server
npm install @anthropic-ai/mcp-server-puppeteer
```

**ÉTAPE 2 : Configuration MCP**

```bash
# Créer la structure
mkdir -p .claude
```

**`.claude/.mcp.json`** :

```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": [
        "-y",
        "@anthropic-ai/mcp-server-puppeteer"
      ],
      "env": {
        "HEADLESS": "true"
      }
    }
  }
}
```

**Explication** :
- `mcpServers` : Liste des serveurs MCP disponibles
- `puppeteer` : Nom du serveur (vous pouvez en avoir plusieurs)
- `command` : Commande à exécuter (npx pour packages npm)
- `args` : Arguments de la commande
- `env` : Variables d'environnement (HEADLESS=true pour mode sans interface)

**ÉTAPE 3 : Tester le MCP**

```bash
# Lancer Claude-Code
claude-code
```

**Dans Claude-Code** :

```
User: Utilise Puppeteer pour aller sur https://example.com et extraire le titre de la page.

Claude: [Utilise automatiquement le MCP Puppeteer]
Je vais utiliser Puppeteer pour extraire le titre.

[Exécute le code Puppeteer]

Résultat :
Titre de la page : "Example Domain"
```

**Ce qui se passe en coulisses** :

```javascript
// Claude génère automatiquement via MCP :
const puppeteer = require('puppeteer');

(async () => {
  const browser = await puppeteer.launch({ headless: true });
  const page = await browser.newPage();
  await page.goto('https://example.com');

  const title = await page.title();
  console.log('Titre de la page :', title);

  await browser.close();
})();
```

**ÉTAPE 4 : Scraping automatisé**

```
User: Crée un script qui :
1. Va sur https://news.ycombinator.com
2. Extrait les 5 premiers titres d'articles
3. Sauvegarde dans articles.json

Claude: [Utilise Puppeteer MCP pour créer le script]
```

**Résultat attendu : `scraper.js`** :

```javascript
const puppeteer = require('puppeteer');
const fs = require('fs').promises;

async function scrapeHackerNews() {
  const browser = await puppeteer.launch({ headless: true });
  const page = await browser.newPage();

  await page.goto('https://news.ycombinator.com');

  const articles = await page.evaluate(() => {
    const titles = Array.from(document.querySelectorAll('.titleline > a'))
      .slice(0, 5)
      .map(a => ({
        title: a.textContent,
        url: a.href
      }));
    return titles;
  });

  await fs.writeFile('articles.json', JSON.stringify(articles, null, 2));
  console.log('✅ Articles sauvegardés dans articles.json');

  await browser.close();
}

scrapeHackerNews();
```

**Tester** :

```bash
node scraper.js

# Sortie :
# ✅ Articles sauvegardés dans articles.json

cat articles.json
# [
#   {
#     "title": "Show HN: I built a...",
#     "url": "https://..."
#   },
#   ...
# ]
```

---

### Autres MCP servers utiles

**Liste de MCP servers populaires** :

| MCP Server | Usage | Installation |
|------------|-------|--------------|
| **Puppeteer** | Automatisation web, scraping | `@anthropic-ai/mcp-server-puppeteer` |
| **Sentry** | Monitoring erreurs, debugging | `@anthropic-ai/mcp-server-sentry` |
| **GitHub** | Interactions GitHub (issues, PR) | `@anthropic-ai/mcp-server-github` |
| **Filesystem** | Opérations fichiers avancées | Intégré (pas d'install) |

**Configuration multi-MCP** `.claude/.mcp.json` :

```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-puppeteer"]
    },
    "sentry": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-sentry"],
      "env": {
        "SENTRY_DSN": "votre-dsn"
      }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-github"],
      "env": {
        "GITHUB_TOKEN": "votre-token"
      }
    }
  }
}
```

**Avantage** : Fichier versionné dans Git → toute l'équipe a accès aux mêmes outils !

**Source** : [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices)

---

### Critères de validation

✅ MCP Puppeteer installé et configuré
✅ `.claude/.mcp.json` créé avec configuration valide
✅ Claude peut utiliser Puppeteer sans code manuel
✅ Script de scraping fonctionnel
✅ Vous comprenez comment ajouter d'autres MCP servers

**Bonus** : Configurez MCP GitHub et demandez à Claude de lister vos repositories !

---

## 📁 SAUVEGARDE & CAPITALISATION — NOTEBOOKLM

### Pourquoi sauvegarder pour NotebookLM ?

**NotebookLM** est un outil Google d'analyse assistée par IA qui permet de :
- 📚 Organiser vos connaissances (50 sources × 500k mots/fichier)
- 🔍 Interroger vos documents en langage naturel
- 🎧 Générer des audio overviews (podcasts explicatifs)
- 📊 Synthétiser des informations complexes

**Principe** : À la fin de chaque niveau, vous sauvegardez vos apprentissages en **Markdown** pour les uploader dans NotebookLM.

**Source** : [NotebookLM - Google Official](https://notebooklm.google/) ✅

---

### Convention de nommage

**Pour chaque niveau terminé**, créez 2 fichiers :

1. **Résumé du niveau** : `formation/syntheses/niveauX_resume.md`
2. **Concepts clefs** : `formation/syntheses/niveauX_concepts.md`

**Exemple pour Niveau 0** :

```bash
mkdir -p formation/syntheses

# Résumé du niveau
cat > formation/syntheses/niveau0_resume.md << 'EOF'
# Niveau 0 — Fondations & Setup — Résumé

## Ce que j'ai appris
- Installation de Claude-Code (npm/GitHub)
- 3 modes : Normal, Auto-Accept (⏵⏵), Plan Mode (⏸)
- Structure .claude/ (CLAUDE.md, commands/, .mcp.json)
- Workflow 4-phases : Research → Plan → Implement → Validate
- Pattern multi-agents (ARCHITECTE + DEV + TDD)
- MCP servers (Puppeteer pour web automation)

## Exercices réalisés
1. ✅ Hello World (installation)
2. ✅ Commande slash /fix-bug
3. ✅ Plan Mode JWT auth
4. ✅ MCP Puppeteer scraping

## Compétences acquises
- Utiliser Claude-Code en production
- Créer des commandes slash réutilisables
- Orchestrer Claude comme une équipe
- Intégrer des outils externes (MCP)

## Prochaine étape
Niveau 1 — Prompting Avancé (S.C.A.F.F., Context Layering)
EOF

# Concepts clefs
cat > formation/syntheses/niveau0_concepts.md << 'EOF'
# Niveau 0 — Concepts Clefs

## Modes de permissions
- **Normal** : Confirmation manuelle à chaque action
- **Auto-Accept (⏵⏵)** : Exécution automatique
- **Plan Mode (⏸)** : Réflexion AVANT action

## CLAUDE.md
Fichier de contexte global du projet :
- Stack technique
- Conventions de code
- Règles importantes
- Structure des fichiers

## Pattern multi-agents
```
[ARCHITECTE] → Structure
[TDD-MASTER] → Tests
[DEV] → Implémentation
[TDD-MASTER] → Validation
```

## MCP (Model Context Protocol)
Extension des capacités de Claude via outils externes :
- Puppeteer : Web automation
- Sentry : Monitoring erreurs
- GitHub : Gestion repos

## Workflow 4-phases
1. RESEARCH → Explorer
2. PLAN → Concevoir
3. IMPLEMENT → Exécuter
4. VALIDATE → Vérifier
EOF
```

---

### Upload dans NotebookLM

**Étape 1** : Créer un notebook "Formation LLM Poweruser"

**Étape 2** : Uploader vos fichiers :
- `formation/00_plan_general.md`
- `formation/01_niveau0_fondations.md`
- `formation/syntheses/niveau0_resume.md`
- `formation/syntheses/niveau0_concepts.md`
- `formation/ressources/sources_validees_CORRIGE.md`

**Étape 3** : Interroger NotebookLM :

```
Query: Quels sont les 3 modes de Claude-Code et quand les utiliser ?

NotebookLM: [Répond en se basant sur vos documents]
Normal Mode : Pour projets sensibles, demande confirmation...
Auto-Accept : Pour prototypage rapide...
Plan Mode : Pour features complexes, réflexion approfondie...
```

**Étape 4** : Générer un audio overview

```
NotebookLM: [Génère un podcast de 5-10 minutes]
"Bienvenue dans le Niveau 0 de la formation LLM Poweruser...
Aujourd'hui nous allons parler de Claude-Code et ses 3 modes..."
```

**Avantage** : Vous créez votre **base de connaissances personnelle** interrogeable par IA.

---

### Template de résumé (à réutiliser pour chaque niveau)

**`formation/syntheses/template_resume.md`** :

```markdown
# Niveau X — [Titre] — Résumé

## Ce que j'ai appris
- [Point clef 1]
- [Point clef 2]
- [Point clef 3]

## Exercices réalisés
1. ✅ [Exercice 1]
2. ✅ [Exercice 2]
3. ✅ [Exercice 3]

## Compétences acquises
- [Compétence 1]
- [Compétence 2]
- [Compétence 3]

## Sources principales
- [Source 1 avec URL]
- [Source 2 avec URL]

## Prochaine étape
Niveau X+1 — [Titre suivant]

## Notes personnelles
[Vos observations, difficultés, questions]

---
**Date de complétion** : [Date]
**Durée réelle** : [Temps passé]
**Auto-évaluation** : [Score/10]
```

---

### Capitalisation continue

**À chaque niveau terminé** :

```bash
# 1. Créer le résumé
cp formation/syntheses/template_resume.md formation/syntheses/niveauX_resume.md
# [Éditer avec vos apprentissages]

# 2. Créer les concepts
touch formation/syntheses/niveauX_concepts.md
# [Lister tous les concepts clefs]

# 3. Uploader dans NotebookLM
# → Ajouter les 2 nouveaux fichiers comme sources

# 4. Interroger pour valider
# → Poser des questions sur le niveau pour tester votre compréhension
```

**Résultat après 7 niveaux** :

```
NotebookLM contient :
- 7 niveaux complets
- 14 fichiers de synthèse (résumés + concepts)
- Toutes les sources validées
- Base de connaissances complète sur LLM Poweruser

→ Vous pouvez interroger TOUTE la formation en langage naturel
→ Générer des audio overviews pour réviser
→ Partager avec d'autres apprenants
```

**Source** : [NotebookLM: A Guide With Practical Examples - DataCamp](https://www.datacamp.com/tutorial/notebooklm) ✅

---

### Exercice bonus : Créer votre premier résumé

**Maintenant que vous avez terminé le Niveau 0** :

```bash
# Créer le dossier syntheses
mkdir -p formation/syntheses

# Utiliser Claude-Code pour générer le résumé
claude-code
```

**Prompt** :

```
Génère 2 fichiers pour capitaliser le Niveau 0 :

1. formation/syntheses/niveau0_resume.md
   → Résumé de ce que j'ai appris (5-10 points)
   → Exercices réalisés
   → Compétences acquises

2. formation/syntheses/niveau0_concepts.md
   → Liste des concepts clefs
   → Définitions courtes
   → Exemples d'utilisation

Base-toi sur : @formation/01_niveau0_fondations.md
```

**Résultat** : 2 fichiers prêts pour NotebookLM ✅

---

## ✅ AUTO-ÉVALUATION — NIVEAU 0

**Avant de passer au Niveau 1, vérifiez que vous maîtrisez :**

### Compétences essentielles

| Compétence | Maîtrisé ? | Preuve |
|------------|------------|--------|
| **Installation Claude-Code** | ☐ | J'ai installé Claude-Code et lancé ma première session |
| **Modes de permissions** | ☐ | Je comprends Normal, Auto-Accept (⏵⏵), Plan Mode (⏸) |
| **Commandes CLI** | ☐ | J'utilise `--continue`, `--print` correctement |
| **Commandes slash custom** | ☐ | J'ai créé au moins 1 commande dans `.claude/commands/` |
| **CLAUDE.md** | ☐ | J'ai configuré mon premier fichier CLAUDE.md |
| **Mentions de fichiers (@)** | ☐ | J'utilise `@fichier` pour inclure du contexte |
| **Workflow 4-phases** | ☐ | Je connais Research → Plan → Implement → Validate |
| **MCP servers** | ☐ | J'ai configuré au moins 1 MCP server (.mcp.json) |
| **Pattern multi-agents** | ☐ | J'ai utilisé ARCHITECTE + DEV + TDD au moins une fois |
| **NotebookLM** | ☐ | J'ai créé mes fichiers de synthèse (resume + concepts) |

---

### Quiz de validation

**Question 1** : Quelle commande permet de continuer la dernière conversation ?
<details>
<summary>Voir la réponse</summary>

```bash
claude-code --continue
```
</details>

**Question 2** : Comment activer le mode Auto-Accept pendant une session ?
<details>
<summary>Voir la réponse</summary>

Appuyer sur `Shift+Tab` pour cycler entre les modes jusqu'à voir **⏵⏵**.
</details>

**Question 3** : Où placer le fichier de contexte global du projet ?
<details>
<summary>Voir la réponse</summary>

`.claude/CLAUDE.md` à la racine du projet.
</details>

**Question 4** : Comment mentionner un fichier pour l'inclure dans le contexte ?
<details>
<summary>Voir la réponse</summary>

```
@chemin/vers/fichier.js
```
</details>

**Question 5** : Quelle est la commande pour déclencher Extended Thinking maximum ?
<details>
<summary>Voir la réponse</summary>

```
User: ultrathink [votre demande]
```
</details>

**Question 6** : Où configurer les MCP servers pour toute l'équipe ?
<details>
<summary>Voir la réponse</summary>

`.claude/.mcp.json` (versionné dans Git).
</details>

---

### Exercices bonus

Si vous voulez aller plus loin avant le Niveau 1 :

**🏆 Bonus 1** : Créer 3 commandes slash utiles
- `/create-test` : Génère des tests Jest
- `/review-code` : Review de code avec checklist
- `/deploy` : Checklist de déploiement

**🏆 Bonus 2** : Configurer un CLAUDE.md complet
- Inclure votre stack technique complète
- Définir vos conventions de code
- Ajouter des exemples de patterns

**🏆 Bonus 3** : Intégrer MCP Sentry
- Connecter Sentry à Claude
- Demander à Claude d'analyser vos dernières erreurs

**🏆 Bonus 4** : Workflow Git complet
- Créer une commande `/git-commit` qui suit Conventional Commits
- Tester avec un vrai commit

---

## 📚 RESSOURCES COMPLÉMENTAIRES

### Documentation officielle

- [Claude Code Overview](https://docs.anthropic.com/en/docs/claude-code/overview) ✅
- [Common Workflows](https://docs.anthropic.com/en/docs/claude-code/common-workflows) ✅
- [Claude Code Best Practices - Anthropic Blog](https://www.anthropic.com/engineering/claude-code-best-practices) ✅

### Communauté

- [Awesome Claude Code - GitHub](https://github.com/hesreallyhim/awesome-claude-code) ✅ 17.3k ⭐
  - Commandes slash de la communauté
  - CLAUDE.md templates
  - MCP servers recommandés
- [Claude Code Repository - GitHub](https://github.com/anthropics/claude-code) ✅

### Aide

```bash
# Aide intégrée
claude-code --help

# Dans la session
/help

# Issues GitHub
https://github.com/anthropics/claude-code/issues
```

---

## 🎯 PROCHAINE ÉTAPE : NIVEAU 1

**Vous avez terminé le Niveau 0 !** 🎉

**Ce que vous avez appris :**
- ✅ Installation et configuration de Claude-Code
- ✅ Maîtrise des 3 modes de permissions
- ✅ Création de commandes slash personnalisées
- ✅ Configuration de CLAUDE.md et MCP servers
- ✅ Workflow 4-phases (Research → Plan → Implement → Validate)

**Au Niveau 1, vous apprendrez :**
- 🎯 Framework S.C.A.F.F. pour prompts de qualité
- 🎯 Context Layering (empilage de contexte)
- 🎯 Constraint Anchoring (contraintes explicites)
- 🎯 Stepwise Prompting (décomposition en étapes)
- 🎯 Extended Thinking avancé
- 🎯 Patterns anti-hallucination

**Commande pour accéder au Niveau 1 :**

```bash
Je suis prêt pour le Niveau 1 — Prompting Avancé
```

---

**📌 Niveau créé par l'équipe d'agents (ARCHITECTE + PÉDAGOGUE + SCRIBE)**

**Date de création** : 27/11/2025
**Version** : 1.0
**Durée estimée** : 2-4 heures
**Prérequis** : Aucun
**Statut** : ✅ PRÊT POUR UTILISATION

**Toutes les sources ont été vérifiées le 27/11/2025.**
