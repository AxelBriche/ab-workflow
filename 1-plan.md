# Phase 1 — Explorer

> Regles transverses : lis `~/.claude/commands/ab/ab.md`

## Statut

Lis `~/.claude/plans/status.md`. Mets a jour en fin de phase.

## Collecter le besoin

1. Verifie si un plan existe dans `~/.claude/plans/` → propose de reprendre ou creer.
2. Demande (AskUserQuestion) : "Spec a coller ou on construit ensemble ?"
   - **Spec** → coller ou indiquer le chemin.
   - **Ensemble** → questionne : quoi, pour qui, contraintes, doc externe. Itere.
3. Attends validation explicite de l'utilisateur avant de continuer.

## Explorer

1. Sauvegarde la spec verbatim → `<feature>.spec.md`. Ne reformule jamais.
2. Lance 1-3 agents Explore en parallele.
3. Cree `<feature>.exploration.md` (template : `~/.claude/skills/ab/references/exploration-template.md`).
4. Cree `<feature>.decisions.md` (template : `~/.claude/skills/ab/references/decisions-template.md`) — vide.
5. Cree `<feature>.md` (template : `~/.claude/skills/ab/references/plan-template.md`) — en-tete + Contexte + Etat.
6. Reformule le besoin dans le chat.
7. Demande (AskUserQuestion) : "Complet (avec team) ou allege (direct aux FR) ?"

## Gate

- [ ] `.spec.md` = texte exact utilisateur, jamais modifie
- [ ] `.exploration.md` complet (Doc externe remplie si liens dans spec)
- [ ] `.decisions.md` existe
- [ ] `.md` → Etat = "Explorer (1/6) — done"
- [ ] Mode confirme (complet / allege)

## Suivant

**Complet** → `/ab:2-clarify` | **Allege** → `/ab:3-define`

<sub>`/clear` d'abord</sub>
