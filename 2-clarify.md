# Phase 2 — Clarifier

> Regles transverses : lis `~/.claude/commands/ab/ab.md`

## Statut

Lis `~/.claude/plans/status.md`. Mets a jour en fin de phase.

## Entree

Lis `status.md` → identifie le plan actif → lis `.spec.md`, `.md`, `.exploration.md`, `.decisions.md`.
Lis `~/.claude/skills/ab/references/team-roles.md`.
Si Phase 1 pas done → erreur : "Lance `/ab:1-plan` d'abord."

## Debattre

1. Cree team `<feature>-clarify` (TeamCreate).
2. Spawn en parallele (`run_in_background: true`, `model: sonnet`) :
   - **Persona(s)** (1-2) — utilisateurs finaux, manques UX.
   - **Challenger** — edge cases, failles, perf.
   - **Scout** (`subagent_type: Explore`) — code reutilisable.
3. Laisse debattre via SendMessage.
4. Collecte les syntheses.
5. Presente a l'utilisateur : **consensus** vs **zones grises**.
6. Ne decide jamais a sa place.

## Ecrire

7. Ecris chaque decision dans `.decisions.md` avec Source (`utilisateur` / `consensus-equipe` / `auto-decision` / `contrainte-technique`).
8. Dissous la team (TeamDelete).
9. Regenere le resume narratif dans `.md`.
10. Demande confirmation explicite avant de continuer.

## Gate

- [ ] Chaque decision a une Source
- [ ] Zero `[A CLARIFIER]` restant
- [ ] Resume narratif couvre 100% des decisions
- [ ] Utilisateur a confirme
- [ ] Team dissoute

## Suivant

`/ab:3-define` <sub>`/clear` d'abord</sub>
