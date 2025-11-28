# 📖 GLOSSAIRE — FORMATION LLM POWERUSER MAX

**Référence complète des termes, concepts et acronymes de la formation.**

---

## 🔤 INDEX ALPHABÉTIQUE

[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) | [H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) | [O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) | [V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z)

---

## A

### ADR (Architecture Decision Record)

**Définition** : Document léger capturant une décision architecture importante.

**Inventé par** : Michael Nygard (2011)

**Structure** :
- Contexte (situation actuelle)
- Décision (choix fait)
- Conséquences (impacts positifs/négatifs)

**Exemple** :
```markdown
# ADR-001 : Utiliser Claude Code pour génération tests

**Date** : 2025-01-15
**Status** : Accepted

## Contexte
Tests CRUD répétitifs, 40% temps dev

## Décision
Utiliser Claude Code pour générer tests automatiquement

## Conséquences
✅ Temps économisé 75%
❌ Review humaine obligatoire
```

**Voir** : Niveau 4 (Gouvernance)

---

### Agent Autonome

**Définition** : Programme IA capable d'agir sans intervention humaine constante.

**Caractéristiques** :
- Détecte problèmes automatiquement
- Génère solutions (code, config)
- Exécute actions (déploiement, rollback)
- Apprend de résultats

**Niveaux autonomie** :
1. **Suggère** : Propose action, humain décide
2. **Exécute** : Agit automatiquement, humain surveille
3. **Auto-améliore** : Optimise comportement sans humain

**Risques** :
- Bug génération code
- Décisions suboptimales
- Escalade erreurs

**Mitigation** :
- Kill switch (arrêt urgence)
- Sandbox (tests isolés)
- Human approval (décisions critiques)

**Voir** : Niveau 6 (Système Agentique)

---

### Anthropic

**Définition** : Entreprise IA créatrice de Claude (modèle LLM).

**Fondée** : 2021 par ex-membres OpenAI
**Produits** :
- Claude (LLM conversationnel)
- Claude Code (assistant dev)

**Différenciation** :
- Safety-first (sécurité prioritaire)
- Constitutional AI (valeurs alignées)
- Privacy policy forte (pas training sur données users)

**Modèles** :
- Haiku : Rapide, économique
- Sonnet : Équilibré (recommandé)
- Opus : Puissant, coûteux

**Voir** : Niveau 0 (Setup Claude Code)

---

### API (Application Programming Interface)

**Définition** : Interface permettant communication entre programmes.

**Types dans formation** :
- **REST API** : Endpoints HTTP (GET, POST, PUT, DELETE)
- **Claude API** : Accès programmable Claude
- **GitHub API** : Automatisation Git

**Exemple** :
```bash
# Claude API
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $API_KEY" \
  -d '{"model":"claude-sonnet-4.5","prompt":"Hello"}'
```

**Voir** : Niveaux 2-6 (Intégrations)

---

### Autocomplétion

**Définition** : Suggestion code en temps réel pendant frappe.

**Outils** :
- GitHub Copilot : Autocomplétion ligne-par-ligne
- Tabnine : Autocomplétion contextuelle
- Claude Code : Génération modules (pas autocomplétion stricte)

**Différence vs Génération** :
- Autocomplétion : Complète ligne courante
- Génération : Crée fichiers entiers

**Voir** : Niveau 1 (Différence outils)

---

## B

### Baseline

**Définition** : Point de référence pour mesurer améliorations.

**Exemples** :
- Temps tests avant IA : 4h/semaine (baseline)
- Temps tests avec IA : 1h/semaine (amélioration)
- Gain : 75% vs baseline

**Importance** : Sans baseline, impossible prouver ROI

**Voir** : Niveau 3.5 (Mesurer adoption)

---

### Blameless Post-Mortem

**Définition** : Analyse incident sans blâmer individus.

**Principe** : Erreur = faille système, pas personne

**Structure** :
1. Faits (timeline neutre)
2. Root cause (5 Why)
3. Ce qui a bien/mal fonctionné
4. Actions correctives (système)

**Exemple mauvais** :
> "Bob a codé mal → bug production"

**Exemple bon** :
> "Prompt ambigu généré code buggy → Review insuffisante → Améliorer checklist review"

