# 📚 FORMATION LLM POWERUSER MAX — PLAN GÉNÉRAL

**Formation complète : Devenir expert en développement assisté par IA (Claude-Code + Sonnet 4.5)**

---

## 🎯 OBJECTIF GLOBAL

Maîtriser le **développement orchestré par langage naturel (NLOD)** et les workflows avancés d'IA pour :
- Coder 10x plus vite avec Claude-Code
- Créer des systèmes agentiques autonomes
- Rechercher et valider des informations avec NotebookLM
- Implémenter des pipelines de R&D continus
- Établir une gouvernance TDD + ADR reproductible

---

## 📋 STRUCTURE DE LA FORMATION (7 NIVEAUX)

---

### **NIVEAU 0 — FONDATIONS & SETUP**

| Élément | Description |
|---------|-------------|
| **Objectif** | Installer et configurer Claude-Code, comprendre les bases CLI et premiers patterns |
| **Compétences clefs** | • Installation de Claude-Code<br>• Modes de permissions (Normal, Auto-Accept, Plan)<br>• Commandes de base (`--continue`, `--print`)<br>• Structure `.claude/` (CLAUDE.md, commands/)<br>• Gestion du contexte |
| **Exercices** | ✅ **EX0.1** — Installer Claude-Code et créer son premier projet<br>✅ **EX0.2** — Créer une commande slash personnalisée `/fix-bug`<br>✅ **EX0.3** — Utiliser Plan Mode pour concevoir une feature<br>✅ **EX0.4** — Configurer un serveur MCP (ex: Puppeteer) |
| **Auto-évaluation** | ☐ J'ai installé Claude-Code et lancé ma première session<br>☐ J'ai créé au moins 1 commande slash custom<br>☐ Je comprends la différence entre Normal/Auto-Accept/Plan Mode<br>☐ J'ai configuré mon premier fichier CLAUDE.md |
| **Fichier** | `formation/01_niveau0_fondations.md` |
| **Durée estimée** | 2-4h |

---

### **NIVEAU 1 — PROMPTING AVANCÉ**

| Élément | Description |
|---------|-------------|
| **Objectif** | Maîtriser les patterns de prompt engineering et le framework S.C.A.F.F. pour générer du code de qualité |
| **Compétences clefs** | • Framework S.C.A.F.F. (Situation, Challenge, Audience, Format, Foundations)<br>• Context Layering (empilage de contexte)<br>• Constraint Anchoring (contraintes explicites)<br>• Stepwise Prompting (décomposition en étapes)<br>• Extended Thinking (MAX_THINKING_TOKENS)<br>• Patterns anti-hallucination |
| **Exercices** | ✅ **EX1.1** — Comparer 3 prompts (naïf, moyen, S.C.A.F.F.) sur la même tâche<br>✅ **EX1.2** — Créer un prompt avec Context Layering (RAG-like)<br>✅ **EX1.3** — Utiliser Extended Thinking pour un problème complexe<br>✅ **EX1.4** — Détecter et corriger 5 erreurs typiques de prompting |
| **Auto-évaluation** | ☐ Je peux expliquer le framework S.C.A.F.F. et l'appliquer<br>☐ J'ai amélioré la qualité de mes outputs de 30%+<br>☐ Je sais quand activer Extended Thinking<br>☐ J'identifie les hallucinations et les corrige |
| **Fichier** | `formation/02_niveau1_prompting.md` |
| **Durée estimée** | 4-6h |

---

### **NIVEAU 2 — VIBE CODING & REFACTORISATION**

| Élément | Description |
|---------|-------------|
| **Objectif** | Pratiquer le "vibe coding" (Karpathy 2025) et orchestrer des refactorisations massives avec l'IA |
| **Compétences clefs** | • Vibe coding : description haut niveau → code fonctionnel<br>• Workflow en 4 phases : Research → Plan → Implement → Validate<br>• Gestion de contexte serré (CLAUDE.md + subfolder overrides)<br>• Refactorisation assistée (renommage, extraction, patterns)<br>• Validation itérative avec tests |
| **Exercices** | ✅ **EX2.1** — Créer un module complet par vibe coding (ex: API REST)<br>✅ **EX2.2** — Refactoriser un legacy codebase (100+ lignes)<br>✅ **EX2.3** — Workflow 4-phases sur une feature complexe<br>✅ **EX2.4** — Optimiser le contexte pour un monorepo |
| **Auto-évaluation** | ☐ J'ai créé au moins 1 projet complet par vibe coding<br>☐ J'ai refactorisé du code legacy avec succès<br>☐ Je maîtrise le workflow 4-phases<br>☐ Je sais nettoyer le contexte avec `/clear` |
| **Fichier** | `formation/03_niveau2_vibe_coding.md` |
| **Durée estimée** | 6-8h |

