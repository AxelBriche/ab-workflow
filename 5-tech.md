# Phase 5 — Planifier

> Regles transverses : lis `~/.claude/commands/ab/ab.md`

## Statut

Lis `~/.claude/plans/status.md`. Mets a jour en fin de phase.

## Entree

Lis `status.md` → plan actif → `.md` (FR/NFR/UAT), `.exploration.md`, `.decisions.md`.
Template : `~/.claude/skills/ab/references/tech-template.md`.

## Produis

1. Cree `<feature>.tech.md` depuis le template.
2. Liste les fichiers a creer/modifier.
3. Ecris les etapes d'implementation :
   - **Multi-stack** → vagues parallelisables. Contrat API AVANT les vagues. Etape d'integration finale.
   - **Mono-stack** → sequentiel.
4. Cross-check : chaque FR → au moins 1 etape.
5. Detaille : migrations, API, tests.
6. Presente les points d'attention dans le chat (pas juste dans le fichier).
7. Valide avec l'utilisateur.

## Gate

- [ ] FR → etapes : couverture complete
- [ ] Multi-stack : vagues + contrat API definis
- [ ] Points d'attention presentes
- [ ] Utilisateur a valide

## Suivant

`/ab:6-execute` <sub>`/clear` d'abord</sub>
