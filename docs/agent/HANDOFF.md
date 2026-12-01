# HANDOFF — FileIntegrityWeb

Dernière mise à jour : 01/12/2026.

## Où on en est

- `stg` = la branche de production + `AGENTS.md` + le scan de sécurité commun (déploiement du kit du 01/12/2026, accord du
  propriétaire « Oui, déploie partout ») : `.github/workflows/security.yml` (kit `ApollonASM8977/security-kit`) et `.github/dependabot.yml` (pip `/backend`, npm `/frontend`, actions `/` ; PR mensuelles vers `stg`).
  Rien ne se déploie depuis `stg`.
- Rapport de sécurité : `docs/agent/SECURITY_REPORT.md` (dépôt public : compteurs seulement).

## Suite

- Le passage du lundi, Dependabot et CodeQL ne travaillent que sur la branche par défaut : ils verront `stg` après une fusion
  vers la branche de production, à faire avec l'accord du propriétaire.
- Corrigé le 01/12/2026 (accord « Oui, corrige ») : le paramètre `algorithm` de `/download/...` et `DELETE /files/...` n'était pas contrôlé ; sur un serveur Windows il permettait de lire et de supprimer un fichier `.hash` hors de `hash_storage` (prouvé avant, refusé après : 422). Tous les chemins passent maintenant par `inside()` (reste dans son dossier, sinon 400) ; un nom `..` ne fait plus d'erreur 500 ; la suppression ne renvoie plus les chemins du serveur.
- Reste : `DELETE /files` (tout effacer) n'a pas d'authentification ; acceptable pour un outil local (CORS limité à localhost), à protéger avant toute mise en ligne.