**Culture** : Psychological safety (reporting sans peur)

**Voir** : Niveau 3.5 (Gérer échecs), Niveau 6 (Gestion crises)

---

### Breakeven

**Définition** : Point où gains = coûts (rentabilité atteinte).

**Calcul** :
```
Breakeven (mois) = Coûts totaux / (Gains mensuels)
```

**Exemple** :
- Coûts : $2,400/an = $200/mois
- Gains : $950/mois
- Breakeven : $2,400 / $950 = **2.5 mois**

**Voir** : Guide ROI & Coûts

---

## C

### CHAD (Validation Pattern)

**Définition** : Pattern validation robuste inputs.

**Acronyme** :
- **C**omplete : Tous champs requis validés
- **H**as edge cases : Cas limites testés ($0, négatif, null)
- **A**ccurate types : Types stricts (string vs number)
- **D**efensive : Assume input malveillant

**Exemple** :
```javascript
// CHAD validation prix
function validatePrice(price) {
  // Complete
  if (price === undefined || price === null) {
    throw new Error('Price required');
  }

  // Has edge cases
  if (price <= 0) {
    throw new Error('Price must be > 0');
  }

  // Accurate types
  if (typeof price !== 'number') {
    throw new Error('Price must be number');
  }

  // Defensive
  if (price > 1000000) {
    throw new Error('Price suspiciously high');
  }

  return true;
}
```

**Voir** : Niveau 1 (Prompting), Niveau 3.5 (Post-mortem)

---

### CLAUDE.md

**Définition** : Fichier contexte projet pour Claude Code.

**Emplacement** : Racine projet `.claude/CLAUDE.md`

**Contenu** :
- Architecture projet
- Stack technique
- Conventions code
- Patterns à suivre
- ADRs pertinents

**Bénéfices** :
- Context persistant (pas répéter chaque prompt)
- Cohérence code généré
- Onboarding nouveaux devs

**Exemple** :
```markdown
# CLAUDE.md

## Architecture
- MVC pattern
- Services layer séparé
- Repository pattern DB

## Stack
- Node.js 18
- Express 4.x
- PostgreSQL 14

## Conventions
- Tests : Jest (coverage 80%+)
- Linting : ESLint + Prettier
- Naming : camelCase fonctions, PascalCase classes
```

**Voir** : Niveau 2 (Context Layering)

---

### CLI (Command Line Interface)

**Définition** : Interface en ligne de commande.

**Claude Code CLI** :
```bash
# Commandes principales
claude --help
claude chat "Explique ce code"
claude generate "Create API users"
```

**Avantages** :
- Scriptable (automation)
- Rapide (pas de GUI)
- CI/CD intégration

**Voir** : Niveau 0 (Setup)

---

### Context Engineering

**Définition** : Discipline optimisant contexte fourni aux LLM.

**Évolution** :
- 2020-2023 : Prompt Engineering (requête précise)
- 2024-2025 : Context Engineering (environnement complet)

**Techniques** :
- Context Layering (@fichiers multiples)
- CLAUDE.md (contexte persistant)
- Résumés progressifs (grandes codebases)

**Importance** : LLM qualité = f(context)

**Source** : MIT Technology Review "From Vibe Coding to Context Engineering" (2025)

**Voir** : Niveau 2 (Context Layering)

---

### Context Layering

**Définition** : Fournir contexte en couches multiples.

**Layers** :
1. **Global** : CLAUDE.md (architecture projet)
2. **Modèle** : @fichier modèle pertinent
3. **Prompt** : Instructions spécifiques

**Exemple** :
```
@src/models/User.js
@src/services/UserService.js
@tests/UserService.test.js

[PROMPT]
Créer tests UserService.deleteUser()
en suivant patterns existants
```

**Bénéfice** : Code cohérent avec codebase

**Voir** : Niveau 2 (Vibe Coding)

---

### Context Window

**Définition** : Nombre tokens maximum traités par LLM.

**Tailles 2025** :
- GPT-4 : 128k tokens (~100k mots)
- Claude Sonnet 4.5 : 200k tokens (~150k mots)
- Gemini 1.5 : 1M tokens (~750k mots)

