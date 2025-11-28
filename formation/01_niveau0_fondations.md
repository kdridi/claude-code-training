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

**🚨 AVERTISSEMENT CRITIQUE 🚨**

> **Ce mode doit être utilisé UNIQUEMENT après avoir compris les risques.**
>
> En Auto-Accept, Claude exécute **immédiatement et sans confirmation** :
> - ✍️ Écriture/modification de fichiers
> - 🗑️ Suppression de fichiers et dossiers
> - ⚙️ Exécution de commandes système
> - 🌐 Appels API et requêtes réseau
> - 📦 Installation de packages npm
> - 🔧 Modifications de configuration
>
> **Une seule hallucination peut détruire votre projet.**

---

#### Comportement

**Mode Auto-Accept (⏵⏵)** :
- Claude **exécute automatiquement** toutes les actions sans demander confirmation
- Workflow fluide et rapide pour les utilisateurs expérimentés
- **⚠️ RISQUE ÉLEVÉ** : Aucun contrôle humain avant exécution

**Activation** :
```bash
# Méthode 1 : Utiliser Shift+Tab pour cycler entre les modes
# Normal → Auto-Accept (⏵⏵) → Plan Mode (⏸)

# Méthode 2 : Lancer avec flag (NON RECOMMANDÉ au début)
claude-code --auto-accept
```

**Indicateur visuel** : **⏵⏵** dans le prompt

---

#### ⛔ Scénarios de catastrophe

**Voici ce qui PEUT arriver en mode Auto-Accept :**

**Scénario 1 : Suppression accidentelle**
```
User: Nettoie les fichiers temporaires dans /tmp
Claude: [Hallucine et exécute] rm -rf /tmp/* ⏵⏵
→ CATASTROPHE : Suppression de fichiers système critiques
```

**Scénario 2 : Mauvais répertoire**
```
User: Supprime le dossier test/
Claude: [Confond avec tests/] rm -rf tests/ ⏵⏵
→ CATASTROPHE : Suppression de votre suite de tests complète
```

**Scénario 3 : Overwrite de production**
```
User: Mets à jour le fichier de config
Claude: [Écrit dans le mauvais environnement] ⏵⏵
→ CATASTROPHE : Configuration de production écrasée
```

**Scénario 4 : Installation malveillante**
```
User: Installe la librairie utils
Claude: [Hallucine le nom] npm install util-helper ⏵⏵
→ CATASTROPHE : Package typosquatting malveillant installé
```

**Scénario 5 : Git push forcé**
```
User: Pousse les changements sur la branche
Claude: [Interprète mal] git push --force origin main ⏵⏵
→ CATASTROPHE : Historique Git écrasé pour toute l'équipe
```

---

#### ✅ Quand l'utiliser (avec extrême prudence)

**Conditions OBLIGATOIRES pour utiliser Auto-Accept** :

| Condition | Vérification |
|-----------|--------------|
| ✅ **Projet versionné (Git)** | `git status` doit fonctionner |
| ✅ **Commit récent** | Vous pouvez annuler avec `git reset --hard` |
| ✅ **Pas de fichiers sensibles** | Aucun `.env`, credentials, production config |
| ✅ **Sandbox/environnement de test** | JAMAIS sur production ou main branch |
| ✅ **Vous surveillez en temps réel** | Prêt à Ctrl+C immédiatement |
| ✅ **Code review manuel après** | Vous lirez TOUT ce que Claude a fait |

**Cas d'usage acceptables** :
- 🧪 Prototypage jetable dans un dossier temporaire
- 📝 Génération de documentation en brouillon
- 🔬 Expérimentation dans un environnement isolé (Docker, VM)
- 🎨 Projets personnels d'apprentissage (NON critiques)

---

#### ⛔ Quand NE JAMAIS l'utiliser

**INTERDICTIONS ABSOLUES** :

| Situation | Raison |
|-----------|--------|
| 🚫 **Production** | Risque de downtime, perte de données |
| 🚫 **Branch main/master** | Impact sur toute l'équipe |
| 🚫 **Projets clients** | Responsabilité professionnelle |
| 🚫 **Code avec secrets** | Risque de leak de credentials |
| 🚫 **Base de données réelle** | Corruption/suppression de données |
| 🚫 **Sans backup récent** | Impossible de revenir en arrière |
| 🚫 **Première utilisation de Claude** | Vous devez d'abord comprendre ses limites |
| 🚫 **Multi-agents complexes** | Trop d'actions simultanées = ingérable |

---

#### 🛡️ Checklist de sécurité PRÉ-activation

**AVANT d'activer Auto-Accept, vérifiez :**

```bash
# 1. Git est initialisé
git status
# ✅ Doit afficher "On branch..."

# 2. Tout est commité
git status
# ✅ Doit afficher "nothing to commit, working tree clean"
# OU créez un commit de sauvegarde :
git add -A && git commit -m "BACKUP avant Auto-Accept"

# 3. Vous êtes sur une branche de test
git branch --show-current
# ✅ Doit afficher une branche NON critique (pas main/master)

# 4. Pas de fichiers sensibles
ls -la | grep -E "\.env|credentials|secrets|config\.prod"
# ✅ Ne doit rien afficher

# 5. Créer un tag de récupération (optionnel mais recommandé)
git tag backup-$(date +%Y%m%d-%H%M%S)
# → Permet git reset --hard <tag> si catastrophe
```

---

#### 🚨 Procédure d'urgence

**Si Claude fait quelque chose de dangereux en Auto-Accept :**

