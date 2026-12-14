# Workshop 4 : OWASP ZAP (DAST)

## Projet SILA :
**Nom et prénom :** Soukina Nhaila                 
**Groupe:**  groupe 12                          
**Dépôt GitHub :** https://github.com/soukina-nhaila/Sila  
**Branche :** `workshop4groupe12`  

## 1. Objectif

Découvrir OWASP ZAP et l'utiliser pour détecter automatiquement des problèmes de sécurité sur l'application web SILA, puis intégrer le scan passif dans un pipeline Jenkins.

## 2. Application testée

SILA est exécutée localement avec Docker Compose.

| Composant | Technologie | Adresse locale |
|---|---|---|
| Frontend | Next.js 14 | `http://localhost:3000` |
| Backend | FastAPI | `http://localhost:8000` |
| Base de données | MongoDB 7 | Port hôte `27018` |

Le conteneur ZAP cible le frontend via `http://host.docker.internal:3000`.

## 3. Démarrage de l'environnement

Depuis le dossier du projet :

```bash
docker compose up -d
docker compose ps
```

![](screenshots/1.png)
![](screenshots/2.png)

## 4. Scan passif avec OWASP ZAP Baseline

Le scan a été lancé avec l'image Docker de ZAP :

```bash
MSYS_NO_PATHCONV=1 docker run --rm \
  -v "$(pwd -W)/reports/zap:/zap/wrk/:rw" \
  zaproxy/zap-stable \
  zap-baseline.py \
  -t http://host.docker.internal:3000 \
  -m 3 \
  -r zap-baseline.html \
  -J zap-baseline.json
```

Les rapports sont générés dans `reports/zap/` :

- `zap-baseline.html`
- `zap-baseline.json`

Le Baseline Scan réalise principalement une analyse passive des réponses HTTP et recherche des indicateurs de problèmes de sécurité.
![](screenshots/3.png)
![](screenshots/4.png)

## 5. Résultats du scan passif

Le scan a exploré **36 URLs**.

| Résultat ZAP | Nombre |
|---|---:|
| PASS | 59 |
| WARN-NEW | 9 |
| FAIL-NEW | 0 |
| FAIL-INPROG | 0 |

Les alertes observées comprennent notamment :

- Content Security Policy (CSP) Header Not Set (ID `10038`) : risque moyen.
- Missing Anti-clickjacking Header (ID `10020`) : risque moyen.
- X-Content-Type-Options Header Missing (ID `10021`) : risque faible.
- Permissions Policy Header Not Set (ID `10063`) : risque faible.
- Cross-Origin-Embedder-Policy Header Missing or Invalid (ID `90004`) : risque faible.
- Cross-Origin-Opener-Policy / Cross-Origin-Resource-Policy : alertes de politique Cross-Origin relevées dans le rapport : risque faible.
- Authentication Request Identified (ID `10111`) informationnel.
- Sensitive Information in URL (ID `10024`) informationnel.
- Non-Storable Content (ID `10049`)
informationnel.
- User Controllable HTML Element Attribute (Potential XSS) (ID `10031`) informationnel.

### Interprétation des résultats

- **CSP absente :** une Content Security Policy permet de limiter les sources de contenu autorisées par le navigateur et contribue à réduire certains risques de XSS.
- **Protection anti-clickjacking absente :** l'absence d'un en-tête comme `X-Frame-Options` ou d'une directive CSP `frame-ancestors` peut permettre l'intégration d'une page dans un cadre non souhaité.
- **`X-Content-Type-Options` absent :** la valeur `nosniff` aide le navigateur à respecter le type MIME déclaré par le serveur.
- **Permissions Policy absente :** cet en-tête permet de contrôler l'accès à certaines fonctionnalités du navigateur.
- **Alertes Cross-Origin :** ces politiques renforcent l'isolation entre ressources et contextes d'origines différentes.
- **Alertes informationnelles :** elles signalent des requêtes ou comportements à examiner. Elles ne prouvent pas, à elles seules, qu'une vulnérabilité exploitable existe.

Les alertes ZAP sont des indicateurs à analyser. Chaque résultat doit être vérifié dans le contexte de l'application.

## 6. Intégration DAST dans Jenkins

Le pipeline Jenkins est défini dans le fichier `Jenkinsfile`, à la racine du dépôt.

**Job Jenkins :** `SILA-DAST-Workshop4`  
**Branche analysée :** `workshop4groupe12`

Le pipeline réalise les étapes suivantes :

1. récupération du code depuis le dépôt Git ;
2. préparation du dossier des rapports ;
3. lancement d'OWASP ZAP Baseline dans un conteneur Docker contre le frontend SILA ;
4. archivage des rapports générés comme artefacts du build Jenkins.

Les rapports sont archivés à partir du chemin `reports/zap/*`.

![](screenshots/8.png)

## 7. Scan actif : OWASP ZAP Full Scan