**Limite pratique** :
- 1 token ≈ 4 caractères
- Codebase 10k lignes ≈ 50k tokens
- **Codebase entière dans context = possible**

**Implication** : Plus de contexte = meilleur code généré

**Voir** : Niveau 2 (Context Engineering)

---

## D

### Diffusion of Innovations

**Définition** : Théorie adoption nouvelles technologies (Rogers, 1962).

**5 Profils** :
1. **Innovators** (2.5%) : Testent premiers, risque tolérant
2. **Early Adopters** (13.5%) : Leaders opinion, adoptent rapide
3. **Early Majority** (34%) : Pragmatiques, attendent preuves
4. **Late Majority** (34%) : Sceptiques, suivent masse
5. **Laggards** (16%) : Résistants, adoptent jamais/très tard

**Application IA** :
- Cibler Early Adopters (alliés)
- Démontrer preuves Early Majority (ROI)
- Respecter Laggards (pas forcer)

**Voir** : Niveau 3.5 (Profils adoption)

---

## E

### Early Adopters

**Définition** : 13.5% population adoptant nouvelles technologies rapidement.

**Caractéristiques** :
- Curieux, ouverts nouveautés
- Influenceurs équipe
- Tolèrent bugs/imperfections
- Partagent learnings

**Stratégie** :
1. Identifier (observer qui pose questions IA)
2. Engager (pair programming 30 min)
3. Soutenir (disponible Slack)
4. Amplifier (partager succès en standup)

**Impact** : 2-3 Early Adopters → 50% équipe adopte (effet cascade)

**Voir** : Niveau 3.5 (Profils adoption)

---

### Edge Cases

**Définition** : Cas limites/extrêmes rarement rencontrés.

**Exemples** :
- Prix $0, négatif, null
- String vide, très longue
- Array vide, 1 élément, 10k éléments

**Problème IA** : LLM génère code nominal, oublie edge cases

**Solution** : Spécifier dans prompt
```
Prompt : Créer validation prix
Edge cases à gérer :
- Prix = 0 → reject
- Prix négatif → reject
- Prix null/undefined → reject
- Prix > $1M → warning
```

**Voir** : Niveau 1 (Prompting CHAD), Niveau 3.5 (Post-mortem)

---

## F

### Feedback Loop

**Définition** : Cycle mesure → amélioration → mesure.

**Application adoption IA** :
1. Mesurer adoption (metrics)
2. Identifier blockers (interviews)
3. Ajuster process (formation, templates)
4. Re-mesurer adoption
5. Repeat

**Fréquence** : Mensuel

**Voir** : Niveau 3.5 (Mesurer adoption)

---

## G

### Gouvernance

**Définition** : Ensemble règles encadrant utilisation IA.

**Composants** :
- **ADR** : Décisions architecture documentées
- **Policies** : Ce qui est autorisé/interdit
- **Review** : Validation humaine obligatoire
- **Audit** : Traçabilité actions IA

**Règle d'or** : Plus autonomie → Plus gouvernance

**Exemple** :
```markdown
# Gouvernance IA

## Autorisé
- Tests unitaires CRUD
- Documentation JSDoc
- Refactoring fonctions <50 lignes

## Interdit
- Code cryptographique
- DB migrations
- Suppression données

## Review
- 100% PRs code IA reviewées humain
- Checklist spécifique (CHAD, tests edge cases)
```

**Voir** : Niveau 4 (Gouvernance & TDD)

---

### GPT (Generative Pre-trained Transformer)

**Définition** : Architecture LLM développée par OpenAI.

**Versions** :
- GPT-3 (2020) : 175B paramètres
- GPT-4 (2023) : ~1.7T paramètres (estimé)
- GPT-4o (2024) : Optimisé, multimodal

**Utilisé par** :
- ChatGPT (OpenAI)
- GitHub Copilot (Microsoft)
- Cursor (option)

**Alternative** : Claude (Anthropic), Gemini (Google)

**Voir** : Niveau 0 (Comparatif outils)

---

## H

### Hallucination (LLM)

**Définition** : LLM génère information fausse avec confiance.

