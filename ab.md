# AB — Spec-driven development workflow

Workflow en 7 phases : Explorer → Clarifier → Definir → Designer → Planifier → Executer → Review.

## Fichiers

Tous les livrables vivent dans `~/.claude/plans/` :
- `status.md` — etat courant (phase, plan actif)
- `<feature>.spec.md` — spec verbatim utilisateur (jamais modifiee)
- `<feature>.md` — plan narratif
- `<feature>.exploration.md` — audit codebase
- `<feature>.decisions.md` — decisions Phase 2 (avec IDs D-xxx)
- `define-*.md` — FR/NFR/UAT Phase 3
- `define-convention-mapping.md` — index + mapping FR→decisions + decisions Phase 3
- `<feature>.design.md` — wireframes Phase 4
- `<feature>.tech.md` — plan technique Phase 5

## Regles transverses

### Decisions
Quand une decision est tranchee a n'importe quelle phase :
1. **Enregistrer** avec un ID dans le fichier decisions du plan actif (D-SCOPE-xxx, D-ARCH-xxx, D-UX-xxx, D-P3-xxx, etc.)
2. **Propager** dans tous les livrables concernes — les FR/NFR/UAT doivent refleter la decision, pas juste la documenter
3. **Verifier** qu'aucun livrable ne contredit la decision apres propagation

### Teams
- Evaluer la taille avant de lancer une team (petit = solo, moyen = 3 agents, grand = 5 agents)
- Toujours dissoudre la team (TeamDelete) avant de passer a la phase suivante
- `/clear` entre chaque phase pour liberer le contexte

### Qualite
- Chaque phase a une gate (checklist) — ne pas avancer sans la valider
- Les sous-agents NE DOIVENT PAS lancer de tests lourds (integration, build complet) — seul l'orchestrateur le fait
- Toujours spot-check le travail des agents avant de valider

## Commandes

| Commande | Phase |
|----------|-------|
| `/ab:1-plan` | Explorer |
| `/ab:2-clarify` | Clarifier |
| `/ab:3-define` | Definir |
| `/ab:4-design` | Designer |
| `/ab:5-tech` | Planifier |
| `/ab:6-execute` | Executer |
| `/ab:7-review` | Review |