Un scan actif a été réalisé sur l'instance locale de test SILA à l'aide de zap-full-scan.py.

Pour limiter la durée du test, le Spider a été limité à une minute et les paramètres du scanner ont été ajustés.
```
MSYS_NO_PATHCONV=1 docker run --rm \
  -v "$(pwd -W)/reports/zap:/zap/wrk/:rw" \
  zaproxy/zap-stable \
  zap-full-scan.py \
  -t http://host.docker.internal:3000 \
  -m 1 \
  -r zap-active.html \
  -J zap-active.json \
  -I \
  -z "-config scanner.maxScanDurationInMins=5 -config scanner.maxRuleDurationInMins=1 -config scanner.threadPerHost=2"
  ```

*Résultats du scan actif*

Le scan a terminé et a exploré 36 URLs.

Résultat ZAP

![](screenshots/5.png)
![](screenshots/7.png)
![](screenshots/6.png)


*Alertes détectées*

| Alerte | ID ZAP | Occurrences |
|---|---:|---:|
| Missing Anti-clickjacking Header | `10020` | 9 |
| X-Content-Type-Options Header Missing | `10021` | 11 |
| Content Security Policy Header Not Set | `10038` | 11 |
| Permissions Policy Header Not Set | `10063` | 11 |
| Cross-Origin-Resource-Policy Header Missing or Invalid | `90004` | 9 |

*Analyse des résultats*

Le scan actif n'a détecté aucune alerte de type FAIL-NEW.

Les règles relatives notamment aux attaques suivantes ont affiché le statut PASS pendant cette exécution :

- Cross-Site Scripting (Reflected).    
- Cross-Site Scripting (Persistent).
- Cross-Site Scripting (DOM Based).
- SQL Injection.
- NoSQL Injection.

Le statut PASS signifie que ZAP n'a pas détecté de problème correspondant à la règle pendant ce scan. Il ne garantit cependant pas l'absence totale de vulnérabilités.

Les cinq avertissements concernent principalement l'absence d'en-têtes HTTP de sécurité. Ces éléments doivent être examinés et, si nécessaire, corrigés dans la configuration de l'application.

*Rapports générés*

Les rapports du scan actif sont enregistrés dans reports/zap/ :

- zap-active.html

- zap-active.json
## 8. Solutions et recommandations proposées

À partir des alertes identifiées par OWASP ZAP, plusieurs améliorations peuvent être apportées afin de renforcer la sécurité de l'application SILA.

| Problème détecté | Suggestion de correction |
|---|---|
| Missing Anti-clickjacking Header | Ajouter l'en-tête HTTP `X-Frame-Options: DENY` ou `SAMEORIGIN` afin d'empêcher l'intégration non autorisée de l'application dans une iframe. |
| X-Content-Type-Options Header Missing | Ajouter l'en-tête `X-Content-Type-Options: nosniff` pour empêcher le navigateur de deviner automatiquement le type MIME des fichiers. |
| Content Security Policy (CSP) Header Not Set | Définir une politique CSP adaptée à l'application avec l'en-tête `Content-Security-Policy`, afin de limiter les sources autorisées pour les scripts, styles et autres ressources. |
| Permissions Policy Header Not Set | Configurer l'en-tête `Permissions-Policy` pour désactiver les fonctionnalités du navigateur qui ne sont pas nécessaires à l'application. |
| Cross-Origin-Resource-Policy Header Missing or Invalid | Ajouter un en-tête `Cross-Origin-Resource-Policy` avec une valeur adaptée, par exemple `same-origin`, afin de contrôler le partage des ressources entre différentes origines. |

#### Recommandations complémentaires

- **Centraliser les en-têtes de sécurité :** configurer les en-têtes HTTP au niveau du serveur frontend ou du reverse proxy.
- **Vérifier la configuration :** relancer OWASP ZAP après chaque correction afin de vérifier la disparition des alertes.
- **Renforcer la protection contre les injections :** conserver la validation des données côté backend et utiliser des requêtes sécurisées pour les interactions avec MongoDB.
- **Protéger les formulaires :** appliquer une validation stricte des entrées utilisateur et un encodage approprié des données affichées.
- **Intégrer les tests DAST :** automatiser le scan OWASP ZAP dans le pipeline Jenkins pour détecter les problèmes de sécurité à chaque nouvelle version.


## 9. Conclusion

Ce workshop a permis de mettre en place un premier contrôle DAST avec OWASP ZAP sur l'application SILA. Le Baseline Scan a exploré 36 URLs et produit des rapports HTML et JSON. Il a signalé principalement des en-têtes HTTP de sécurité manquants ainsi que plusieurs alertes informationnelles.

L'intégration du scan passif dans Jenkins automatise cette vérification et permet de conserver les rapports à chaque exécution du pipeline. Les résultats doivent être examinés et suivis dans le temps afin d'améliorer progressivement la sécurité de l'application.