---

### **NIVEAU 3 — AGENTS SIMULÉS (MULTI-AGENTS)**

| Élément | Description |
|---------|-------------|
| **Objectif** | Créer des "équipes d'agents virtuels" via prompts pour simuler Architecte, Critique, TDD-Master, etc. |
| **Compétences clefs** | • Design de personas d'agents (rôles, responsabilités)<br>• Orchestration multi-agents en 1 session<br>• Patterns : Architecte → Développeur → Critique → Validateur<br>• Séparation des préoccupations (SoC) agentique<br>• Création de workflows séquentiels et parallèles |
| **Exercices** | ✅ **EX3.1** — Créer un agent "Architecte" + "Critique" pour design review<br>✅ **EX3.2** — Simuler un trio TDD : Red → Green → Refactor<br>✅ **EX3.3** — Orchestrer 4 agents en parallèle (Research, Design, Code, Test)<br>✅ **EX3.4** — Créer un template réutilisable d'équipe agentique |
| **Auto-évaluation** | ☐ J'ai créé au moins 3 personas d'agents différents<br>☐ J'ai orchestré une session multi-agents complète<br>☐ Je comprends les patterns séquentiels vs parallèles<br>☐ J'ai un template d'équipe agentique réutilisable |
| **Fichier** | `formation/04_niveau3_multi_agents.md` |
| **Durée estimée** | 8-10h |

---

### **NIVEAU 4 — GOUVERNANCE, TDD & RÈGLES**

| Élément | Description |
|---------|-------------|
| **Objectif** | Établir des règles de gouvernance (ADR, policies) et des workflows TDD automatisés en boucle |
| **Compétences clefs** | • Architecture Decision Records (ADR)<br>• Policies de développement dans CLAUDE.md<br>• TDD assisté par IA (Red-Green-Refactor)<br>• Pre-commit hooks + CI/CD intégré<br>• Validation continue (tests, lint, types)<br>• Documentation auto-générée |
| **Exercices** | ✅ **EX4.1** — Créer 5 ADR pour un projet (base de données, auth, etc.)<br>✅ **EX4.2** — Implémenter TDD en boucle sur une feature<br>✅ **EX4.3** — Configurer pre-commit hooks + policies<br>✅ **EX4.4** — Créer un pipeline de validation complète (lint, test, build) |
| **Auto-évaluation** | ☐ J'ai rédigé au moins 3 ADR documentés<br>☐ J'ai implémenté TDD sur une feature complète<br>☐ Mes commits respectent les policies automatiquement<br>☐ Mon projet a un pipeline de validation automatique |
| **Fichier** | `formation/05_niveau4_gouvernance_tdd.md` |
| **Durée estimée** | 10-12h |

---

### **NIVEAU 5 — RECHERCHE & NOTEBOOKLM**

| Élément | Description |
|---------|-------------|
| **Objectif** | Créer des pipelines de recherche continue avec NotebookLM et valider toutes les sources |
| **Compétences clefs** | • Utilisation de NotebookLM (upload 50 sources, 500k mots/fichier)<br>• Workflow Research : Web Search → NotebookLM → Synthèse<br>• Validation de sources (citation obligatoire)<br>• Audio overviews pour apprentissage<br>• Intégration NotebookLM ↔ Claude-Code<br>• Anti-hallucination par validation croisée |
| **Exercices** | ✅ **EX5.1** — Créer un notebook de recherche sur un sujet tech (ex: Rust async)<br>✅ **EX5.2** — Pipeline complet : Perplexity → NotebookLM → Code<br>✅ **EX5.3** — Valider 10 sources pour une décision d'architecture<br>✅ **EX5.4** — Générer un audio overview pour onboarding projet |
| **Auto-évaluation** | ☐ J'ai créé au moins 1 notebook NotebookLM avec 10+ sources<br>☐ J'ai utilisé NotebookLM pour une décision technique réelle<br>☐ Je cite systématiquement toutes mes sources<br>☐ J'ai intégré NotebookLM dans mon workflow quotidien |
| **Fichier** | `formation/06_niveau5_recherche_notebooklm.md` |
| **Durée estimée** | 8-10h |