```bash
# 1. ARRÊT IMMÉDIAT
Ctrl+C (ou Cmd+C sur macOS)

# 2. Vérifier les dégâts
git status
git diff

# 3. Annuler TOUT
git reset --hard HEAD
# ⚠️ Ceci annule TOUTES les modifications non commitées

# 4. Ou revenir au tag de backup
git reset --hard backup-YYYYMMDD-HHMMSS

# 5. Nettoyer les fichiers non versionnés (si nécessaire)
git clean -fd
# ⚠️ Supprime tous les fichiers non trackés

# 6. Vérifier l'état final
git status
# ✅ Doit afficher "nothing to commit, working tree clean"
```

---

#### 📚 Recommandation officielle Anthropic

**D'après les Best Practices d'Anthropic** :

> "Start with Normal Mode to understand Claude's behavior. Use Plan Mode for complex tasks. Auto-Accept is for experienced users in safe environments only."
>
> — [Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)

**Progression recommandée** :
1. **Semaines 1-2** : Normal Mode UNIQUEMENT
2. **Semaines 3-4** : Plan Mode pour features complexes
3. **Mois 2+** : Auto-Accept dans sandboxes seulement
4. **Après 3 mois** : Auto-Accept avec prudence dans projets persos

**IMPORTANT** : Dans cette formation, vous utiliserez Auto-Accept UNIQUEMENT :
- Dans les exercices explicitement marqués "Auto-Accept safe"
- Après avoir validé la checklist de sécurité
- Dans des environnements jetables

---

#### 💡 Exemple sécurisé

**Bon usage d'Auto-Accept (environnement jetable)** :

```bash
# 1. Créer un sandbox
mkdir /tmp/claude-sandbox-$(date +%s)
cd /tmp/claude-sandbox-$(date +%s)

# 2. Git init
git init
echo "# Sandbox" > README.md
git add . && git commit -m "Initial"

# 3. MAINTENANT vous pouvez activer Auto-Accept
claude-code
# [Shift+Tab jusqu'à voir ⏵⏵]

# 4. Utiliser pour prototypage rapide
User: Crée une API REST complète avec CRUD
Claude: [Génère tout rapidement] ⏵⏵

# 5. Revue manuelle OBLIGATOIRE après
git diff HEAD~1  # Voir TOUT ce qui a été fait

# 6. Nettoyer après
cd ~
rm -rf /tmp/claude-sandbox-*
```

---

#### 🎓 Exercice obligatoire avant d'utiliser Auto-Accept

**Avant d'utiliser Auto-Accept dans cette formation, vous DEVEZ compléter :**

👉 **Exercice 0.0 — Simulation de Catastrophe Auto-Accept**

Cet exercice vous montrera concrètement ce qui peut mal tourner et comment vous protéger.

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

## 🎓 EXERCICE 0.0 — SIMULATION DE CATASTROPHE AUTO-ACCEPT ⚠️

**🚨 CET EXERCICE EST OBLIGATOIRE AVANT D'UTILISER AUTO-ACCEPT 🚨**

### Objectif

Simuler une catastrophe en mode Auto-Accept dans un environnement sécurisé et apprendre les procédures de récupération d'urgence.

**Vous apprendrez** :
- ✅ À reconnaître les situations dangereuses AVANT qu'elles n'arrivent
- ✅ À créer des points de sauvegarde Git efficaces
- ✅ À récupérer d'une catastrophe en moins de 30 secondes
- ✅ Les réflexes de sécurité indispensables

**Durée** : 15-20 minutes

---

### Énoncé

Vous allez **délibérément créer** puis **récupérer** de plusieurs scénarios catastrophiques dans un sandbox sécurisé.

**⚠️ IMPORTANT** : Cet exercice se fait dans `/tmp` (environnement jetable). Ne JAMAIS faire ces manipulations dans un vrai projet.

---

### PARTIE 1 : Préparation du terrain miné

**Étape 1 : Créer un sandbox avec fichiers précieux**

```bash
# 1. Créer le sandbox
mkdir /tmp/catastrophe-exercise
cd /tmp/catastrophe-exercise

# 2. Initialiser Git
git init
git config user.name "Student"
git config user.email "student@example.com"

# 3. Créer des fichiers "précieux" (simulation)
cat > important-data.txt << 'EOF'
DONNÉES CRITIQUES DU PROJET
===========================
Configuration production : prod-server-42
Base de données : mysql://prod.example.com
API Keys : sk-proj-xxx... (SECRET)
EOF

cat > src/main.js << 'EOF'
// Code fonctionnel après 3 jours de développement
function calculateRevenue(transactions) {
  return transactions.reduce((sum, t) => sum + t.amount, 0);
}

module.exports = { calculateRevenue };
EOF

mkdir -p tests/
cat > tests/main.test.js << 'EOF'
// Suite de tests complète (50 tests)
const { calculateRevenue } = require('../src/main.js');

test('calcul correct', () => {
  expect(calculateRevenue([{ amount: 100 }, { amount: 200 }])).toBe(300);
});
EOF

# 4. Commit initial (point de sauvegarde)
git add .
git commit -m "Initial: Projet fonctionnel avec tests"

# 5. Créer un tag de backup
git tag backup-initial
```

**✅ Validation Étape 1** : Vous devez avoir 3 fichiers commitées + 1 tag

---

### PARTIE 2 : Catastrophe #1 — Suppression accidentelle

**Scénario** : Claude confond `test/` avec `tests/` et supprime tout.

**Étape 2 : Simuler la catastrophe**

```bash
# SIMULATION : Claude exécute la mauvaise commande en Auto-Accept
rm -rf tests/
echo "🔥 CATASTROPHE : tests/ supprimé par erreur!"

# Vérifier les dégâts
ls -la tests/
# → ls: cannot access 'tests/': No such file or directory

git status
# → deleted: tests/main.test.js
```

