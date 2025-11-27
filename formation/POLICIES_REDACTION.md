# 📋 POLICIES DE RÉDACTION — FORMATION LLM POWERUSER MAX

**Ce fichier définit les règles POUR LE RÉDACTEUR de la formation, PAS pour l'apprenant.**

**Date de création** : 27/11/2025
**Destinataire** : Équipe d'agents (ARCHITECTE, PÉDAGOGUE, RECHERCHEUR, SCRIBE)

---

## 🔐 RÈGLE 1 : TIME GUARDIAN (VALIDATION DES DATES)

### Principe

**TOUTE source citée dans la formation DOIT avoir sa date vérifiée.**

### Méthode obligatoire

**Avant d'ajouter une source** :

```bash
# 1. Vérifier la date actuelle
date

# 2. Comparer avec la date de la source
# 3. Si date future → SUSPECT
# 4. Si date passée lointaine → Vérifier pertinence
```

### Pattern [CHECK_DATES]

À la fin de chaque niveau rédigé, lancer :

```
[CHECK_DATES]
Vérifie toutes les dates des sources citées dans ce niveau.
Date actuelle : [sortie de `date`]
Signale toute incohérence.
```

### Exemple d'application

**Scénario 1 : Date future détectée**

```
Source trouvée : "MIT Tech Review (2025-11-05)"
Date actuelle : 2025-01-15

❌ ERREUR : La source est datée de novembre 2025, nous sommes en janvier 2025.
→ SUSPECT, à vérifier ou retirer.
```

**Scénario 2 : Date future mais valide**

```
Source trouvée : "MIT Tech Review (2025-11-05)"
Date actuelle : 2025-11-27

✅ OK : La source est datée du 5 novembre, nous sommes le 27 novembre.
→ Article publié il y a 22 jours, VALIDE.
```

### Leçon apprise

**Audit du 27/11/2025** : Erreur critique détectée
- J'avais écrit "27/01/2025" au lieu de "27/11/2025"
- Plusieurs sources légitimes marquées "date future impossible"
- **Solution** : Toujours vérifier avec `date` AVANT de rédiger

---

## 📚 RÈGLE 2 : AUCUNE HALLUCINATION DE SOURCES

### Principe

**Chaque URL, chaque statistique, chaque citation DOIT être vérifiée par recherche web réelle.**

### Méthode obligatoire

**Avant de citer une source** :

1. ✅ WebSearch ou WebFetch de l'URL
2. ✅ Vérifier que le contenu correspond
3. ✅ Extraire titre exact, date, résumé
4. ✅ Sauvegarder dans `sources_validees.md`

### Sources INTERDITES sans vérification

❌ **NE JAMAIS citer** :
- URLs "probables" ou "logiques" (exemple : `example.com/article-qui-doit-exister`)
- Statistiques sans source primaire
- Papiers arXiv sans numéro exact
- Rapports Gartner sans lien direct

### En cas de doute

**Si une source est introuvable** :

```markdown
⚠️ **Source secondaire** : [Nom] cite [Source primaire] mais lien non trouvé.
→ À utiliser avec nuance : "~XX% selon [Nom] citant [Source]"
```

**Exemple** :
```
RSWebSols cite : "arXiv Sept 2025 : 30% amélioration"
Papier primaire non identifié
→ Citer comme : "~30% selon RSWebSols citant arXiv sept 2025 (source secondaire)"
```

---

## 🎯 RÈGLE 3 : SOURCES VALIDÉES UNIQUEMENT

### Liste des sources validées (27/11/2025)

**UNIQUEMENT ces sources peuvent être citées dans la formation** :

#### Claude Code
- ✅ https://www.anthropic.com/engineering/claude-code-best-practices
- ✅ https://docs.anthropic.com/en/docs/claude-code/common-workflows
- ✅ https://github.com/hesreallyhim/awesome-claude-code
- ✅ https://github.com/anthropics/claude-code

#### Vibe Coding
- ✅ https://en.wikipedia.org/wiki/Vibe_coding
- ✅ https://www.ibm.com/think/topics/vibe-coding
- ✅ https://strapi.io/blog/vibe-coding-prompt-techniques
- ✅ https://www.technologyreview.com/2025/04/16/1115135/what-is-vibe-coding-exactly/
- ✅ https://www.technologyreview.com/2025/11/05/1127477/from-vibe-coding-to-context-engineering-2025-in-software-development/

#### NotebookLM
- ✅ https://notebooklm.google/
- ✅ https://www.datacamp.com/tutorial/notebooklm
- ✅ https://clickup.com/blog/how-to-use-notebooklm-for-developers/
- ✅ https://www.kdnuggets.com/notebooklm-deep-research-the-ultimate-learning-hack

#### Études arXiv
- ✅ https://www.arxiv.org/pdf/2510.00328 (Vibe Coding in Practice)
- ✅ https://arxiv.org/html/2510.12399v1 (Survey of Vibe Coding)

### Sources INTERDITES (hallucinations confirmées)