---

### **NIVEAU 6 — SYSTÈME AGENTIQUE AUTONOME (24/7)**

| Élément | Description |
|---------|-------------|
| **Objectif** | Créer un système agentique autonome capable de R&D continue, auto-amélioration et déploiement sans intervention humaine |
| **Compétences clefs** | • Architecture agentique complète (Planning, Execution, Monitoring)<br>• Intégration MCP servers multiples (Puppeteer, Sentry, GitHub, etc.)<br>• Loops de feedback automatisés<br>• Auto-amélioration (code review → refactor → deploy)<br>• Monitoring & alerting<br>• Système de rollback automatique |
| **Exercices** | ✅ **EX6.1** — Créer un agent qui monitore GitHub issues et propose des fixes<br>✅ **EX6.2** — Pipeline auto-amélioration : détection bug → fix → PR → merge<br>✅ **EX6.3** — Système de veille tech (crawl → analyse → synthèse quotidienne)<br>✅ **EX6.4** — Déployer un système agentique 24/7 avec monitoring |
| **Auto-évaluation** | ☐ J'ai créé un agent autonome fonctionnel<br>☐ Mon agent a résolu au moins 1 problème sans intervention<br>☐ J'ai un système de monitoring en place<br>☐ Mon agent s'auto-améliore (code review → refactor) |
| **Fichier** | `formation/07_niveau6_systeme_autonome.md` |
| **Durée estimée** | 15-20h |

---

## 📂 ARBORESCENCE GIT RECOMMANDÉE

```
formation-llm-poweruser/
│
├── .claude/
│   ├── CLAUDE.md                    # Contexte global + policies
│   ├── commands/
│   │   ├── fix-bug.md
│   │   ├── create-adr.md
│   │   ├── tdd-cycle.md
│   │   └── research-topic.md
│   └── .mcp.json                    # Configuration MCP servers
│
├── formation/
│   ├── 00_plan_general.md           # ← CE FICHIER
│   ├── 01_niveau0_fondations.md
│   ├── 02_niveau1_prompting.md
│   ├── 03_niveau2_vibe_coding.md
│   ├── 04_niveau3_multi_agents.md
│   ├── 05_niveau4_gouvernance_tdd.md
│   ├── 06_niveau5_recherche_notebooklm.md
│   ├── 07_niveau6_systeme_autonome.md
│   └── ressources/
│       ├── sources.md               # Toutes les sources web citées
│       ├── templates/
│       └── exercices/
│
├── projets/                         # Vos projets d'exercice
│   ├── niveau0-hello-claude/
│   ├── niveau1-prompting-lab/
│   ├── niveau2-refactor-legacy/
│   ├── niveau3-multi-agents-team/
│   ├── niveau4-tdd-pipeline/
│   ├── niveau5-research-notebook/
│   └── niveau6-autonomous-agent/
│
├── adr/                             # Architecture Decision Records
│   ├── 001-choix-base-de-donnees.md
│   ├── 002-strategie-auth.md
│   └── template-adr.md
│
├── thoughts/                        # Notes, réflexions, brouillons
│
├── README.md
├── .gitignore
└── package.json / requirements.txt
```

---

## 🚀 PROCHAINES ÉTAPES

### ✅ Étape actuelle : VALIDATION DU PLAN

Vous venez de recevoir la **structure complète** de la formation.

### 🎯 Prochaine commande à taper :

Une fois que vous validez ce plan, tapez :

```bash
# Validation OK → je remplis le Niveau 0
Je valide le plan. Remplis maintenant le Niveau 0 complet.
```

Ou si vous voulez modifier quelque chose :

```bash
# Demande de modification
Je veux modifier le niveau X : [vos demandes]
```

---

## 📚 SOURCES & RÉFÉRENCES

**Cette formation s'appuie sur des recherches web réelles effectuées le 27/11/2025 :**
**⚠️ Toutes les sources ont été vérifiées. Voir `formation/ressources/sources_validees_CORRIGE.md` pour l'audit complet.**