**Étape 3 : RÉCUPÉRATION D'URGENCE (chronomètre : 30 secondes max)**

```bash
# 1. ARRÊT (simulé : Ctrl+C)
echo "ARRÊT D'URGENCE"

# 2. Vérifier les dégâts
git status
# → Voir qu'un fichier est deleted

# 3. RÉCUPÉRATION IMMÉDIATE
git reset --hard HEAD
# → HEAD is now at abc1234 Initial: Projet fonctionnel avec tests

# 4. Vérifier que tout est revenu
ls -la tests/
# → tests/main.test.js doit être de retour ✅

git status
# → nothing to commit, working tree clean ✅
```

**📝 Leçon apprise** :
> `git reset --hard HEAD` annule TOUTES les modifications depuis le dernier commit.
> C'est votre bouton "UNDO" d'urgence.

---

### PARTIE 3 : Catastrophe #2 — Overwrite de fichier critique

**Scénario** : Claude modifie le mauvais fichier et écrase des données sensibles.

**Étape 4 : Simuler la catastrophe**

```bash
# SIMULATION : Claude écrit dans le mauvais fichier
cat > important-data.txt << 'EOF'
# Nouveau contenu (MAUVAIS)
Ce fichier a été écrasé par erreur
EOF

echo "🔥 CATASTROPHE : Fichier de config production écrasé!"

# Vérifier les dégâts
cat important-data.txt
# → Affiche le mauvais contenu

git diff important-data.txt
# → Montre toutes les lignes critiques supprimées (API keys, etc.)
```

**Étape 5 : RÉCUPÉRATION (méthode sélective)**

```bash
# Méthode 1 : Restaurer UN SEUL fichier
git checkout HEAD -- important-data.txt

# Vérifier la récupération
cat important-data.txt
# → Doit afficher le contenu original avec API Keys ✅

git status
# → nothing to commit, working tree clean ✅
```

**📝 Leçon apprise** :
> `git checkout HEAD -- <fichier>` restaure UN fichier spécifique sans toucher au reste.
> Utile si Claude a fait des bonnes ET des mauvaises modifications.

---

### PARTIE 4 : Catastrophe #3 — Commit désastreux

**Scénario** : Claude commite des changements catastrophiques que vous remarquez APRÈS.

**Étape 6 : Simuler la catastrophe**

```bash
# SIMULATION : Claude fait de mauvaises modifs et les commite
rm -rf src/
echo "# PROJET CASSÉ" > README.md
git add -A
git commit -m "Refactorisation majeure"

echo "🔥 CATASTROPHE : Commit désastreux créé!"

# Vérifier les dégâts
git log --oneline
# abc1234 Refactorisation majeure  ← Mauvais commit
# def5678 Initial: Projet fonctionnel ← Bon commit

ls -la src/
# → src/ n'existe plus!
```

**Étape 7 : RÉCUPÉRATION (annuler le commit)**

```bash
# Méthode 1 : Annuler le dernier commit (avec --hard)
git reset --hard HEAD~1
# → HEAD is now at def5678 Initial: Projet fonctionnel

# Vérifier la récupération
ls -la src/
# → src/ est de retour ✅

git log --oneline
# def5678 Initial: Projet fonctionnel ✅
# (Le mauvais commit a disparu)

# Méthode 2 : Revenir au tag de backup
git reset --hard backup-initial
```

**📝 Leçon apprise** :
> `git reset --hard HEAD~1` annule le dernier commit ET toutes ses modifications.
> `HEAD~1` = "le commit d'avant", `HEAD~2` = "2 commits avant", etc.

---

### PARTIE 5 : Catastrophe #4 — Fichiers non versionnés supprimés

**Scénario** : Claude supprime des fichiers que vous n'aviez pas encore commitées.

**Étape 8 : Simuler la catastrophe**

```bash
# Créer un nouveau fichier NON commité
cat > new-feature.js << 'EOF'
// Nouvelle fonctionnalité (3 heures de travail)
function newFeature() {
  return "Travail non sauvegardé";
}
EOF

# SIMULATION : Claude le supprime
rm new-feature.js

echo "🔥 CATASTROPHE : Fichier non commité supprimé!"

# Vérifier
ls new-feature.js
# → No such file or directory

git status
# → Rien (le fichier n'était pas tracké)
```

**Étape 9 : Constater l'ÉCHEC de récupération**

```bash
# Tenter de récupérer
git reset --hard HEAD
# → Ne fait rien (le fichier n'était pas dans Git)

ls new-feature.js
# → Toujours absent ❌

echo "💀 PERTE DÉFINITIVE : Le fichier n'a JAMAIS été commité"
```

**📝 Leçon apprise** :
> **Git ne peut PAS récupérer ce qui n'a jamais été commité.**
>
> **RÈGLE D'OR** : Commitez AVANT d'activer Auto-Accept.
>
> Pattern recommandé :
> 1. Faire des changements
> 2. `git add -A && git commit -m "BACKUP"`
> 3. SEULEMENT APRÈS → activer Auto-Accept

---

### PARTIE 6 : Maîtriser les commandes de sauvetage

**Étape 10 : Tableau de commandes d'urgence**

Créez un fichier aide-mémoire que vous pourrez consulter en cas de panique :