❌ **NE JAMAIS CITER** :
- ❌ skywork.ai/blog/claude-code-2-0-best-practices (n'existe pas)
- ❌ Gartner Q3 2025 "40% efficacité prompt engineering" (non trouvé)

**Voir** : `formation/ressources/sources_validees_CORRIGE.md` pour audit complet

---

## 📝 RÈGLE 4 : LANGUE ET STYLE

### Langue

**Français uniquement** dans toute la formation.

### Exemples de code

✅ **OUI** :
```javascript
// Commentaires en français
function calculerMoyenne(nombres) {
  // Logique claire
}
```

❌ **NON** :
```javascript
// Comments in English
function calculateAverage(numbers) {
  // Logic
}
```

**Exception** : Noms de variables/fonctions en anglais (convention dev), mais commentaires en français.

### Ton

- ✅ Pédagogique et accessible
- ✅ Exemples concrets et testables
- ✅ Encourageant sans être condescendant
- ❌ Pas de jargon sans explication
- ❌ Pas de "vous êtes incroyable !" (validation excessive)

---

## 🎓 RÈGLE 5 : PÉDAGOGIE

### Pattern COMPRENDRE → PRATIQUER → VALIDER

**Chaque concept suit** :

1. **COMPRENDRE** : Explication + exemples
2. **PRATIQUER** : Exercice guidé avec correction
3. **VALIDER** : Auto-évaluation

### Exercices

**Chaque exercice DOIT avoir** :
- ✅ Objectif clair (1 phrase)
- ✅ Énoncé étape par étape
- ✅ Solution détaillée (code exécutable)
- ✅ Critères de validation
- ✅ Résultat attendu (sortie console, fichiers créés)

### Code exécutable

**TOUT code doit être** :
- ✅ Copy-paste ready (pas de `[...]` ou `// code here`)
- ✅ Testé mentalement (pas d'erreurs évidentes)
- ✅ Avec sorties attendues affichées

---

## 📊 RÈGLE 6 : STATISTIQUES

### Sources primaires UNIQUEMENT

**JAMAIS citer une statistique sans source primaire vérifiée.**

✅ **OUI** :
```markdown
**Vibe Coding** : 20-25% d'amélioration (arXiv 2024, Qwen2.5-Coder & PyCapsule)
Source : https://arxiv.org/html/2510.12399v1
```

❌ **NON** :
```markdown
**Vibe Coding** : 30% d'amélioration (arXiv 2025)
[Pas de lien exact]
```

### Nuancer les sources secondaires

**Si source secondaire** :

```markdown
⚠️ **Vibe Coding** : ~30% selon RSWebSols citant arXiv sept 2025 (source secondaire, papier primaire non identifié)
```

---

## 🔄 RÈGLE 7 : MISE À JOUR ET AUDIT

### Audit régulier

**Tous les 3 mois** :
1. Re-vérifier toutes les sources (URLs actives ?)
2. Vérifier dates (nouvelles sources disponibles ?)
3. Mettre à jour statistiques si nécessaire

### Versioning

**Chaque modification majeure** → Incrémenter version

- v1.0 : Version initiale
- v1.1 : Audit sources corrigé (27/11/2025)
- v1.2 : Ajout NLOD/NotebookLM
- v2.0 : Refonte majeure

### Changelog

**Documenter dans** : `formation/CHANGELOG.md`

```markdown
## [1.1] - 2025-11-27
### Corrigé
- Dates sources (27/01 → 27/11)
- Suppression Skywork.ai (hallucination)

### Ajouté
- Section NLOD/Multi-agents
- Section NotebookLM
```

---

## 🛡️ RÈGLE 8 : SÉCURITÉ ET ÉTHIQUE

### Pas de code malveillant

**JAMAIS inclure** :
- Code avec vulnérabilités intentionnelles (sauf exercices sécurité avec avertissement)
- Commandes destructives sans avertissement clair
- Credentials ou API keys réelles

### Avertissements

**Pour commandes dangereuses** :

```markdown
⚠️ **ATTENTION** : Cette commande supprime des fichiers de manière irréversible.
Testez d'abord dans un environnement isolé.
```

---

## 📋 CHECKLIST PRE-PUBLICATION

**Avant de publier un niveau** :

- [ ] ✅ Toutes les sources vérifiées avec WebSearch/WebFetch
- [ ] ✅ Dates vérifiées avec `date`
- [ ] ✅ Code testé mentalement (pas d'erreurs évidentes)
- [ ] ✅ Exercices avec corrections complètes
- [ ] ✅ Auto-évaluation incluse
- [ ] ✅ Sources listées dans `sources_validees.md`
- [ ] ✅ Aucune hallucination (Skywork.ai, Gartner faux, etc.)
- [ ] ✅ Langue : français uniquement
- [ ] ✅ Pattern COMPRENDRE → PRATIQUER → VALIDER respecté
- [ ] ✅ Versioning mis à jour

---

## 🎯 RÉSUMÉ : LES 3 RÈGLES D'OR

1. **TIME GUARDIAN** : Toujours vérifier les dates avec `date`
2. **ZÉRO HALLUCINATION** : Toute source doit être vérifiée par WebSearch
3. **SOURCES VALIDÉES** : Uniquement citer les sources de `sources_validees.md`

---

**📌 Ce fichier est pour LE RÉDACTEUR, pas pour l'apprenant.**

**Date de création** : 27/11/2025
**Dernière mise à jour** : 27/11/2025
**Version** : 1.0
