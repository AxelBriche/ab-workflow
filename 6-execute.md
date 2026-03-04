# Phase 6 — Executer

> Regles transverses : lis `~/.claude/commands/ab/ab.md`

## Statut

Lis `~/.claude/plans/status.md`. Mets a jour en fin de phase.

## Entree

Lis `status.md` → plan actif → `.tech.md`, `.md`, `.decisions.md`.
Verifie `git status` des submodules.

## Solo (pas de vagues)

Execute les etapes sequentiellement.

## Team (vagues dans `.tech.md`)

1. Cree team `<feature>-execute` (TeamCreate).
2. Spawn : **Backend**, **Frontend**, **Gardien** (ne code jamais, verifie alignement spec ↔ code).
3. Vagues en parallele → etape d'integration finale.
4. Dissous la team.

## Discipline

- Commite apres chaque etape (atomique).
- Lance les linters entre chaque etape.
- Mets a jour `.tech.md` apres chaque etape.
- Si bloque : documente, propose 2-3 alternatives. Ne retente jamais > 2 fois.

## Gate

- [ ] Toutes les etapes done
- [ ] Linters passent
- [ ] Tests passent
- [ ] `.tech.md` a jour
- [ ] Team dissoute (si team)

## Suivant

`/ab:7-review` <sub>`/clear` d'abord</sub>