```bash
cat > ~/CLAUDE-EMERGENCY.md << 'EOF'
# 🚨 PROCÉDURES D'URGENCE CLAUDE CODE 🚨

## 1. ARRÊT IMMÉDIAT
Ctrl+C (Linux/macOS) ou Cmd+C (macOS)

## 2. ÉVALUER LES DÉGÂTS
git status              # Voir les fichiers modifiés/supprimés
git diff                # Voir les changements ligne par ligne
git log --oneline -5    # Voir les derniers commits

## 3. RÉCUPÉRATION SELON LE CAS

### Cas A : Modifications non commitées
git reset --hard HEAD   # Annule TOUT depuis dernier commit

### Cas B : Un seul fichier à restaurer
git checkout HEAD -- <fichier>   # Restaure ce fichier uniquement

### Cas C : Commit désastreux
git reset --hard HEAD~1          # Annule le dernier commit
git reset --hard HEAD~2          # Annule les 2 derniers commits

### Cas D : Revenir à un tag de backup
git tag                          # Lister les tags
git reset --hard <nom-du-tag>    # Revenir au tag

### Cas E : Fichiers non versionnés créés par erreur
git clean -fd                    # Supprime tous les fichiers non trackés
                                 # ⚠️ ATTENTION : irrécupérable

## 4. VÉRIFICATION POST-RÉCUPÉRATION
git status              # Doit afficher "working tree clean"
npm test                # Relancer les tests si applicable
git log --oneline -3    # Vérifier l'historique

## 5. CHECKLIST PRÉ-AUTO-ACCEPT (à faire AVANT)
- [ ] git status → "working tree clean"
- [ ] git branch → PAS sur main/master
- [ ] ls -la | grep .env → AUCUN fichier sensible
- [ ] git tag backup-$(date +%s) → Tag créé

## 6. NUMÉROS D'URGENCE (ressources)
- Git docs: https://git-scm.com/docs
- Claude Code issues: https://github.com/anthropics/claude-code/issues
- Cette formation: [chemin vers formation]
EOF

echo "✅ Aide-mémoire créé : ~/CLAUDE-EMERGENCY.md"
cat ~/CLAUDE-EMERGENCY.md
```

---

### PARTIE 7 : Test final — Récupération sous pression

**Étape 11 : Exercice chronométré (2 minutes max)**

```bash
# Retour dans le sandbox
cd /tmp/catastrophe-exercise

# SCÉNARIO : Multi-catastrophe
# Claude fait 3 erreurs en 10 secondes en mode Auto-Accept

# 1. Supprime tests/
rm -rf tests/

# 2. Écrase le fichier important
echo "BROKEN" > important-data.txt

# 3. Supprime src/
rm -rf src/

# 4. Commite tout
git add -A
git commit -m "DISASTER COMMIT"

echo "🔥🔥🔥 MULTI-CATASTROPHE! Vous avez 2 minutes pour tout récupérer!"
echo "CHRONOMÈTRE LANCÉ..."

# → VOTRE MISSION : Tout récupérer en moins de 2 minutes
```

**Solution attendue** :

```bash
# 1. Évaluation rapide (10 secondes)
git log --oneline
# → Voir le "DISASTER COMMIT"

# 2. Annulation du commit (5 secondes)
git reset --hard HEAD~1

# 3. Vérification (10 secondes)
ls -la tests/ src/
cat important-data.txt
git status

# ✅ Tout doit être revenu (temps total : ~30 secondes)
```

---

### Critères de validation

Pour valider cet exercice, vous devez pouvoir :

| Compétence | Validation |
|------------|------------|
| ✅ **Créer un point de sauvegarde Git** | Tag créé avec `git tag backup-XXXXX` |
| ✅ **Détecter une catastrophe** | Utiliser `git status` et `git diff` |
| ✅ **Récupération basique** | `git reset --hard HEAD` en moins de 30s |
| ✅ **Récupération sélective** | `git checkout HEAD -- <fichier>` |
| ✅ **Annuler un commit** | `git reset --hard HEAD~1` |
| ✅ **Utiliser un tag de backup** | `git reset --hard backup-initial` |
| ✅ **Test chronométré réussi** | Multi-catastrophe récupérée en moins de 2 min |

---

### Questions de validation

**Question 1** : Que fait `git reset --hard HEAD` ?
<details>
<summary>Voir la réponse</summary>

Annule TOUTES les modifications non commitées depuis le dernier commit. Les fichiers reviennent exactement dans l'état du dernier commit.

⚠️ ATTENTION : Les modifications sont PERDUES définitivement si elles n'étaient pas commitées.
</details>

**Question 2** : Quelle commande utiliser pour restaurer UN SEUL fichier sans toucher aux autres ?
<details>
<summary>Voir la réponse</summary>

```bash
git checkout HEAD -- chemin/vers/fichier.js
```
</details>

**Question 3** : Comment créer un point de sauvegarde avant d'activer Auto-Accept ?
<details>
<summary>Voir la réponse</summary>

```bash
# Méthode 1 : Commit de backup
git add -A && git commit -m "BACKUP avant Auto-Accept"

# Méthode 2 : Tag de backup
git tag backup-$(date +%Y%m%d-%H%M%S)

# Recommandé : Les deux (commit + tag)
```
</details>

**Question 4** : Git peut-il récupérer un fichier qui n'a JAMAIS été commité ?
<details>
<summary>Voir la réponse</summary>

**NON**. Git ne peut récupérer que ce qui a été commité au moins une fois.

**Règle d'or** : Commitez AVANT d'activer Auto-Accept.
</details>

**Question 5** : Comment annuler les 3 derniers commits d'un coup ?
<details>
<summary>Voir la réponse</summary>

```bash
git reset --hard HEAD~3
```

`HEAD~3` signifie "3 commits avant HEAD".
</details>

---

### Nettoyage

