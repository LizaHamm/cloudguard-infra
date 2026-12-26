# CloudGuard — TP5 DevSecOps
**Dernière validation observée : 26 décembre 2026.**

## 1. Périmètre et choix technologiques

CloudGuard centralise les incidents informatiques d’AtlasOps. Le backend Python/FastAPI utilise PostgreSQL 17 ; le frontend est statique (HTML/CSS/JavaScript), servi par Nginx. Le projet est déployé sur K3s, sur une VM Debian accessible via Tailscale et SSH.

Le support TP5 propose GitLab, Java/Maven et Vue.js. Notre adaptation utilise GitHub Actions, Python et JavaScript natif. Les deux workflows versionnés sont `.github/workflows/ci-cd.yml`.

- Backend : [dépôt et workflow](https://github.com/LizaHamm/cloudguard-backend).
- Frontend : [dépôt et workflow](https://github.com/LizaHamm/cloudguard-frontend).
- Infrastructure : [dépôt](https://github.com/LizaHamm/cloudguard-infra).
- SonarQube Cloud : [backend](https://sonarcloud.io/dashboard?id=LizaHamm_cloudguard-backend&branch=main), [frontend](https://sonarcloud.io/dashboard?id=LizaHamm_cloudguard-frontend&branch=main).

## 2. Contrôles et politique de livraison

| Contrôle | Backend | Frontend |
|---|---|---|
| Tests | Unitaires, contrats et intégration avec PostgreSQL éphémère | Contrôles Python statiques et tests JavaScript fonctionnels avec DOM/API simulés |
| SCA | OWASP Dependency-Check sur requirements.lock, renommé requirements.txt pour l’analyseur | OWASP Dependency-Check / RetireJS, inventaire JavaScript statique et scripts externes ; aucun manifeste npm |
| SAST et qualité | SonarQube Cloud, analyse CI et Quality Gate obligatoire | SonarQube Cloud, import LCOV et Quality Gate obligatoire |
| Seuil SCA | CVSS >= 7 : échec | CVSS >= 7 : échec |
| Contrôle complémentaire | Dépendances figées avec empreintes et actions épinglées | Trivy : détection de secrets et vulnérabilités HIGH/CRITICAL de l’image candidate |
| Publication | GHCR par SHA, main uniquement | GHCR par SHA, main uniquement ; archive de l’image effectivement scannée puis vérification SHA256 |
| Déploiement | SSH via Tailscale, identité de CI, K3s | Même principe |

Les jobs test, OWASP et SonarQube sont nécessaires avant le build. Pour le frontend, SonarQube attend les tests et télécharge leur artefact LCOV ; le build attend les trois contrôles. Trivy analyse ensuite l’image candidate avant sa publication. Aucun contrôle requis n’est rendu facultatif par `continue-on-error`. Les rapports OWASP sont conservés comme artefacts, y compris si le scanner échoue. La publication/déploiement sur main ne doivent pas être confondus avec les étapes naturellement ignorées sur les pull requests.

OWASP utilise l’image à base préchargée `registry.gitlab.com/gitlab-ci-utils/docker-dependency-check:latest`, résolue par digest au moment de l’exécution, avec `--noupdate`. Ce choix évite une dépendance directe à la mise à jour NVD qui avait échoué ; il impose de vérifier la fraîcheur de la base. Pour le frontend, la présence du rapport et la fin de RetireJS sont contrôlées ; ne pas assimiler zéro bibliothèque identifiée à zéro vulnérabilité.

## 3. Fiche de décision : alerte de code

- Outil : SonarQube, règle `githubactions:S2612`.
- Fichier : backend, `.github/workflows/ci-cd.yml`.
- Problème : droits d’écriture trop larges via `chmod -R a+rwX` sur les répertoires OWASP.
- Risque : modification de rapports ou de fichiers de travail par des comptes qui n’en ont pas besoin.
- Décision : supprimer les droits universels, utiliser `umask 077`, restreindre le périmètre d’analyse et récupérer les rapports du conteneur sans ouverture globale des permissions. Aucun masquage de l’alerte.
- Validation : la CI backend avec Quality Gate obligatoire est passée après intégration. La capture de la règle et le workflow corrigé documentent la remédiation.

## 4. Fiches de décision : dépendances et image

### Alerte OWASP backend
Le rapport HTML Dependency-Check 13.1.0 du 26/12 indique 21 dépendances analysées, une dépendance signalée et une alerte de niveau MEDIUM, non supprimée : `opentelemetry-api` 1.46.2, CVE-2026-54285, score CVSS 5.3. L’avis décrit le client JavaScript `@opentelemetry/core` avant 2.8.0, tandis que le composant identifié est Python (PyPI). Il existe une possible association CPE erronée. Décision : conserver l’alerte visible, ne pas appliquer de suppression définitive, vérifier l’applicabilité de l’avis et la présence réelle du composant affecté. Le seuil 7 n’est pas franchi. Réexamen avant prochaine livraison ou à la prochaine actualisation de la base ; ne pas présenter cette alerte comme corrigée ni comme un faux positif confirmé.

### Alerte Trivy frontend
Le premier scan de l’image Alpine 3.24.2 identifiait des composants affectés ; exemple : paquet nginx 1.30.6-r1, CVE-2026-113425, sévérité CRITICAL, version corrigée indiquée 1.30.7-r0. Les quatre alertes critiques nginx et l’alerte critique brotli, ainsi que les alertes élevées des systèmes, sont visibles dans l’artefact Trivy initial. Décision : utiliser une image Nginx non privilégiée 1.30.9-alpine épinglée à son digest et appliquer `apk upgrade --no-cache` pendant la construction en tant que root, puis revenir à `USER nginx`. Le nouveau pipeline du frontend réussit Trivy sans neutraliser son seuil. Le rapport JSON final reste à archiver pour confirmer l’inventaire et les éventuelles sévérités hors filtre.

## 5. Preuve de blocage puis reprise

| Événement | Résultat et preuve |
|---|---|
| Backend — mise à jour NVD | `NvdApiRetryExceededException`, exit 8 ; build ignoré. Échec technique, pas une CVE détectée. |
| Backend — reprise OWASP | [Run 29](https://github.com/LizaHamm/cloudguard-backend/actions/runs/51954646822), 5 jobs réussis, 2 min 05 s, commit 8d93948. |
| Backend — avec SonarQube obligatoire | [Pipeline réussi](https://github.com/LizaHamm/cloudguard-backend/actions/runs/51963754596), 6 jobs verts : tests, OWASP, SonarQube, build, image et déploiement. |
| Frontend — Trivy avant remédiation | [Run initial](https://github.com/LizaHamm/cloudguard-frontend/actions/runs/51965188025), échec du scan d’image, alertes élevées et critiques. |
| Frontend — Quality Gate sur main | Run no 19, commit 3452a96 : couverture nouveau code mesurée à 0 %, seuil 80 %, 8 lignes à couvrir ; build, Trivy, image et deploy ignorés. C’est la preuve de blocage réelle sur main. |
| Frontend — reprise | [PR no 8](https://github.com/LizaHamm/cloudguard-frontend/pull/8), [commit 7713870](https://github.com/LizaHamm/cloudguard-frontend/commit/7713870), [checks du commit](https://github.com/LizaHamm/cloudguard-frontend/commit/7713870/checks). Run no 21 : sept jobs verts en 3 min 10 s, quatre artefacts. |

Correction de couverture : deux tests JavaScript natifs Node.js 24 exécutent le véritable `app.js` avec DOM et API simulés. L’exécution locale a mesuré 100 % des lignes et 85,37 % des branches selon Node.js, sans dépendance npm supplémentaire. Le rapport `coverage/lcov.info` est produit par les tests, publié/transféré puis importé via `sonar.javascript.lcov.reportPaths`. Le seuil 80 % est conservé ; le pipeline final est vert. La valeur précise de couverture du dernier tableau SonarQube doit être relevée séparément (les métriques Node et Sonar ne sont pas forcément identiques).

Les avertissements non bloquants observés concernent notamment des actions utilisant Node.js 20 et l’entrée Tailscale authkey dépréciée. Ils sont des points de maintenance, non des raisons de contourner les contrôles.

## 6. Vérification du déploiement et exploitation

Le 26/12/2026, les déploiements backend et frontend sont tous deux disponibles (1/1). Les pods actifs backend, frontend et postgres-0 sont Running/Ready. Le PVC postgres-data-postgres-0 est Bound (1 GiB, local-path, RWO). Les rollouts des deux applications ont réussi.

| Image déployée (tag Git observé dans K3s) | Commit |
|---|---|
| cloudguard-backend | 0e67566dcd629dd7309792d8764dd47f72d56f99 |
| cloudguard-frontend | 7713870f94f1ae8e8f40211f3965b5dc9d5c3048 |

Les imageID/digests sont visibles dans la capture K3s de recette finale. L’espace disque est limité (91 % utilisé, 862 Mo libres). Prévoir une extension de capacité ou un nettoyage contrôlé des anciennes images, sans supprimer le PVC ni les images actives.

Un incident d’exploitation antérieur `ErrImageNeverPull` PostgreSQL a été résolu par récupération de l’image et correction de `imagePullPolicy` de Never à IfNotPresent, suivies de la remise en disponibilité. Vérifier que cette politique est également persistée dans les manifests versionnés ; le patch en direct seul ne garantit pas la reproductibilité.

Accès à l’application par SSH et redirection locale du port frontend, via le réseau privé Tailscale. La connexion administrateur et l’affichage du tableau de bord ont été observés après les déploiements : 10 incidents, 5 ouverts, 2 en cours, 3 résolus, résolution 30 %, un critique non résolu. Cette capture est la preuve d’accès et de consultation ; le scénario complet de création, affectation, changement de statut et consultation de l’historique sur la dernière version doit être consigné séparément.

## 7. Secrets et limites

- `SONAR_TOKEN`, credentials SSH dédiés à la CI, clés Tailscale, hôtes SSH connus et secrets DB sont gérés séparément ; aucune valeur n’est reproduite dans ce document. L’analyse CI remplace l’analyse automatique SonarQube (configuration backend observée).
- Le scanner peut renvoyer succès malgré des alertes sous seuil ou hors périmètre. Une absence d’alerte ne prouve pas l’absence de faille.
- Les tests comportementaux JavaScript sont simulés ; le test métier sur le cluster les complète. Le ML est une extension indépendante du MVP et n’est pas considéré comme validé par ces pipelines.
- Une clé/token accidentellement visible dans une capture ne doit jamais être inclus dans le rapport ; révoquer et remplacer tout secret exposé.

## 8. Inventaire de remise

- [x] Deux workflows versionnés avec contrôles obligatoires.
- [x] Preuves d’échec/rétablissement et déploiements observés.
- [x] Fiches de décision : code, dépendance et image.
- [x] Capture d’accès et consultation après la livraison.
- [ ] Télécharger et conserver les rapports Dependency-Check HTML et JSON des deux dépôts ; le rapport HTML backend a été consulté.
- [ ] Conserver le rapport Trivy JSON final et le LCOV.
- [ ] Ajouter le lien direct du run frontend no 21 (le lien des checks du commit figure ci-dessus) et les captures de Quality Gate finale et paramètres masqués des deux projets.
- [ ] Compléter la preuve du parcours métier complet et vérifier les droits des rôles sur la version finale.
- [ ] Poser le tag `tp5-valide` sur chacun des deux commits effectivement validés, après vérification de leur correspondance avec les runs réussis. Ne pas déplacer un tag existant sans contrôle.
- [ ] Confirmer que le manifeste PostgreSQL versionné conserve `IfNotPresent`.

Les artefacts et captures doivent être enregistrés dans le dossier de remise du groupe (sans valeurs de secrets). Les liens indiqués sont ceux de dépôts privés, accessibles aux personnes autorisées.
