# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Vue d'ensemble du dépôt

Ceci est un dépôt de programme de formation complet pour maîtriser le développement assisté par IA avec Claude Code et Sonnet 4.5. Le dépôt contient un curriculum complet de 7 niveaux (Niveau 0-6) enseignant le "Natural Language Orchestrated Development" (NLOD) et les workflows avancés d'IA.

**Nom du projet** : Formation LLM Poweruser MAX
**Langue principale** : Français
**Statut** : Développement actif - Travail en cours sur le Niveau 0 (Fondations)

## Structure du dépôt

```
EtudeComparative/
├── .claude/
│   └── settings.local.json        # Préréglages de permissions
├── formation/
│   ├── 00_plan_general.md         # Plan directeur - Vue d'ensemble des 7 niveaux
│   ├── 01_niveau0_fondations.md   # Niveau 0 : Installation & fondations
│   ├── 02_niveau1_prompting.md    # Niveau 1 : Prompting avancé
│   ├── 03_niveau2_vibe_coding.md  # Niveau 2 : Vibe coding & refactorisation
│   ├── 04_niveau3_multi_agents.md # Niveau 3 : Systèmes multi-agents
│   ├── 05_niveau4_gouvernance_tdd.md # Niveau 4 : TDD & gouvernance
│   ├── 06_niveau5_recherche_notebooklm.md # Niveau 5 : Pipeline de recherche
│   ├── 07_niveau6_systeme_agentique_autonome.md # Niveau 6 : Agents autonomes
│   ├── POLICIES_REDACTION.md      # Policies éditoriales (pour auteurs IA)
│   └── ressources/
│       ├── sources_validees_CORRIGE.md  # Sources auditées et vérifiées
│       ├── sources.md
│       ├── rapport_audit_sources.md
│       ├── AUDIT_NIVEAU0_CORRECTIONS.md
│       └── CORRECTIONS_APPLIQUEES.md
```

## Philosophie du contenu et directives critiques

### 1. TIME GUARDIAN - Politique de validation des dates

**CRITIQUE** : Ce dépôt a des politiques strictes concernant la validation des dates suite à des erreurs passées.

- Toujours vérifier la date actuelle avec la commande `date` avant de citer une source
- Ne jamais citer de sources avec des dates futures sans vérification
- Incident passé : "27/01/2025" écrit au lieu de "27/11/2025", causant de faux rejets
- Voir `formation/POLICIES_REDACTION.md` Règle 1 pour le protocole complet

### 2. Politique Zéro Hallucination

**OBLIGATOIRE** : Chaque source, statistique et citation doit être vérifiée via WebSearch ou WebFetch.

**Sources vérifiées uniquement** :
- Toutes les URLs dans `formation/ressources/sources_validees_CORRIGE.md` sont pré-vérifiées
- 16 sources entièrement validées, 4 partiellement validées, 3 hallucinations éliminées
- Ne jamais citer de sources non vérifiées comme "skywork.ai/blog/claude-code-2-0" (fausse connue)

**Lors de l'ajout de nouveau contenu** :
1. WebSearch ou WebFetch de l'URL
2. Extraire le titre exact, la date, le résumé
3. Sauvegarder dans `sources_validees.md`
4. Suivre le pattern `[CHECK_DATES]` de POLICIES_REDACTION.md

### 3. Exigences linguistiques

- **Langue principale** : Français pour toute la documentation et le contenu de formation
- Commentaires de code : Français
- Noms de variables/fonctions : Anglais (convention développeur)
- Exception : Les termes techniques peuvent rester en anglais s'ils sont largement adoptés

### 4. Pattern pédagogique

Chaque module de formation suit : **COMPRENDRE → PRATIQUER → VALIDER**

Chaque concept doit inclure :
- ✅ Explication claire avec exemples
- ✅ Exercices guidés avec solutions étape par étape
- ✅ Critères d'auto-évaluation
- ✅ Sorties attendues (console, fichiers créés)

### 5. Standards de qualité du code

**Tous les exemples de code doivent être** :
- Copy-paste ready (pas de `[...]` ou `// code here`)
- Exécutables sans erreurs
- Inclure les sorties attendues
- Sans vulnérabilités de sécurité (XSS, injection, etc.)

## Travailler avec ce dépôt

### Tâches courantes

**Voir la structure de formation** :
```bash
# Voir le plan directeur
cat formation/00_plan_general.md

# Voir un niveau spécifique
cat formation/01_niveau0_fondations.md
```

**Valider les sources** :
```bash
# Vérifier d'abord la date actuelle
date

# Voir les sources vérifiées
cat formation/ressources/sources_validees_CORRIGE.md

# Voir les policies éditoriales
cat formation/POLICIES_REDACTION.md
```

**Workflow Git** :
```bash
# Branche actuelle : main
git status
git log --oneline -10
```

### Éditer le contenu de formation

Lors de la modification de fichiers `formation/*.md` :

1. **Vérification de date** (Règle 1 - TIME GUARDIAN) :
   ```bash
   date  # Vérifier la date actuelle EN PREMIER
   ```

2. **Validation de source** (Règle 2) :
   - Utiliser WebSearch pour vérifier toute nouvelle URL
   - Croiser avec `sources_validees_CORRIGE.md`
   - Ne jamais inventer d'URLs plausibles