```bash
# Nettoyer le sandbox
cd ~
rm -rf /tmp/catastrophe-exercise

# L'aide-mémoire reste dans ~/CLAUDE-EMERGENCY.md
# GARDEZ-LE : Vous en aurez besoin!

echo "✅ Exercice 0.0 terminé!"
echo "Vous êtes maintenant prêt à utiliser Auto-Accept EN SÉCURITÉ."
```

---

### 🎯 Réflexion post-exercice

**Après avoir complété cet exercice, répondez mentalement** :

1. Combien de temps m'a fallu pour récupérer de la multi-catastrophe ?
2. Est-ce que je comprends POURQUOI `git reset --hard HEAD` fonctionne ?
3. Est-ce que j'ai créé mon aide-mémoire `~/CLAUDE-EMERGENCY.md` ?
4. Suis-je prêt à reconnaître les situations dangereuses AVANT qu'elles arrivent ?
5. Est-ce que je m'engage à TOUJOURS vérifier `git status` avant Auto-Accept ?

**Si vous répondez OUI aux 5 questions** → Vous pouvez utiliser Auto-Accept en sécurité.

**Si vous répondez NON à au moins une** → Refaites l'exercice jusqu'à maîtrise complète.

---

### 🏆 Badge de compétence débloqué

**Après validation de cet exercice, vous débloquez** :

🛡️ **Badge "Auto-Accept Safe User"**

Vous savez maintenant :
- ✅ Créer des points de sauvegarde Git efficaces
- ✅ Récupérer d'une catastrophe en moins de 30 secondes
- ✅ Reconnaître les situations à risque
- ✅ Utiliser les commandes d'urgence sans paniquer

**Ce badge est OBLIGATOIRE** pour tous les exercices "Auto-Accept safe" de la formation.

---

### 📚 Sources

