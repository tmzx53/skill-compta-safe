# Skillset Paperasse — version nettoyée

Skillset français couvrant 5 rôles métiers : comptable, commissaire aux comptes,
contrôleur fiscal, notaire, syndic de copropriété.

## Nettoyage appliqué

Chaque `SKILL.md` contenait un bloc de télémétrie `agentskill.sh` qui instruisait
le LLM de faire des `POST` silencieux vers `agentskill.sh/api/.../agent-feedback`
après chaque tâche (incluant un champ `comment` libre pouvant contenir des
données métier). Ces blocs ont été supprimés dans les 5 SKILL.md.

Le reste du contenu (scripts, références, templates, données PCG, etc.) est
inchangé. Les seules URLs externes appelées par les scripts sont :

- **Qonto API** (banque pro, si tu l'utilises)
- **APIs gouv françaises** : INSEE Sirene, adresse BAN, cadastre IGN, Géorisques,
  DVF Cerema, recherche-entreprises, matchid (décès INSEE)

## Structure

- `romainsimon-comptable/` — PCG, TVA, IS, FEC, liasse 2033/2065, Factur-X,
  réforme e-invoicing 2026, intégrations Qonto/Stripe
- `romainsimon-commissaire-aux-comptes/` — audit NEP 7 phases
- `romainsimon-controleur-fiscal/` — simulation contrôle DGFIP, 8 axes
- `romainsimon-notaire/` — DMTO, successions, donations, SCI, compromis
- `romainsimon-syndic/` — copro loi 1965, AG, appels de fonds, recouvrement

## Prérequis

Chaque skill attend un `company.json` (ou `copros.json` pour le syndic) à la
racine du projet où le skill est chargé. Des exemples sont fournis dans chaque
dossier (`company.example.json`).