3. **Checklist pré-publication** (de POLICIES_REDACTION.md) :
   - [ ] Toutes les sources vérifiées via WebSearch/WebFetch
   - [ ] Dates vérifiées avec la commande `date`
   - [ ] Code testé mentalement (pas d'erreurs évidentes)
   - [ ] Exercices incluent les solutions complètes
   - [ ] Auto-évaluation incluse
   - [ ] Aucune hallucination (vérifier contre les fausses connues)
   - [ ] Langue française partout
   - [ ] Pattern COMPRENDRE → PRATIQUER → VALIDER respecté

### Fichiers importants à lire en premier

Lors du travail sur le contenu de formation :
1. `formation/POLICIES_REDACTION.md` - Les 8 règles critiques pour les auteurs
2. `formation/ressources/sources_validees_CORRIGE.md` - Audit de toutes les sources
3. `formation/00_plan_general.md` - Structure globale et objectifs

## Concepts clés du contenu de formation

### Les 7 niveaux de formation

1. **Niveau 0** (2-4h) : Installation, modes CLI, structure .claude/, serveurs MCP
2. **Niveau 1** (4-6h) : Framework S.C.A.F.F., context layering, extended thinking
3. **Niveau 2** (6-8h) : Vibe coding, workflow 4 phases (Research→Plan→Implement→Validate)
4. **Niveau 3** (8-10h) : Orchestration multi-agents (Architecte, Critique, TDD-Master)
5. **Niveau 4** (10-12h) : ADR, boucles TDD, pre-commit hooks, CI/CD
6. **Niveau 5** (8-10h) : Intégration NotebookLM, pipelines de recherche
7. **Niveau 6** (15-20h) : Systèmes agentiques autonomes 24/7

### Méthodologies centrales

**Framework S.C.A.F.F.** (Niveau 1) :
- **S**ituation : Définition du contexte
- **C**hallenge : Énoncé du problème
- **A**udience : Utilisateurs cibles
- **F**ormat : Format de sortie attendu
- **F**oundations : Contraintes et exigences

**Workflow 4 phases** (Niveau 2) :
1. Research : Explorer le codebase
2. Plan : Concevoir l'approche
3. Implement : Écrire le code
4. Validate : Tester et vérifier

**Patterns multi-agents** (Niveau 3) :
- Séquentiel : Architecte → Développeur → Critique → Validateur
- Parallèle : Research, Design, Code, Test en simultané

## Statistiques et citations vérifiées

D'après `sources_validees_CORRIGE.md` :

**Vibe Coding** :
- 20-25% d'amélioration en génération de code (arXiv 2024, Qwen2.5-Coder & PyCapsule)
- Source : https://arxiv.org/html/2510.12399v1
- Créateur : Andrej Karpathy (février 2025)
- Collins Dictionary Word of the Year 2025

**NotebookLM** :
- Support de 50 sources × 500k mots par fichier
- Confirmé par Steven Johnson

**Claude Code** :
- Extended Thinking, Plan Mode, Intégration MCP (2025)
- Awesome Claude Code : 17.3k ⭐ sur GitHub

**Hallucinations connues** (NE JAMAIS citer) :
- ❌ skywork.ai/blog/claude-code-2-0-best-practices (n'existe pas)
- ❌ Gartner Q3 2025 "40% efficacité prompt engineering" (non trouvé)

## Contexte de développement

**Pas encore de projets de code exécutable** - Il s'agit actuellement d'un dépôt purement documentation/formation. Le répertoire `projets/` mentionné dans le plan n'existe pas encore mais contiendra :
- niveau0-hello-claude/
- niveau1-prompting-lab/
- niveau2-refactor-legacy/
- etc.

**Statut Git** (dernière vérification) :
- Modifié : formation/01_niveau0_fondations.md
- Branche : main
- Commit récent : feat: Formation LLM Poweruser MAX - Niveaux 0 à 6

## Avertissements critiques

1. **Bug de voyage temporel** : Incident passé où la date était écrite "27/01/2025" au lieu de "27/11/2025". Toujours vérifier avec la commande `date`.

2. **Incidents d'hallucination** : 3 sources ont été hallucinées dans la version initiale. Voir le rapport d'audit pour les détails.

3. **Validation des sources** : 23 sources auditées - 70% entièrement validées, 17% partielles, 13% fausses.

## Travailler avec les agents IA

Ce dépôt a été créé PAR des agents IA POUR former des humains à utiliser efficacement les agents IA. Le méta-pattern est :

**Équipe d'auteurs multi-agents** :
- ARCHITECTE : Structure globale et conception du curriculum
- PÉDAGOGUE : Conception d'exercices et progression d'apprentissage
- RECHERCHEUR : Validation de sources et fact-checking
- SCRIBE : Rédaction finale et formatage
- TIME GUARDIAN : Validation des dates et cohérence temporelle

Lors de contributions, adopter le persona approprié selon la tâche.

## Prochaines étapes (basé sur le plan)

Focus actuel : **Niveau 0 (Fondations)** - complétion et validation

Travail futur :
- Compléter les exercices restants du Niveau 0
- Créer les templates de projets dans `projets/`
- Développer les commandes slash dans `.claude/commands/`
- Configurer les serveurs MCP
- Créer les templates ADR pour le Niveau 4

## Notes méta

**Ceci est un programme de formation SUR Claude Code, écrit POUR que Claude Code puisse le maintenir**. La nature récursive est intentionnelle - c'est une démonstration des principes mêmes qu'il enseigne.

**Versioning** : Actuellement v1.1 (audit sources corrigé, 27/11/2025)

**Quality Gate** : Avant toute modification significative, revoir POLICIES_REDACTION.md Règles 1-3.
