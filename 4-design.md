# Phase 4 — Designer

> Regles transverses : lis `~/.claude/commands/ab/ab.md`

## Statut

Lis `~/.claude/plans/status.md`. Mets a jour en fin de phase.

## Entree

Lis `status.md` → plan actif → `.md` (FR/NFR/UAT), `.exploration.md`, `.decisions.md`.
Lis `~/.claude/skills/ab/references/team-roles.md`.
Si Phase 3 pas done → erreur : "Lance `/ab:3-define` d'abord."

## Wireframer

1. Cree team `<feature>-design` (TeamCreate).
2. Spawn en parallele (`run_in_background: true`, `model: sonnet`) :
   - **UX designers** (2-4) — chacun sur un ecran/flow (ex: Ardoise mobile, Dashboard admin, Drawer, Onboarding).
   - **Restaurateur** (1) — validation terrain des wireframes. Profil adapte a la feature.
3. Chaque UX designer :
   - Audite les composants existants reutilisables (Explore codebase).
   - Produit des wireframes ASCII larges et visuels pour son ecran.
   - Envoie au restaurateur pour feedback.
4. Le restaurateur challenge chaque wireframe du point de vue usage reel.
5. Collecte les wireframes finaux + liste des composants reutilisables.
6. Presente a l'utilisateur : wireframes + composants existants + points de friction identifies.

## Ecrire

7. Ecris `<feature>.design.md` :
   - Wireframes ASCII par ecran (exploiter la largeur).
   - Inventaire composants existants reutilisables (fichier + ligne).
   - Composants shadcn-vue a installer.
   - Decisions UX non couvertes par les FR (micro-interactions, etats vides, responsive).
8. Dissous la team (TeamDelete).
9. Demande validation explicite.

## Gate

- [ ] Wireframes pour chaque ecran principal
- [ ] Composants existants audites et listes
- [ ] Restaurateur a valide les flows
- [ ] Utilisateur a valide
- [ ] Team dissoute

## Suivant

`/ab:5-tech` <sub>`/clear` d'abord</sub>
