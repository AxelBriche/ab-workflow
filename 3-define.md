# Phase 3 — Definir

> Regles transverses : lis `~/.claude/commands/ab/ab.md`

## Statut

Lis `~/.claude/plans/status.md`. Mets a jour en fin de phase.

## Entree

Lis `status.md` → plan actif → `.spec.md`, `.md`, `.decisions.md`, `.exploration.md`.
Si mode complet et Phase 2 pas done → erreur.

## Evaluer la taille

Avant de rediger, evalue le nombre de features/decisions :
- **Petit** (< 10 features) : redige seul, 1 fichier
- **Moyen** (10-20 features) : team 3 agents (2 redacteurs + 1 gardien)
- **Grand** (20+ features) : team 5 agents avec 3 rounds (voir ci-dessous)

## Team Define (features complexes, 20+)

### Round 1 — Redaction parallele
- **3 redacteurs** par domaine fonctionnel (ex: Dashboard, Client, API/Data)
  - Chacun ecrit ses FR/NFR/UAT dans un fichier separe
- **1 perturbateur** : edge cases, contradictions, scenarios limites, UX problematiques
- **1 gardien** (bloque par les 3 redacteurs) : verifie tracabilite spec→FR→UAT, matrice de couverture
- **Toi** : redige les NFR transverses (perf, secu, archi, SEO, a11y, tests) — aucun redacteur domaine ne les couvre naturellement

### Round 2 — Corrections
- **2 correcteurs** : comblent les trous du gardien, integrent les edge cases du perturbateur, ajoutent les sections Erreurs manquantes
- **2 perturbateurs** : challengent les corrections + scenarios stress/limites
- **1 gardien** (bloque par les correcteurs) : tracabilite post-corrections

### Round 3 — Qualite / Anti-overengineering
- **1 auditeur sobriete** : purge gold-plating, FR non justifies, NFR irrealistes, doublons. Contexte MVP = pragmatisme.
- **1 auditeur placement** : verifie que chaque FR est au bon niveau :
  - Phase 3 (Define) = QUOI (comportement utilisateur)
  - Phase 4 (Design) = wireframes, dimensions, composants UI
  - Phase 5 (Tech) = COMMENT (archi, DB, libs, patterns)
- **1 gardien final** : verdict GO/NO-GO + decisions en suspens

## Ecris les FR

Format : `**FR-[DOMAINE]-001** : Le systeme DOIT [comportement testable]`
- Prefixer par domaine si team (ex: FR-DC, FR-AC, FR-IAF)
- Tagger chaque FR avec sa Phase (A, B, C) si phasing existe
- Pas de checkboxes. Chaque FR testable, jamais vague.
- **Niveau Define** : decrire le QUOI, pas le COMMENT. Pas de noms de tables, de libs, de patterns techniques.

## Convention decisions Phase 2

Si les decisions Phase 2 ont des IDs (D-SCOPE-xxx, D-ARCH-xxx, D-UX-xxx), referencer dans les FR :
```
**FR-AC-003** : Le systeme DOIT afficher une zone d'accueil avec photo et nom du restaurant.
  💡 D-UX-001
```
Le FR dit le QUOI (obligatoire), la note 💡 dit le COMMENT recommande (contexte Phase 2, pas contrainte). Phase 4/5 peut adapter.

Creer un fichier `define-convention-mapping.md` avec la table de correspondance FR → D-xxx.

## Ecris les NFR

Performance, accessibilite, responsive, securite.
- Chaque NFR DOIT contenir une valeur mesurable (temps, %, taille)
- Seuils realistes pour le contexte (MVP ≠ systeme critique)
- Eviter les doublons avec les conventions projet (CLAUDE.md)

## Ecris les UAT

```
### UAT-001 : [Titre]
**Acteur** : [Role]
**Pre-requis** : [Etat initial]
1. [Action] → [Resultat]
2. [Action] → [Resultat]
**Erreurs** :
- WHEN [condition] → THEN [comportement]
```

Regles :
- Parcours bout en bout, multi-etapes
- Section **Erreurs** OBLIGATOIRE sur chaque UAT (meme si simple)
- Scenarions erreur = comportement UTILISATEUR ("voit un message d'erreur"), pas technique ("retourne 500")
- Erreurs infra/reseau (timeout, offline, concurrent edits) : les decrire ici au niveau utilisateur. Les strategies techniques (retry, backoff, circuit breaker) sont pour Phase 5.

## Verifie

1. Cross-check `.spec.md` : chaque exigence → au moins 1 FR.
2. Matrice de tracabilite : chaque FR → au moins 1 UAT.
3. Presente et valide avec l'utilisateur.

## Gate

- [ ] Spec → FR : couverture complete
- [ ] FR → UAT : tracabilite complete
- [ ] UAT : Acteur + Pre-requis + etapes + **Erreurs**
- [ ] NFR : tous mesurables, seuils realistes
- [ ] Pas de gold-plating (chaque FR trace a la spec)
- [ ] Pas de detail design/tech dans les FR (placement correct)
- [ ] Decisions en suspens documentees
- [ ] Utilisateur a valide

## Suivant

`/ab:4-design` <sub>`/clear` d'abord</sub>