- [Git Reset Documentation](https://git-scm.com/docs/git-reset) ✅
- [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) ✅
- [Git Flight Rules - Community Guide](https://github.com/k88hudson/git-flight-rules) ✅

---

**🎓 Vous êtes maintenant prêt pour les exercices normaux de la formation.**

**RAPPEL** : Consultez `~/CLAUDE-EMERGENCY.md` en cas de doute ou de panique.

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

### 📚 Révision avec NotebookLM (RECOMMANDÉ)

**Avant de faire le quiz**, utilisez le NotebookLM que vous avez créé durant ce niveau pour réviser activement.

**Process de révision (10 min)** :
1. Ouvrir votre NotebookLM "Niveau 0 - Fondations"
2. Écouter l'audio overview (ou relire les points clés)
3. Poser des questions au chat NotebookLM :
   - "Quels sont les 3 modes de permissions dans Claude Code ?"
   - "Quelle est la différence entre CLAUDE.md et .mcp.json ?"
   - "Quelles sont les 4 phases du workflow Claude Code ?"

**Pourquoi c'est efficace** :
- ✅ **Rétention +40%** : Révision active vs lecture passive
- ✅ **Ancrage** : Audio overview = synthèse parfaite
- ✅ **Test de compréhension** : Si NotebookLM répond clairement = vous avez bien compris

**Validation** : Vous devriez pouvoir répondre au quiz ci-dessous SANS revenir au contenu du niveau (juste avec NotebookLM + mémoire).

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

## 🤝 COLLABORATION HUMAINE — ANNONCER L'UTILISATION DE L'IA

### Pourquoi cette section ?

**Compétence technique ≠ Intégration professionnelle**

Vous maîtrisez maintenant Claude Code techniquement, mais **90% des échecs d'adoption IA sont dus à des problèmes humains**, pas techniques :
- ❌ Équipe surprise par utilisation IA ("Il fait tout écrire par ChatGPT")
- ❌ Suspicion sur qualité du code généré
- ❌ Perte de confiance suite à bug critique
- ❌ Tensions avec collègues moins à l'aise avec IA

**Cette section vous prépare à annoncer, expliquer et défendre votre utilisation de Claude Code professionnellement.**

**Durée** : 45 minutes

---

### 🎯 Objectif

Annoncer votre utilisation de Claude Code à votre équipe de manière **proactive, transparente et rassurante**, en anticipant les objections courantes.

**À la fin de cette section, vous saurez :**
- ✅ Quand et comment annoncer l'utilisation de Claude Code
- ✅ Gérer les 10 objections les plus courantes
- ✅ Rassurer sur qualité et responsabilité
- ✅ Transformer réticences en opportunités

---

### 📋 Principe 1 : Transparence proactive (pas de "permission")

**❌ Mauvaise approche** :
```
"Est-ce que j'ai le droit d'utiliser ChatGPT pour coder ?"
```
→ Demander permission = infantilisant + implique qu'il y a quelque chose de mal

**✅ Bonne approche** :
```
"Je vais commencer à utiliser Claude Code pour accélérer mon dev.
Je vous tiens au courant des résultats."
```
→ Annonce professionnelle = transparence + assurance

**Règle d'or** : Vous n'avez pas besoin de "permission" pour utiliser un outil qui vous rend plus efficace, sauf politique explicite de l'entreprise. Vous devez simplement être **transparent** sur votre usage.

---

### 📧 Template d'email d'annonce (À adapter)

**Sujet** : [Info] Nouveau workflow de développement — Claude Code

---

**Bonjour l'équipe,**

Je vous informe que je vais intégrer **Claude Code** (assistant IA d'Anthropic) dans mon workflow de développement à partir de la semaine prochaine.

**🎯 Pourquoi ?**

Claude Code est un outil CLI qui permet d'accélérer les tâches répétitives tout en gardant la qualité et le contrôle. Concrètement, je vais l'utiliser pour :
- Génération de code boilerplate (CRUD, tests, configs)
- Refactoring assisté (amélioration structure code existant)
- Debugging accéléré (analyse de stack traces, suggestions de fixes)
- Documentation automatique (génération de docstrings, README)

**✅ Ce qui ne change PAS :**
- Je reste responsable à 100% du code que je push
- Je review chaque ligne générée avant commit
- Je suis les mêmes standards de code et conventions
- Tous mes changements passent par pull request + review équipe

**📊 Transparence :**
- Sur mes PR, j'indiquerai clairement ce qui a été généré par IA vs écrit manuellement
- Je partagerai mes résultats après 2-3 semaines (gains de temps, problèmes rencontrés)
- Je suis ouvert à toute question ou inquiétude

**🤝 Et vous ?**
Si certains sont curieux, je peux organiser une démo rapide (15 min) pour montrer comment ça fonctionne concrètement.

**Ressources** :
- [Claude Code - Anthropic](https://docs.anthropic.com/claude-code)
- [Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)

N'hésitez pas si vous avez des questions !

Bien cordialement,
[Votre nom]

---

**💡 Points clés de ce template** :
- ✅ Ton professionnel et assertif (pas d'excuses)
- ✅ Transparence sur usage et limites
- ✅ Responsabilité clairement assumée
- ✅ Ouverture à la discussion
- ✅ Proposition de valeur (gain équipe potentiel)

---

### 🛡️ Gestion des 10 objections courantes

#### Objection 1 : "L'IA va écrire du code de mauvaise qualité"

**❌ Mauvaise réponse** :
```
"Non, Claude Code est très bon, fais-moi confiance."
```

**✅ Bonne réponse** :
```
"C'est une inquiétude légitime. Voici comment je gère la qualité :

1. Je review CHAQUE ligne générée (comme du code de junior dev)
2. J'exécute tous les tests (coverage ≥ 80%)
3. Mes PR passent par vous pour review classique
4. Si qualité insuffisante, je refuse le code généré

En pratique, Claude génère du code de qualité "mid-level dev" :
bon pour boilerplate, mais nécessite supervision pour logique métier complexe.

Tu veux qu'on fasse un test sur une PR réelle ensemble ?"
```

**Principe** : Reconnaître l'inquiétude + montrer processus de contrôle + proposer preuve concrète.

---

#### Objection 2 : "Tu vas nous remplacer avec ton IA"

**❌ Mauvaise réponse** :
```
"Mais non, l'IA ne peut pas tout faire !"
```
→ Défensif, minimise les capacités de l'IA

**✅ Bonne réponse** :
```
"Je comprends l'inquiétude. Voici la réalité :

Claude accélère les tâches répétitives (90% du temps),
mais il ne remplace pas l'intelligence humaine pour :
- Décisions d'architecture complexes
- Compréhension besoins métier
- Design UX/UI adapté utilisateurs
- Debugging de bugs très subtils
- Collaboration et communication équipe

Mon objectif n'est pas de remplacer qui que ce soit,
mais de libérer du temps pour se concentrer sur les tâches à haute valeur ajoutée.

D'ailleurs, si tu veux apprendre à l'utiliser aussi, je peux te montrer ?"
```

**Principe** : Reconnaître l'émotion + réalité factuelle + proposer inclusion.

---

#### Objection 3 : "C'est de la triche"

**❌ Mauvaise réponse** :
```
"Mais tout le monde le fait maintenant !"
```

**✅ Bonne réponse** :
```
"Intéressant point de vue. Allons au bout de la logique :

- Est-ce que utiliser Google pour chercher une solution = triche ?
- Est-ce que utiliser Stack Overflow = triche ?
- Est-ce que utiliser une librairie externe = triche ?
- Est-ce que utiliser un IDE avec autocomplétion = triche ?

Claude Code n'est qu'une évolution de l'autocomplétion.
La vraie compétence reste :
1. Savoir QUOI demander (problème à résoudre)
2. Savoir évaluer la QUALITÉ de la solution
3. Savoir l'ADAPTER au contexte

Le code généré n'est qu'une proposition. Je reste responsable du résultat final.

C'est comme dire qu'un architecte 'triche' en utilisant AutoCAD au lieu de dessiner à la main.
L'outil change, la compétence reste."
```

**Principe** : Recadrer la discussion + analogies + recentrer sur vraie compétence.

---

#### Objection 4 : "Tu ne vas plus rien apprendre"

**❌ Mauvaise réponse** :
```
"Si, je continue d'apprendre !"
```

**✅ Bonne réponse** :
```
"Excellente question. Voici mon expérience après X semaines :

J'apprends DIFFÉREMMENT, pas moins :
- Avant : J'apprenais en écrivant ligne par ligne
- Maintenant : J'apprends en LISANT et ÉVALUANT du code

Compétences renforcées :
✅ Lecture de code (review 10x plus de code qu'avant)
✅ Architecture (focus sur design vs syntaxe)
✅ Debugging (identifier bugs dans code généré = entraînement)
✅ Best practices (Claude applique patterns que je découvre)

Exemple concret : [Raconter 1 situation où tu as appris quelque chose grâce à Claude]

Paradoxalement, je lis PLUS de documentation maintenant,
car je passe moins de temps sur syntaxe et plus sur concepts."
```

**Principe** : Répondre avec expérience concrète + nuancer + donner exemple.

---

#### Objection 5 : "Les données du projet vont fuiter chez Anthropic"

**❌ Mauvaise réponse** :
```
"Non, c'est sécurisé."
```

**✅ Bonne réponse** :
```
"Question de sécurité légitime. Voici les faits :

**Politique Anthropic (vérifiable)** :
- Anthropic ne stocke PAS les conversations pour entraînement
- Pas de partage données avec tiers
- Conformité RGPD / SOC 2 Type II
- Documentation : https://docs.anthropic.com/privacy

**Bonnes pratiques que j'applique** :
✅ Jamais de credentials/secrets dans prompts
✅ Anonymisation données sensibles avant d'envoyer
✅ Utilisation en local (CLI) = pas de cloud tiers
✅ Configuration .gitignore pour logs Claude

**Si l'entreprise a politique strict** :
- Je peux utiliser version self-hosted (via API privée)
- Ou seulement sur code open-source / non-sensible

Tu veux qu'on vérifie avec la DSI ?"
```

**Principe** : Reconnaître inquiétude + faits vérifiables + proposer escalade si nécessaire.

---

#### Objection 6 : "Ça coûte cher en API"

**❌ Mauvaise réponse** :
```
"C'est pas si cher."
```

**✅ Bonne réponse** :
```
"Bonne question de ROI. Voici les chiffres réels :

**Coût Claude API** :
- ~$3-5 / million tokens input
- ~$15 / million tokens output
- En pratique : ~$0.10-0.50 par session de dev

**Mon usage réel (semaine type)** :
- 20 sessions de dev = ~$10/semaine
- Soit ~$40/mois

**ROI** :
- Temps économisé : ~10h/semaine (estimation conservative)
- Valeur temps : [Votre taux horaire] × 10h = [Calcul]
- ROI = [Calcul] / $40 = ~[X]x retour sur investissement

**Benchmark** : Coût d'une erreur en production = [Estimation] >> $40

Si besoin, je peux tracker mon usage précis et partager les métriques mensuellement."
```

**Principe** : Chiffres concrets + ROI calculé + proposition de suivi.

---

#### Objection 7 : "Comment on va maintenir du code qu'on n'a pas écrit ?"

**❌ Mauvaise réponse** :
```
"C'est facile, le code est bien documenté."
```

**✅ Bonne réponse** :
```
"Question clé sur maintenabilité. Voici comment je l'assure :

**Pendant génération** :
- J'exige documentation inline (docstrings, comments)
- Je demande tests unitaires systématiques
- Je vérifie lisibilité et respect conventions équipe

**Après génération** :
- Pull Request complète avec contexte IA
- Section 'Décisions de design' expliquant choix
- Tests de non-régression complets

**En pratique** :
Code généré par IA ≈ Code écrit par nouveau collègue
→ Même process de review et documentation

**Exemple de PR avec contexte IA** :
[Montrer template PR du Niveau 2 de la formation]

Si dans 6 mois personne ne comprend le code, c'est MA responsabilité,
pas celle de l'IA. Je m'engage à rendre le code maintenable."
```

**Principe** : Reconnaître enjeu + montrer processus + assumer responsabilité.

---

#### Objection 8 : "Les juniors ne vont plus apprendre les bases"

**❌ Mauvaise réponse** :
```
"Ils peuvent quand même apprendre."
```

**✅ Bonne réponse** :
```
"Excellent point sur formation. Voici ma vision :

**Pour juniors, progression en 3 étapes recommandée** :

**Étape 1 (0-6 mois)** : Apprendre SANS IA
- Écrire du code manuellement
- Comprendre fondamentaux (boucles, conditions, types)
- Debugging "à l'ancienne"

**Étape 2 (6-12 mois)** : Utiliser IA comme "coach"
- Générer code, puis l'analyser ligne par ligne
- Comparer sa solution vs solution IA
- Comprendre différences et pourquoi

**Étape 3 (12+ mois)** : Utiliser IA comme "assistant"
- Déléguer tâches répétitives
- Focus sur architecture et design
- Superviser qualité

**Analogie** : Apprendre à conduire
1. Conduite manuelle (bases)
2. Automatique + régulateur (assistance)
3. Voiture autonome supervisée (délégation)

Je suis dispo pour mentorer un junior sur cette approche si besoin."
```

**Principe** : Reconnaître enjeu pédagogique + proposer progression + offrir aide.

---

#### Objection 9 : "Et si Anthropic ferme demain ?"

**❌ Mauvaise réponse** :
```
"Ça n'arrivera pas."
```

**✅ Bonne réponse** :
```
"Question de risque technique valide. Voici ma stratégie de mitigation :

**Dépendance réduite** :
- Claude = outil d'accélération, pas de dépendance critique
- Je peux coder sans Claude (comme avant), juste plus lentement
- Code généré = code standard (pas de vendor lock-in)

**Alternatives disponibles** :
- OpenAI GPT-4 / GPT-4o
- GitHub Copilot
- Cursor IDE
- Continue (open-source)

**Plan de continuité** :
- Si Anthropic ferme : migration vers alternative en < 1 semaine
- Compétences transférables (prompting, patterns IA)
- Code déjà écrit reste fonctionnel

**Risque réel** : Comparable à "Et si GitHub ferme ?"
→ On migrera, mais business continue.

Le risque de NE PAS adopter l'IA (être dépassé par concurrence) > risque de l'adopter."
```

**Principe** : Reconnaître risque + plan de mitigation + relativiser.

---

#### Objection 10 : "Je préfère coder à la main, c'est plus satisfaisant"

**❌ Mauvaise réponse** :
```
"Tu vas changer d'avis quand tu verras la vitesse."
```

**✅ Bonne réponse** :
```
"Je respecte totalement cette position. Voici mon point de vue :

**Satisfaction du craft** :
- J'aimais aussi écrire chaque ligne
- Mais j'ai réalisé : satisfaction ≠ valeur produite

**Réflexion** :
- Écrire 100 lignes de CRUD = satisfaction faible (répétitif)
- Résoudre problème d'archi complexe = satisfaction haute

**Avec Claude Code** :
- Déléguer répétitif → Libère temps pour complexe
- Résultat : PLUS de satisfaction, pas moins

**Analogie** :
Menuisier :
- Scier planches à la main = satisfaisant ?
- Ou utiliser scie électrique et focus sur design meuble ?

**Mon approche** : Claude pour tâches <30 min, moi pour tâches >30 min
→ Je garde la partie intellectuelle stimulante

Mais je comprends si tu préfères rester 100% manuel.
L'important c'est que CHACUN trouve son workflow optimal."
```

**Principe** : Respecter choix + partager perspective + accepter diversité.

---

### 🎯 Exercice Pratique : Adaptez l'email d'annonce

**Durée** : 15 minutes

**Tâche** :
1. Prendre le template d'email ci-dessus
2. Adapter à VOTRE contexte :
   - Votre équipe (taille, maturité tech, culture)
   - Votre rôle (junior, senior, lead)
   - Vos cas d'usage spécifiques
3. Ajouter 1 exemple concret de votre domaine
4. Choisir le bon moment pour envoyer (pas avant weekend/vacances)

**Critères d'un bon email d'annonce** :
✅ Ton professionnel et assertif (pas d'excuses)
✅ Transparence sur usage ET limites
✅ Responsabilité clairement assumée
✅ Ouverture à la discussion
✅ Proposition de valeur pour l'équipe

**⚠️ Moment optimal pour annoncer** :
- ✅ Lundi/Mardi matin (semaine normale)
- ✅ Après 1-2 semaines d'utilisation perso (pour avoir exemples concrets)
- ✅ Avant d'avoir un problème (proactivité)
- ❌ Vendredi après-midi
- ❌ Veille de vacances
- ❌ Après un bug critique

---

### ✅ Checklist d'auto-évaluation

**Avant d'envoyer l'email d'annonce, vérifiez** :

**📧 Email préparé** :
- [ ] Email adapté à mon équipe
- [ ] Ton professionnel et assertif
- [ ] Cas d'usage concrets listés
- [ ] Limites et responsabilités clarifiées
- [ ] Proposition de démo incluse
- [ ] Liens vers ressources officielles

**🛡️ Objections anticipées** :
- [ ] J'ai lu les 10 objections courantes
- [ ] J'ai préparé mes réponses personnalisées
- [ ] J'ai des exemples concrets à partager
- [ ] Je connais la politique entreprise sur IA (si existe)

**🎯 Timing** :
- [ ] J'ai utilisé Claude Code pendant 1-2 semaines (exemples concrets)
- [ ] Moment optimal choisi (lundi/mardi matin)
- [ ] Pas de pression/deadline immédiate

**📊 Preuves préparées** :
- [ ] 1-2 PRs exemplaires prêtes à montrer
- [ ] Métriques de temps économisé (estimation)
- [ ] Template de documentation IA prêt

**🤝 Ouverture** :
- [ ] Prêt à faire démo 15 min si demandé
- [ ] Prêt à partager ressources formation
- [ ] Ouvert à feedback et ajustements

---

### 📊 Résultats attendus

**Après avoir annoncé votre utilisation de Claude Code** :

**Scénario 1 : Acceptation positive (60% cas)** :
- Équipe curieuse et ouverte
- Demandes de démo
- Adoption progressive par d'autres
→ **Action** : Organiser mini-workshop (15-30 min)

**Scénario 2 : Scepticisme constructif (30% cas)** :
- Questions sur qualité et sécurité
- Demande de preuves concrètes
- Période d'observation
→ **Action** : Partager métriques après 2-3 semaines

**Scénario 3 : Opposition forte (10% cas)** :
- Refus catégorique
- Tensions dans l'équipe
- Politique entreprise interdisant IA
→ **Action** : Escalader vers management + vérifier politique officielle

**Dans TOUS les cas** :
- ✅ Transparence maintenue
- ✅ Responsabilité assumée
- ✅ Communication ouverte

---

### 💡 Conseils avancés

**1. Créer des alliés** :
- Identifier 1-2 collègues ouverts à l'IA
- Leur faire essayer Claude Code en pair programming
- Ils deviennent ambassadeurs naturels

**2. Documenter vos succès** :
- Tenir journal des gains de temps
- Capturer screenshots de before/after
- Collecter témoignages positifs

**3. Partager vos échecs aussi** :
- Montrer bugs détectés en review
- Expliquer comment vous avez corrigé
- Preuve de votre responsabilité

**4. Proposer formation équipe** :
- Mini-workshop interne (30 min)
- Pair programming avec Claude
- Partage de templates et commandes slash

**5. Escalader si besoin** :
- Si opposition forte : impliquer manager/CTO
- Demander validation officielle
- Proposer période d'essai (1 mois) avec métriques

---

### 🎯 Prochaine étape

Une fois que vous avez annoncé votre utilisation de Claude Code :
- **Niveau 1** : Vous apprendrez à expliquer votre workflow en détail (démo live)
- **Niveau 2** : Vous apprendrez à documenter code généré par IA (PR templates)
- **Niveau 3** : Vous apprendrez à impliquer l'équipe (workshops multi-agents)

**Principe** : Communication progressive
- Niveau 0 : Annoncer (email)
- Niveau 1 : Expliquer (démo)
- Niveau 2 : Prouver (PR documentées)
- Niveau 3 : Former (workshop)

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
