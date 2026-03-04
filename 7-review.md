# Phase 7 — Review

> Regles transverses : lis `~/.claude/commands/ab/ab.md`

## Statut

Lis `~/.claude/plans/status.md`. Mets a jour en fin de phase.

## Entree

Lis `status.md` → plan actif → `.md` (UAT), `.tech.md`.
`git diff dev...HEAD`.

## Execute

1. Lance `/simplify` sur le diff. Corrige. Documente les non-corriges.
2. Verifie chaque UAT (Chrome si applicable). Marque PASS / FAIL.
3. Si FAIL → corrige → re-verifie.
4. Mets a jour le plan : Phase 7 done.

## Gate

- [ ] `/simplify` execute
- [ ] Tous les UAT PASS
- [ ] Plan a jour

## Fin

Feature prete pour merge.