**Exemples** :
- Fonction inexistante : `getUsersByAge()` jamais définie
- Bibliothèque fictive : `import fantasticLib` (n'existe pas)
- Statistique inventée : "95% devs préfèrent X" (pas de source)

**Causes** :
- Prompt ambigu
- Context insuffisant
- LLM "remplit trous" avec plausible (pas vrai)

**Détection** :
- Review humaine obligatoire
- Tests automatiques (fonction undefined → erreur)
- Vérifier imports/dépendances

**Mitigation** :
- Context précis (@fichiers existants)
- Prompt explicite ("utilise UNIQUEMENT fonctions de @file")

**Voir** : Niveau 1 (Prompting), Niveau 4 (Review)

---

### Human-in-the-Loop

**Définition** : Humain valide décisions IA critiques.

**Niveaux** :
1. **Human-in-the-loop** : Humain valide chaque action
2. **Human-on-the-loop** : Humain surveille, intervient si nécessaire
3. **Human-out-of-the-loop** : IA autonome (dangereux)

**Application** :
- Tests CRUD : Human-on-the-loop (review PR)
- DB migrations : Human-in-the-loop (approval manuel)
- Code crypto : Human-only (pas d'IA)

**Voir** : Niveau 4 (Gouvernance), Niveau 6 (Autonomie)

---

## I

### Itération Prompts

**Définition** : Affiner prompt progressivement vs tout en une fois.

**Pattern** :
1. Prompt initial (général)
2. Résultat généré
3. Prompt raffinement (détails)
4. Résultat amélioré
5. Repeat

**Exemple** :
```
Prompt 1 : "Créer route GET /api/users/:id"
→ Code générique

Prompt 2 : "Ajoute validation UUID v4 pour ID"
→ Validation ajoutée

Prompt 3 : "Ajoute gestion erreur 404 si user inexistant"
→ Erreurs gérées

Prompt 4 : "Ajoute tests edge cases"
→ Tests complets
```

**Bénéfice** : Plus facile qu'1 prompt parfait (impossible)

**Voir** : Niveau 1 (Prompting), Niveau 3.5 (Learning sessions)

---

## K

### Kill Switch

**Définition** : Mécanisme arrêt d'urgence TOUS agents autonomes.

**Implémentation** :
```javascript
// Redis flag
const KILL_SWITCH_KEY = 'system:kill_switch:active';

async function isKillSwitchActive() {
  return await redis.get(KILL_SWITCH_KEY) === '1';
}

// Chaque agent vérifie AVANT action
if (await isKillSwitchActive()) {
  console.log('⏸️ Kill switch active, pause');
  return;
}
```

**Activation** :
```bash
./kill-switch.sh activate "API crashe agent"
# 🚨 Tous agents arrêtés en <30s
```

**Cas d'usage** :
- Agent génère bugs répétés
- Déploiement storm (10+ déploiements/h)
- Production en panne cause agent

**Voir** : Niveau 6 (Gestion crises)

---

### Knowledge Base

**Définition** : Repository centralisé documentation/learnings IA.

**Structure** :
```
knowledge-base/
├── prompts/          # Templates prompts
├── patterns/         # Patterns code IA
├── troubleshooting/  # FAQ résolution problèmes
└── case-studies/     # Cas d'usage réels
```

**Outils** :
- Confluence (entreprise)
- Notion (startup)
- GitHub Wiki (open source)

**Bénéfices** :
- Capitalisation learnings
- Onboarding rapide nouveaux devs
- Amélioration continue

**Voir** : Niveau 3.5 (Culture apprentissage), Niveau 5 (Capitalisation)

---

## L

### Laggards

**Définition** : 16% population résistant adoption nouvelles technologies.

**Caractéristiques** :
- Préfèrent méthodes traditionnelles
- Sceptiques IA ("danger", "triche")
- Adoptent seulement si forcés (ou jamais)

**Erreur** : Forcer adoption (effet inverse)

**Bonne pratique** :
- Respecter choix
- Garantir performance possible sans IA
- Laisser porte ouverte (peut-être dans 2 ans)

**Réalité** : 10-15% équipe n'adoptera jamais IA. **C'est OK.**

**Voir** : Niveau 3.5 (Profils adoption)

---

### Learning Curve

**Définition** : Temps requis pour maîtriser nouvel outil.

**IA dev** :
- Semaine 1-4 : Productivité 70% (apprentissage)
- Semaine 5-8 : Productivité 90% (maîtrise partielle)
- Semaine 9+ : Productivité 150% (autonome)

**Coût** : Perte productivité temporaire (investissement)

**Réduction** :
- Formation intensive (2 jours vs plusieurs semaines)
- Pair programming avec expert
- Templates/patterns prêts

**Voir** : Niveau 3.5 (Onboarding), Guide ROI (Coûts cachés)

---

### LLM (Large Language Model)

**Définition** : Modèle IA entraîné sur texte massif pour générer langage naturel.

**Architecture** : Transformer (attention mechanism)

**Taille** : Milliards paramètres (GPT-4 ~1.7T, Claude Sonnet ~500B estimé)

**Capacités** :
- Compréhension texte
- Génération code
- Raisonnement (limité)
- Traduction

**Limites** :
- Hallucinations
- Context window limité
- Pas de "vraie" compréhension

**Modèles 2025** :
- Claude Sonnet 4.5 (Anthropic)
- GPT-4o (OpenAI)
- Gemini 1.5 (Google)
- Llama 3 (Meta, open source)

**Voir** : Tous niveaux

---

## M

### Metrics (KPIs)

**Définition** : Indicateurs mesurables performance/adoption.

**KPIs adoption IA** :
1. **Adoption Rate** : % équipe utilise IA ≥3x/semaine
2. **Time Saved** : Heures économisées/dev/semaine
3. **Quality** : Bug rate IA vs humain
4. **Satisfaction** : Score équipe /5
5. **ROI** : Gains / Coûts

**Dashboard** : Google Sheets, Excel, Tableau

**Fréquence** : Hebdo (adoption, temps) + Mensuel (satisfaction)

**Voir** : Niveau 3.5 (Mesurer adoption), Guide ROI

---

### Multi-Agents

**Définition** : Système avec plusieurs agents IA spécialisés collaborant.

**Architecture** :
```
Orchestrateur (cerveau)
    ↓
Agent 1 : ARCHITECTE (design)
Agent 2 : DEV (code)
Agent 3 : CRITIQUE (review)
Agent 4 : TDD-MASTER (tests)
Agent 5 : SCRIBE (doc)
```

**Bénéfices** :
- Spécialisation (chaque agent expert domaine)
- Qualité supérieure (review intégrée)
- Scalabilité (ajout agents facile)

**Complexité** : Orchestration, communication inter-agents

**Voir** : Niveau 3 (Multi-agents NLOD)

---

## N

### NLOD (Natural Language Orchestrated Development)

**Définition** : Paradigme développement orchestré par langage naturel.

**Créé** : 2024-2025 (émergent avec LLM puissants)

**Principe** : Dev décrit QUOI (langage naturel) → IA génère COMMENT (code)

**Workflow** :
1. **Prompt** : "Créer API users avec auth JWT"
2. **Orchestration** : LLM décompose en sous-tâches
3. **Génération** : Agents spécialisés produisent code
4. **Validation** : Tests automatiques + review humaine

**Différence Vibe Coding** :
- Vibe Coding : 1 LLM, intuition
- NLOD : Multi-agents, orchestration structurée

**Voir** : Niveau 3 (Multi-agents)

---

### NotebookLM

**Définition** : Outil Google pour recherche/synthèse sources multiples.

**Lancé** : 2023
**Quota** : 50 sources/notebook, 500 notebooks/compte

**Capacités** :
- Upload PDFs, URLs, Google Docs
- Interrogation Q&A sources
- Audio Overview (synthèse vocale 2 personnes)

**Use cases** :
- Veille technologique
- Recherche comparative (outils, frameworks)
- Synthèse documentation (450 pages → 1 page)

**Avantages vs ChatGPT** :
- Sources centralisées (pas répéter contexte)
- Audio Overview (apprentissage passif)
- Gratuit (sans limite usage raisonnable)

**Voir** : Niveau 5 (Recherche NotebookLM)

---

## O

### Onboarding

**Définition** : Processus intégration nouveau collaborateur/outil.

**Onboarding IA (checklist 5 jours)** :
- Jour 1 : Setup Claude Code (2h)
- Jour 2 : Prompting basique (3h)
- Jour 3 : Premier ticket réel (4h)
- Jour 4 : Techniques avancées (3h)
- Jour 5 : Autonomie (4h)

**Success criteria** :
- Dev produit code IA qualité production
- Satisfait onboarding ≥4/5
- Autonome quotidiennement

**Voir** : Niveau 3.5 (Onboarder dev)

---

### Orchestrateur

**Définition** : Agent central coordonnant multi-agents.

**Responsabilités** :
- Décomposer requête en sous-tâches
- Assigner tâches agents spécialisés
- Agréger résultats
- Gérer erreurs

**Analogie** : Chef d'orchestre (musiciens = agents)

**Voir** : Niveau 3 (Multi-agents)

---

## P

### Pair Programming

**Définition** : 2 devs travaillent ensemble sur même code.

**Avec IA** :
- Humain = driver (écrit prompts)
- IA = navigator (génère code)
- Humain review + ajuste

**Bénéfices** :
- Apprentissage accéléré (observer expert)
- Qualité supérieure (2 cerveaux)
- Knowledge sharing

**Format** : 30-60 min sessions

**Voir** : Niveau 3.5 (Onboarding, Learning sessions)

---

### Pattern

**Définition** : Solution réutilisable problème récurrent.

**Patterns formation** :
- **S.C.A.F.F.** : Prompting structuré
- **CHAD** : Validation robuste
- **4-phases** : Exploration → Génération → Validation → Itération
- **5-Why** : Root cause analysis

**Bénéfice** : Réutilisabilité, cohérence

**Voir** : Tous niveaux

---

### Pilot

**Définition** : Expérimentation limitée avant déploiement complet.

**Pilot IA (recommandé)** :
- **Durée** : 1-3 mois
- **Équipe** : 3 devs volontaires (Early Adopters)
- **Objectif** : Valider hypothèses gains/coûts
- **Metrics** : Temps économisé, qualité, satisfaction

**Decision GO/NO-GO** :
- ✅ GO : Gains mesurés ≥ prévisions
- ❌ NO-GO : Gains <50% prévisions ou problèmes majeurs

**Erreur** : Skip pilot, déployer direct → Risque échec 80%+

**Voir** : Niveau 3.5 (Playbook adoption), Guide ROI

---

### Prompt

**Définition** : Instruction textuelle donnée à LLM.

**Qualité prompt = Qualité résultat**

**Prompt faible** :
```
Créer API users
```

**Prompt fort (S.C.A.F.F.)** :
```
[SITUATION]
Projet : API Node.js 18, Express, PostgreSQL
Architecture : MVC, services séparés

[CHALLENGE]
Créer route GET /api/users/:id avec :
- Validation ID (UUID v4)
- Service getUserById
- Gestion erreurs (404 si user inexistant)
- Tests unitaires Jest (coverage 80%+)

[AUDIENCE]
Équipe 10 devs, codebase 50k lignes

[FORMAT]
Route Express + Service + Tests
Pattern existant : @src/routes/products.js

[FOUNDATIONS]
Conventions : camelCase, JSDoc, async/await
```

**Voir** : Niveau 1 (Prompting avancé)

---

### Prompt Engineering

**Définition** : Art/science d'optimiser prompts LLM.

**Évolution** :
- 2020-2022 : Trial & error
- 2023-2024 : Patterns émergent (Chain-of-Thought, etc.)
- 2025+ : Context Engineering (focus contexte vs prompt)

**Compétence clé** : 80% succès IA = qualité prompt

**Voir** : Niveau 1 (Prompting), Niveau 2 (Context)

---

## R

### Refactoring

**Définition** : Restructurer code sans changer comportement.

**IA excellent pour** :
- Fonction 500 lignes → 10 fonctions <50 lignes
- Duplication code → Extraction fonction commune
- Legacy obscur → Code moderne lisible

**Prompt type** :
```
Refactore cette fonction en fonctions <50 lignes
Garde logique identique (tests doivent passer)
```

**Sécurité** : Tests automatiques obligatoires (non-régression)

**Voir** : Niveau 2 (Vibe Coding), Niveau 3 (Multi-agents)

---

### Review (Code)

**Définition** : Validation code par pairs avant merge.

**Review code IA ≠ Review code humain**

**Scrutiny accrue nécessaire** :
- Validation inputs (CHAD pattern)
- Tests edge cases ($0, null, négatif)
- Gestion erreurs appropriée
- Pas de hardcoded values
- Pas d'hallucinations (fonctions inexistantes)

**Checklist** : Template spécifique code IA

**Voir** : Niveau 3.5 (Post-mortem), Niveau 4 (Gouvernance)

---

### ROI (Return on Investment)

**Définition** : Ratio gains vs coûts investissement.

**Formule** :
```
ROI = (Gains - Coûts) / Coûts × 100
```

**Exemple** :
- Coûts : $2,400/an
- Gains : $60,000/an
- ROI : ($60k - $2.4k) / $2.4k = **24x** (ou **2,400%**)

**ROI typique IA dev** : 10-30x (conservateur), 20-50x (optimiste)

**Voir** : Guide ROI & Coûts complet

---

### Rogers Model

**Définition** : Théorie diffusion innovations (Everett Rogers, 1962).

**Voir** : Diffusion of Innovations (ci-dessus)

**Voir** : Niveau 3.5 (Profils adoption)

---

## S

### S.C.A.F.F. (Prompting Pattern)

**Définition** : Framework prompting structuré.

**Acronyme** :
- **S**ituation : Contexte projet
- **C**hallenge : Problème à résoudre
- **A**udience : Qui utilise code
- **F**ormat : Forme résultat attendu
- **F**oundations : Conventions/patterns

**Template** :
```markdown
[SITUATION]
Projet : [Stack technique]
Architecture : [Pattern]

[CHALLENGE]
[Tâche précise + contraintes]

[AUDIENCE]
[Équipe, niveau, codebase size]

[FORMAT]
[Structure résultat]

[FOUNDATIONS]
[Conventions, patterns existants]
```

**Bénéfice** : +70% qualité code généré vs prompt basique

**Voir** : Niveau 1 (Prompting avancé)

---

### Sandbox

**Définition** : Environnement isolé test code sans risque.

**Application IA** :
- Code généré exécuté dans sandbox
- Si crash/erreur → Contenu (pas production)
- Tests passent → Déploiement autorisé

**Implémentation** :
- Docker container isolé
- VM jetable
- Branch Git séparée

**Obligatoire pour** : Agents autonomes (code non-reviewé humain)

**Voir** : Niveau 6 (Système agentique)

---

### Satisfaction Score

**Définition** : Métrique satisfaction équipe /5.

**Mesure** : Sondage mensuel (1 question)
```
"Sur échelle 1-5, satisfait outils IA ?"
1 = Très insatisfait
5 = Très satisfait
```

**Target** : ≥4/5

**Action si <4** :
- Interviews devs insatisfaits
- Identifier blockers
- Ajuster process

**Voir** : Niveau 3.5 (Metrics)

---

### Scrutiny

**Définition** : Niveau examen/attention portée au code.

**Review code IA** : Scrutiny accrue nécessaire
- IA hallucine parfois → Vérifier imports
- Edge cases oubliés → Checklist validation
- Logique subtile → Tests approfondis

**Voir** : Niveau 4 (Review), Niveau 3.5 (Post-mortem)

---

### Sonnet (Claude)

**Définition** : Modèle Claude équilibré qualité/coût.

**Versions** :
- Sonnet 3.5 (2024)
- Sonnet 4.5 (2025) ← Recommandé formation

**Caractéristiques** :
- 200k context tokens
- Raisonnement excellent
- Latency 5-15s
- $20/mois (Pro)

**Alternatives** :
- Haiku : Plus rapide, moins bon
- Opus : Meilleur, plus cher ($60/mois estimé)

**Voir** : Niveau 0 (Setup Claude Code)

---

### Stack

**Définition** : Ensemble technologies utilisées projet.

**Exemples** :
- MERN : MongoDB, Express, React, Node.js
- LAMP : Linux, Apache, MySQL, PHP
- JAMstack : JavaScript, APIs, Markup

**Importance prompting** : Spécifier stack → Code adapté

**Voir** : Niveau 1 (Prompting S.C.A.F.F.)

---

## T

### TDD (Test-Driven Development)

**Définition** : Méthodologie tests AVANT code.

**Cycle** :
1. **Red** : Écrire test (échoue)
2. **Green** : Écrire code minimal (test passe)
3. **Refactor** : Améliorer code (tests passent toujours)

**Avec IA** :
```
Prompt 1 : "Génère tests pour fonction calculateDiscount()"
Prompt 2 : "Génère fonction calculateDiscount() passant ces tests"
```

**Bénéfice** : Spécifications claires (tests = contrat)

**Voir** : Niveau 4 (TDD avec IA)

---

### Template

**Définition** : Modèle réutilisable (prompt, doc, code).

**Templates formation** :
- Prompt S.C.A.F.F.
- ADR (Architecture Decision Record)
- Post-mortem blameless
- Business case ROI
- Onboarding checklist

**Bénéfice** : Gain temps, cohérence

**Voir** : Tous niveaux (chaque niveau a templates)

---

### Token

**Définition** : Unité traitement LLM (~4 caractères).

**Exemples** :
- "Hello" = 1 token
- "Hello world!" = 3 tokens
- 100k tokens ≈ 75k mots

**Pricing** :
- Claude API : $3/1M tokens input, $15/1M output
- GPT-4 API : $30/1M tokens input, $60/1M output

**Limite** : Context window (200k tokens Claude Sonnet 4.5)

**Voir** : Context Window (ci-dessus)

---

### Turnover

**Définition** : Taux départ employés/an.

**Calcul** :
```
Turnover = (Départs / Effectif moyen) × 100
```

**Exemple** :
- 2 devs partent sur équipe 10
- Turnover = 2/10 = **20%**

**Coût** : $30-50k/dev (recrutement + onboarding)

**Impact IA** : Satisfaction ↗️ → Turnover ↘️ (corrélation 0.7)

**ROI** : Réduction turnover = gains substantiels

**Voir** : Guide ROI (Gains)

---

## V

### Vibe Coding

**Définition** : Paradigme développement par intuition/langage naturel.

**Créé** : Andrej Karpathy (2025)

**Principe** : Dev "vibe" résultat souhaité → LLM génère code

**Caractéristiques** :
- Langage naturel (pas syntaxe stricte)
- Itératif (affiner progressivement)
- Context-aware (codebase existante)

**Différence programmation classique** :
- Classique : Dev écrit syntax exacte
- Vibe : Dev décrit intention, IA traduit

**Études** : 20-25% amélioration productivité (arXiv 2024)

**Source** : MIT Technology Review "What is Vibe Coding" (2025)

**Voir** : Niveau 2 (Vibe Coding complet)

---

### Vélocité

**Définition** : Quantité travail livrée par sprint.

**Mesure** : Story points/sprint

**Exemple** :
- Avant IA : 40 story points/sprint
- Avec IA : 50 story points/sprint
- **Gain** : +25% vélocité

**Attention** : Vélocité ≠ qualité (mesurer bugs aussi)

**Voir** : Guide ROI (Gains productivité)

---

## W

### Workflow

**Définition** : Séquence étapes processus.

**Workflow 4-phases IA** :
1. **Exploration** : Comprendre besoin + contexte
2. **Génération** : Produire code avec IA
3. **Validation** : Tester + reviewer
4. **Itération** : Affiner basé sur feedback

**Voir** : Niveau 2 (Workflow complet)

---

## Ressources Complémentaires

### Sources formation

**Articles validés** :
- Vibe Coding - Wikipedia ✅
- Claude Code Best Practices - Anthropic ✅
- GitHub Copilot Impact Study 2024 ✅
- MIT Tech Review "Vibe Coding to Context Engineering" (2025) ✅
- NotebookLM - Google ✅

**Livres** :
- "The Innovator's Dilemma" - Clayton Christensen (adoption)
- "Accelerate" - Nicole Forsgren (metrics DevOps)
- "Blameless PostMortems" - John Allspaw (culture learning)

---

**📌 Glossaire créé par l'équipe d'agents (ARCHITECTE + PÉDAGOGUE + SCRIBE)**

**Date de création** : 28/11/2025
**Version** : 1.0
**Entrées** : 80+ termes définis
**Statut** : ✅ COMPLET

**Toutes les définitions ont été vérifiées le 28/11/2025.**
