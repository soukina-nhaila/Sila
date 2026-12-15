# Workshop 5 : Analyse des vulnérabilités avec Trivy et Jenkins

## Projet SILA :
**Nom et prénom :** Soukina Nhaila                 
**Groupe:**  groupe 12                          
**Dépôt GitHub :** https://github.com/soukina-nhaila/Sila  
**Branche :** `workshop5groupe12`  

## 1. Objectifs du Workshop 5

L'objectif de ce workshop est d'intégrer l'analyse de sécurité dans le processus de développement et de déploiement du projet SILA.

Les objectifs sont :

- Analyser les configurations Kubernetes.
- Identifier les vulnérabilités de niveau HIGH et CRITICAL.
- Intégrer les analyses de sécurité dans un pipeline Jenkins.
- Générer et archiver les rapports de sécurité.
- Proposer des recommandations pour corriger les vulnérabilités détectées.

## 2. Environnement de travail

| Outil | Utilisation |
|---|---|
| Windows | Système d'exploitation |
| Git Bash | Terminal de travail |
| Docker Desktop | Gestion des conteneurs |
| Docker Compose | Orchestration des services |
| Jenkins | Pipeline CI/CD |
| Trivy 0.77.0 | Analyse de sécurité |
| Git / GitHub | Gestion du code source |

## 3. Vérification de l'environnement Docker

### 3.1 Vérification de Docker

```bash
docker --version
```

### 3.2 Vérification de Docker Compose

```bash
docker compose version
```

### 3.3 Vérification des images définies dans Docker Compose

```bash
docker compose config --images
```

### 3.4 Construction des images Docker

Depuis le répertoire principal du projet :

```bash
docker compose build
```

Cette commande permet de construire les images Docker nécessaires au fonctionnement de SILA.

![](screenshots/1-1.png)
![](screenshots/1-2.png)

## 4. Analyse des images Docker avec Trivy

### 4.1 Présentation de Trivy

Trivy est un outil open source de sécurité permettant de détecter plusieurs types de problèmes :

- Vulnérabilités des packages système.
- Vulnérabilités des dépendances applicatives.
- Mauvaises configurations.
- Secrets potentiellement exposés.

Dans ce workshop, Trivy est utilisé pour analyser les images Docker du backend, du frontend et de MongoDB.

*Téléchargeant l'image Docker de Trivy*


Nous avons utilisé Trivy directement depuis Docker, sans installation locale.

```bash
docker pull aquasec/trivy:0.77.0
```
![](screenshots/1.png)


### 4.2 Images analysées

| Image | Description |
|---|---|
| `sila-backend` | Image du backend FastAPI |
| `sila-frontend` | Image du frontend Next.js |
| `mongo:7` | Image de la base de données MongoDB |

Les analyses ont été réalisées sur les images Docker construites pour le projet.

### 4.3 Résultats du scan Backend

Image analysée : `sila-backend:latest`

| Niveau | Nombre de vulnérabilités |
|---|---:|
| HIGH | 71 |
| CRITICAL | 1 |
| TOTAL | 72 |

Quelques dépendances concernées :

- PyJWT : version 2.10.1
- PyMongo : version 4.10.1
- python-multipart : version 0.0.20
- Starlette : version 0.41.3

Exemples de versions correctives proposées par Trivy :

| Dépendance | Version détectée | Version corrective |
|---|---|---|
| PyJWT | 2.10.1 | 2.14.0 |
| PyMongo | 4.10.1 | 4.18.3 |
| python-multipart | 0.0.20 | 0.0.22 |
| Starlette | 0.41.3 | 0.49.1 |

![](screenshots/2.png)

### 4.4 Résultats du scan Frontend

Image analysée : `sila-frontend:latest`

| Niveau | Nombre de vulnérabilités |
|---|---:|
| HIGH | 62 |
| CRITICAL | 6 |
| TOTAL | 68 |

Quelques dépendances concernées :

- Next.js : version 14.2.18
- cross-spawn : version 7.0.3
- tar : version 6.2.1
- brace-expansion
- glob
- minimatch
- postcss

Exemple de vulnérabilité détectée :

- Next.js 14.2.18 : CVE-2025-29927.
- Version corrective indiquée : 14.2.25.

![](screenshots/3.png)

### 4.5 Résultats du scan MongoDB

Image analysée : `mongo:7`

| Niveau | Nombre de vulnérabilités |
|---|---:|
| HIGH | 33 |
| CRITICAL | 1 |
| TOTAL | 34 |

Les composants concernés comprennent notamment :

- Des packages du système Ubuntu.
- js-yaml.
- Des outils MongoDB utilisant des composants Go.
- gosu.

Quelques références détectées :

- CVE-2026-136270
- CVE-2026-59869
- CVE-2026-84375
- CVE-2026-78661
- CVE-2025-68121

![](screenshots/4.png)
### 4.6 Bilan global des analyses

| Image Docker | HIGH | CRITICAL | TOTAL |
|---|---:|---:|---:|
| Backend | 71 | 1 | 72 |
| Frontend | 62 | 6 | 68 |
| MongoDB | 33 | 1 | 34 |
| **Total** | **166** | **8** | **174** |

Les résultats montrent la présence de vulnérabilités importantes dans les dépendances applicatives et les composants système des images analysées.



## 5. Analyse des configurations Kubernetes

### 5.1 Objectif