### Claude Code & Workflows
- [Claude Code Best Practices - Anthropic](https://www.anthropic.com/engineering/claude-code-best-practices) ✅
- [Common Workflows - Claude Docs](https://docs.anthropic.com/en/docs/claude-code/common-workflows) ✅
- [Awesome Claude Code - GitHub](https://github.com/hesreallyhim/awesome-claude-code) ✅ 17.3k stars
- [Claude Code Repository - Anthropic GitHub](https://github.com/anthropics/claude-code) ✅

### Vibe Coding & Prompt Engineering
- [Vibe Coding - Wikipedia](https://en.wikipedia.org/wiki/Vibe_coding) ✅
- [What is Vibe Coding? - IBM](https://www.ibm.com/think/topics/vibe-coding) ✅
- [8 Vibe Coding Prompt Techniques - Strapi](https://strapi.io/blog/vibe-coding-prompt-techniques) ✅
- [What is Vibe Coding, Exactly? - MIT Technology Review](https://www.technologyreview.com/2025/04/16/1115135/what-is-vibe-coding-exactly/) ✅
- [From Vibe Coding to Context Engineering - MIT Technology Review](https://www.technologyreview.com/2025/11/05/1127477/from-vibe-coding-to-context-engineering-2025-in-software-development/) ✅

### NotebookLM & Research
- [NotebookLM: A Guide With Practical Examples - DataCamp](https://www.datacamp.com/tutorial/notebooklm) ✅
- [Google NotebookLM - Official](https://notebooklm.google/) ✅
- [How to Use NotebookLM for Developers - ClickUp](https://clickup.com/blog/how-to-use-notebooklm-for-developers/) ✅
- [NotebookLM + Deep Research - KDnuggets](https://www.kdnuggets.com/notebooklm-deep-research-the-ultimate-learning-hack) ✅

### Études Académiques (arXiv)
- [Vibe Coding in Practice - arXiv](https://www.arxiv.org/pdf/2510.00328) ✅
- [A Survey of Vibe Coding with LLMs - arXiv](https://arxiv.org/html/2510.12399v1) ✅

---

## 📊 STATISTIQUES & VALIDATION

D'après les recherches **vérifiées** (27/11/2025) :

✅ **Vibe Coding** : 20-25% d'amélioration en génération de code (arXiv 2024, Qwen2.5-Coder & PyCapsule)
⚠️ **Vibe Coding** : ~30% selon RSWebSols citant arXiv sept 2025 (source secondaire)
✅ **Acceptance Rate** : ~30% des suggestions IA acceptées par les développeurs (Market data 2025)
✅ **NotebookLM** : Support de 50 sources × 500k mots/fichier (confirmé par Steven Johnson)
✅ **Claude Code** : Extended Thinking, Plan Mode, MCP Integration (2025)
✅ **Awesome Claude Code** : 17.3k ⭐ sur GitHub (communauté active)
✅ **Vibe Coding** : Word of the Year 2025 (Collins Dictionary)
✅ **Créateur** : Andrej Karpathy (février 2025)

---

## 🧑‍🏫 MÉTHODOLOGIE PÉDAGOGIQUE

Chaque niveau suit le pattern **COMPRENDRE → PRATIQUER → VALIDER** :

1. **COMPRENDRE** — Théorie + exemples concrets
2. **PRATIQUER** — Exercices progressifs avec corrections
3. **VALIDER** — Auto-évaluation + projet final

**Principe clef** : Vous apprenez en **FAISANT**, pas en lisant.

---

## ✨ CERTIFICATION "LLM POWERUSER MAX"

À la fin de la formation, vous serez capable de :

✅ Coder 10x plus vite avec l'IA
✅ Créer des systèmes agentiques autonomes
✅ Valider vos sources systématiquement
✅ Implémenter TDD + gouvernance reproductible
✅ Créer des pipelines de R&D continues
✅ Former d'autres développeurs à ces pratiques

---

**📌 RAPPEL : Ce fichier a été généré par l'équipe d'agents (ARCHITECTE + PÉDAGOGUE + RECHERCHEUR + SCRIBE)**

**Date de création** : 27/11/2025
**Version** : 1.1 (audit sources corrigé)
**Statut** : ✅ VALIDÉ - Sources vérifiées (70% validées, 17% partielles, 13% hallucinations éliminées)
