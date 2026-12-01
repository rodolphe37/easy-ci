# Journal des modifications

Toutes les évolutions notables d'Easy CI sont consignées dans ce fichier (version anglaise : [CHANGELOG.md](CHANGELOG.md), à tenir à jour en même temps).

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et le projet respecte le [versionnage sémantique](https://semver.org/lang/fr/spec/v2.0.0.html).

## [Unreleased]

## [0.6.7] - 2026-12-01

### Modifié

- Dépendances de l'interface mises à jour, dont les nouvelles versions majeures d'i18next (27) et de react-i18next (18), ainsi que TanStack Query, CodeMirror, React Router, Lucide, Vite…

## [0.6.6] - 2026-11-10

### Modifié

- Dépendances de l'interface mises à jour (TanStack Query, TanStack Virtual, i18next, Lucide, Tailwind CSS, Vite…).

## [0.6.5] - 2026-11-03

### Modifié

- Dépendances de l'interface mises à jour (TanStack Query, i18next, React Router, CodeMirror, Lucide, Vite…).

## [0.6.4] - 2026-10-24

### Sécurité

- certifi 2026.10.19 ou plus récent est désormais exigé : les versions précédentes faisaient confiance aux racines emSign, dont huit autorités intermédiaires ont des clés privées compromises ([GHSA-6q48-6c7w-9gw2](https://github.com/advisories/GHSA-6q48-6c7w-9gw2)). Les applications autonomes embarquent le bundle de certificats corrigé.

## [0.6.3] - 2026-10-19

### Modifié

- Dépendances de l'interface mises à jour (Radix UI, React, TanStack Query, i18next, Lucide…), vérifiées dans l'application : les fenêtres et la palette de commandes rendent toujours le focus à l'élément qui les a ouvertes.

## [0.6.2] - 2026-10-14

### Corrigé

- Accessibilité : fermer une fenêtre (ajout d'un dépôt, publication, paramètres…) ou la palette de commandes rend désormais le focus à l'élément qui l'a ouverte, au lieu du haut de la page. La navigation au clavier reprend là où elle s'était arrêtée.

### Modifié

- Dépendances de l'interface mises à jour (Radix UI, CodeMirror, TanStack Query, Vite, Lucide…), vérifiées dans l'application : fenêtres, menus, infobulles, éditeur YAML et journaux se comportent à l'identique.

## [0.6.1] - 2026-09-18

### Corrigé

- Démo en ligne (dans le navigateur) : la détection en temps réel ne fonctionnait pas, car le moteur démarrait des threads que le navigateur ne fournit pas. En mode démo, les dépôts sont désormais vérifiés sans threads ; l'application desktop n'était pas concernée.

### Modifié

- L'application Linux est désormais compilée explicitement sur Ubuntu 24.04 au lieu du label mouvant `ubuntu-latest`, qui passe à Ubuntu 26 le 19 octobre 2026 : l'exécutable continue de se lancer sur les distributions actuelles.

## [0.6.0] - 2026-09-18

### Ajouté

- **Détection en temps réel** : une exécution qui démarre (push, pull request, planification, relance depuis la plateforme) apparaît désormais dans l'application en quelques secondes, au lieu d'attendre la prochaine actualisation (jusqu'à 1 minute par défaut). Easy CI compare régulièrement l'empreinte des dernières exécutions de chaque dépôt et ne rescanne que les dépôts qui ont changé ; la vue d'ensemble, la liste des exécutions du dépôt et la page d'une exécution ouverte se mettent à jour seules. La vérification reprend la requête du scan : sur GitHub, elle ne consomme pas de quota tant que rien ne change ; son rythme s'adapte au nombre de dépôts et au quota de chaque plateforme (plus espacé sur Bitbucket) et se met en pause sous 20 % de quota restant. Désactivable dans *Paramètres › Synchronisation*.

### Modifié

- Interface plus fluide : l'arrivée d'un scan ne bloque plus la fenêtre (elle se figeait environ 100 ms par dépôt analysé) ; les pages sont redessinées en arrière-plan, et seulement quand les données changent, plus au début et à la fin de chaque requête.
- Les mentions « il y a x minutes » et les durées des exécutions terminées ne sont plus redessinées chaque seconde : chaque mention est rafraîchie au rythme de ce qu'elle affiche (à la seconde, puis toutes les 10 s, puis à la minute).
- Démarrage plus rapide : l'éditeur CI, l'assistant de génération, la comparaison d'exécutions et la documentation sont chargés à la première visite (environ 30 % de code en moins à charger au lancement).

## [0.5.1] - 2026-09-16

### Corrigé

- Les préférences pouvaient être entièrement perdues : si l'application était interrompue pendant l'enregistrement (plantage, batterie), `settings.json` restait tronqué et le démarrage suivant réinitialisait en silence les favoris, les dépôts suivis, les dossiers liés, les racines et le thème. L'écriture est désormais atomique, et un fichier illisible est signalé dans les journaux.
- Éditeur CI : un fichier YAML dont une ancre se référence elle-même (`jobs: &j` / `build: *j`) affichait « Erreur inattendue » au lieu d'un diagnostic, et des alias très imbriqués figeaient la validation plusieurs secondes à chaque frappe (14 s pour 22 niveaux, désormais immédiat).
- Les exécutions étaient ordonnées en comparant les horodatages comme du texte, ce qui est faux dès que le décalage horaire change — sur un GitLab auto-hébergé, au passage à l'heure d'hiver, la référence de comparaison et le graphique des statistiques sortaient dans le mauvais ordre.
- L'ajout d'un dépôt depuis une URL SSH comportant un port (`ssh://git@hôte:2222/groupe/projet.git`) produisait un nom de dépôt erroné, sur les trois plateformes ; les miroirs SSH des plateformes (`ssh.github.com`, `altssh.gitlab.com`, `altssh.bitbucket.org`) sont maintenant reconnus, comme ils l'étaient déjà pour les remotes locaux.
- Textes du moteur restés en français dans l'interface anglaise : le préfixe de toutes les erreurs de syntaxe YAML de l'éditeur, les erreurs réseau et « fournisseur inconnu », et le libellé *Script d'installation* de la fenêtre de mise à jour.
- La vérification des mises à jour conservait son résultat six heures, textes déjà traduits compris : changer de langue laissait la formulation précédente jusqu'à l'expiration du cache.
- Mémoire : le cache des réponses de l'API grossissait sans limite sur une session longue, et des entrées de cache identifiées par l'adresse mémoire d'un objet pouvaient survivre à une déconnexion et resservir au compte suivant.

## [0.5.0] - 2026-09-15

### Ajouté

- **Comparaison d'exécutions** : un bouton *Comparer* sur chaque exécution terminée montre ce qui a changé depuis une référence — par défaut la dernière exécution réussie du même workflow (même branche, sinon branche par défaut), ou l'exécution précédente si elle a réussi ; toute autre exécution peut être choisie. Jobs cassés, réparés, toujours en échec, nouveaux ou supprimés, étape en échec (GitHub), écarts de durée totale et par job, puis commits et fichiers modifiés entre les deux avec un lien vers le diff sur la plateforme. Les changements de configuration CI et les échecs sur le même commit (probablement instables) sont signalés. Disponible sur GitHub, GitLab, Bitbucket et en mode démo.

### Modifié

- *Paramètres › Dépôts suivis* : les listes *Ajoutés manuellement* et *Masqués* se replient quand elles contiennent plus de 5 dépôts.

## [0.4.1] - 2026-09-15

### Ajouté

- Documentation de dépannage (application et README) : pourquoi macOS demande deux fois le mot de passe du trousseau au démarrage, et comment vider le cache de l'interface sur les versions antérieures.

### Corrigé

- Après une mise à jour, l'application pouvait continuer d'afficher l'interface de la version précédente (par exemple sans la section *Notifications* des paramètres en 0.4.0) : le cache du moteur web resservait l'ancienne page. L'adresse de l'interface change désormais à chaque version installée.

## [0.4.0] - 2026-09-15

### Ajouté

- **Notifications système** quand un pipeline suivi échoue ou repasse au vert : message dans l'application avec un bouton *Voir*, et notification du système quand la fenêtre est en arrière-plan (AppleScript sous macOS, notification PowerShell sous Windows, `notify-send` ou D-Bus sous Linux, notification web dans le navigateur). *Paramètres › Notifications* permet de choisir les échecs et/ou les retours au vert, tous les dépôts ou seulement les favoris, et d'envoyer une notification d'essai ; `--test-notification` fait de même depuis un terminal.
- **Statistiques des exécutions** dans un nouvel onglet *Statistiques* de chaque dépôt : taux de réussite, durées médiane et P90 avec leur tendance, graphique des durées, et pour chaque job taux de réussite, durées et historique, sur les 20, 50 ou 100 dernières exécutions terminées, pour un workflow ou tous, sur toutes les branches ou la branche par défaut.
- **Détection des jobs instables** (« flaky ») : un job qui a échoué puis réussi sur le même commit (relance du job ou du pipeline) ou qui alterne souvent entre succès et échec est signalé, à partir de toutes les tentatives de chaque exécution (`filter=all` sur GitHub, jobs relancés sur GitLab).
- Mode démo : durées variables, un workflow qui ralentit et des tests instables pour explorer les statistiques, et un pipeline en échec qui déclenche une notification.
- Liens vers le site et la démo en ligne (https://easy-ci.netlify.app) dans les README.
- Le workflow de release redéploie le site pour que sa démo en ligne utilise la nouvelle version (build hook Netlify dans le secret `NETLIFY_BUILD_HOOK`, ignoré avec un avertissement s'il est absent).
- Notes de version bilingues : chaque GitHub Release reprend la section de la version dans `CHANGELOG.md` et `CHANGELOG.fr.md`, et la fenêtre de mise à jour les affiche dans la langue de l'interface.

### Modifié

- Les notes de version ne contiennent plus la liste des pull requests générée par GitHub (qui mentionnait notamment la mise à jour du cask Homebrew de la version précédente).

### Corrigé

- Dans les listes d'exécutions, l'auteur ne chevauche plus la branche et le commit quand la fenêtre est étroite : les informations sont tronquées et l'auteur n'est affiché que si la ligne est assez large.

## [0.3.0] - 2026-09-14

### Ajouté

- Interface en anglais : l'application suit la langue du système (français ou anglais, anglais pour les autres langues) et se change dans *Réglages › Apparence* ou depuis l'écran de connexion. La documentation intégrée, les messages d'erreur, les résultats de validation et les commentaires des pipelines générés sont également traduits.
- `npm run i18n:check` (lancé en CI) signale les textes d'interface écrits en dur et les écarts entre catalogues.

## [0.2.0] - 2026-09-14

### Ajouté

- Scripts d'installation et de mise à jour en une commande : macOS et Linux (`curl … | bash`), Windows (`irm … | iex`), avec options pour une version précise, un dépôt privé ou une archive locale.
- Tap Homebrew : `brew tap rodolphe37/easy-ci && brew install --cask easy-ci`.
- Détection des nouvelles versions : vérification de la dernière GitHub Release au démarrage puis toutes les 6 heures, affichage des notes de version et de la commande de mise à jour adaptée au mode d'installation (Homebrew, script, PowerShell), avec *Ignorer cette version*, un rappel dans la barre latérale et une section *Réglages › Mises à jour*.
- Métadonnées de version de l'exécutable Windows.
- Section À propos dans les Réglages avec des liens vers le code source, le suivi des problèmes et le journal des modifications.
- Fichiers de projet open source : licence MIT, README en anglais et en français, guide de contribution, code de conduite, politique de sécurité, guide d'assistance, modèles d'issues et de pull requests, configuration Dependabot, documentation d'architecture.

### Modifié

- Les scripts d'installation sont testés en CI sur l'archive construite pour chaque plateforme, suivis d'un autodiagnostic de l'application installée.
- Le workflow *Package* ne conserve plus les archives construites (elles peuvent être gardées à la demande lors d'un lancement manuel) ; les releases les gardent un jour avant de les publier.
- L'échec de l'ouverture de la pull request du cask Homebrew ne fait plus échouer la release.

### Corrigé

- Le cask Homebrew utilise la syntaxe actuelle `depends_on macos:` et la vérification d'URL par défaut (aucun avertissement d'obsolescence avec Homebrew 7).

## [0.1.0] - 2026-09-14

Première version publique.

### Ajouté

- **Surveillance** de GitHub Actions, GitLab CI/CD (y compris les instances auto-hébergées) et Bitbucket Pipelines, avec un compte par plateforme, découverte automatique des dépôts et des pipelines, ajouts manuels, dépôts masqués et favoris.
- **Statuts en direct**, tableau de bord général (workflows en échec, pipelines en cours, taux de réussite, santé des dépôts) et palette de commandes.
- **Détail des exécutions** : jobs regroupés par étape, steps, logs avec couleurs ANSI, sections repliables, recherche et horodatage, logs en direct sur GitLab et Bitbucket, annotations, extrait de l'erreur et accès direct à la ligne en échec ; relance (tous les jobs ou ceux en échec) et annulation.
- **Projets locaux** : détection des clones Git dans des dossiers racines, liaison manuelle ou clonage, état de la branche et du dépôt distant, fetch et pull en avance rapide (manuel ou automatique), état et diff des fichiers CI, ouverture dans le gestionnaire de fichiers, l'éditeur ou le terminal.
- **Édition des fichiers CI** dans le clone local : éditeur YAML CodeMirror avec complétion des mots-clés, validation en direct propre à chaque plateforme avec erreurs positionnées, CI Lint officiel de GitLab, aperçu des jobs, diff, protection contre les conflits, commit local sur une nouvelle branche, push et création de pull/merge request sur action explicite.
- **Génération de pipelines** à partir de la stack détectée (Node.js, Python, Go, Rust, Java/Kotlin, Android, PHP, Ruby, .NET, monorepos) : assistant en cinq étapes avec aperçu validé en direct — étapes, matrice de versions, cache, déclencheurs, image Docker et déploiement — écrit dans le clone local. Modèles déterministes, sans IA.
- **Mode démo** avec dépôts simulés, pipelines en cours et clones locaux.
- Documentation intégrée, thèmes clair et sombre, fenêtre native avec icônes de l'application pour macOS, Windows et Linux.
- CI/CD du projet : lint et tests sous Linux, macOS et Windows, applications PyInstaller autonomes pour macOS (Apple Silicon et Intel), Windows et Linux, GitHub Releases automatisées avec empreintes SHA-256.

[Unreleased]: https://github.com/rodolphe37/easy-ci/compare/v0.6.7...HEAD
[0.6.7]: https://github.com/rodolphe37/easy-ci/compare/v0.6.6...v0.6.7
[0.6.6]: https://github.com/rodolphe37/easy-ci/compare/v0.6.5...v0.6.6
[0.6.5]: https://github.com/rodolphe37/easy-ci/compare/v0.6.4...v0.6.5
[0.6.4]: https://github.com/rodolphe37/easy-ci/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/rodolphe37/easy-ci/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/rodolphe37/easy-ci/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/rodolphe37/easy-ci/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/rodolphe37/easy-ci/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/rodolphe37/easy-ci/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/rodolphe37/easy-ci/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/rodolphe37/easy-ci/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/rodolphe37/easy-ci/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/rodolphe37/easy-ci/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/rodolphe37/easy-ci/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/rodolphe37/easy-ci/releases/tag/v0.1.0