Trivy permet également d'analyser les fichiers de configuration afin d'identifier les mauvaises pratiques de sécurité.
```
MSYS_NO_PATHCONV=1 docker run --rm \
-v "$(pwd -W):/project" \
-v trivy-cache:/root/.cache/trivy \
aquasec/trivy:0.77.0 \
--timeout 30m fs \
--scanners misconfig \
--severity HIGH,CRITICAL \
--parallel 1 \
--skip-dirs .git \
--skip-dirs node_modules \
--skip-dirs .next \
--skip-dirs venv \
--skip-dirs .venv \
--skip-dirs __pycache__ \
--skip-dirs reports \
--format table /project

```

Le fichier analysé est :

`devops/kubernetes/sila.yaml`

![](screenshots/12.png)
![](screenshots/11.png)
![](screenshots/10.png)

### 6.2 Résultats de l'analyse

| Niveau | Nombre |
|---|---:|
| HIGH | 5 |
| CRITICAL | 0 |
| TOTAL | 5 |

Les problèmes détectés concernent principalement :

| Ressource | Problème détecté |
|---|---|
| Backend | Absence de `readOnlyRootFilesystem: true` |
| Frontend | Absence de `readOnlyRootFilesystem: true` |
| MongoDB | Absence de `readOnlyRootFilesystem: true` |
| MongoDB Container | Security Context par défaut |
| MongoDB Pod | Security Context par défaut |

### 5.3 Recommandations pour corriger les problèmes

**1. Activer le système de fichiers en lecture seule**

Ajouter dans le `securityContext` des conteneurs concernés :

```yaml
securityContext:
  readOnlyRootFilesystem: true
```

Cette configuration permet de limiter les modifications non autorisées du système de fichiers du conteneur.



**2. Définir un Security Context pour MongoDB**

Exemple de configuration à adapter :

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
```

Il faut vérifier la compatibilité de ces paramètres avec l'image MongoDB et ses permissions avant de les appliquer.

**3. Appliquer le principe du moindre privilège**

Les conteneurs doivent disposer uniquement des permissions nécessaires à leur fonctionnement.

**4. Relancer les analyses**

Après les corrections, relançant Trivy afin de vérifier la disparition des mauvaises configurations détectées.

## 6. Analyse des Dockerfiles

Les Dockerfiles du projet ont également été vérifiés avec Trivy.

Résultat de l'analyse :

| Élément | Résultat |
|---|---|
| Dockerfiles analysés | Backend et Frontend |
| Misconfigurations détectées | 0 |

Ce résultat concerne uniquement les contrôles de mauvaise configuration effectués sur les Dockerfiles. Il ne signifie pas que les images ne contiennent aucune vulnérabilité.

## 7. Intégration de Trivy dans Jenkins

### 7.1 Objectif

L'objectif est d'automatiser les analyses de sécurité dans un pipeline Jenkins.

Le pipeline permet de :

1. Récupérer le code source depuis GitHub.
2. Construire les images Docker.
3. Analyser les images avec Trivy.
4. Analyser la configuration Kubernetes.
5. Générer les rapports de sécurité.
6. Archiver les rapports dans Jenkins.

### 7.2 Jenkinsfile

Le fichier `Jenkinsfile` est placé à la racine du projet SILA.

Il contient les différentes étapes du pipeline :

| Étape | Description |
|---|---|
| Checkout SCM | Récupération du projet depuis Git |
| Build Docker Images | Construction des images Backend et Frontend |
| Trivy Backend Scan | Analyse de l'image Backend |
| Trivy Frontend Scan | Analyse de l'image Frontend |
| Trivy MongoDB Scan | Analyse de l'image MongoDB |
| Kubernetes Misconfiguration Scan | Analyse du fichier Kubernetes |
| Security Reports | Préparation des rapports |
| Archive Artifacts | Archivage des rapports générés |

### 7.3 Seuil de sécurité

Les analyses sont configurées pour examiner les vulnérabilités de niveaux :

- HIGH
- CRITICAL

Pour que Jenkins bloque automatiquement le pipeline lorsqu'une vulnérabilité correspondant à ces niveaux est détectée, les commandes Trivy doivent inclure :

```bash
--severity HIGH,CRITICAL --exit-code 1
```

L'option `--exit-code 1` est nécessaire pour transformer la détection en échec du pipeline.
![](screenshots/18.png)

## 8. Recommandations générales

À partir des résultats obtenus, plusieurs améliorations sont recommandées :

| Composant | Recommandation |
|---|---|
| Backend | Mettre à jour les dépendances Python vulnérables |
| Frontend | Mettre à jour Next.js et les packages npm concernés |
| MongoDB | Utiliser une image corrigée et maintenir ses composants à jour |
| Kubernetes | Renforcer les Security Context |
| Docker | Appliquer le principe du moindre privilège |
| Jenkins | Configurer le blocage automatique selon les niveaux HIGH et CRITICAL |
| Sécurité | Effectuer régulièrement des analyses des dépendances et des images |

Les mises à jour doivent être testées avant leur intégration afin d'éviter les problèmes de compatibilité.

## 9. Conclusion

Ce Workshop a permis d'intégrer l'analyse de sécurité dans le projet SILA en utilisant Trivy et Jenkins.

Les analyses ont permis d'identifier des vulnérabilités dans les images Docker du backend, du frontend et de MongoDB, ainsi que des mauvaises configurations dans le fichier Kubernetes.

L'intégration de Trivy dans Jenkins permet d'automatiser les contrôles de sécurité et de conserver les rapports générés.

Ce travail constitue une étape importante dans l'amélioration de la sécurité du projet SILA et dans l'application des pratiques DevSecOps.

