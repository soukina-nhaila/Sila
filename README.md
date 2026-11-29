# Workshop 2 : Analyse Statique de Sécurité (SAST)
## Projet SILA :
**Nom et prénom :** Soukina Nhaila                 
**Groupe:**  groupe 12                          
**Dépôt GitHub :** https://github.com/soukina-nhaila/Sila  
**Branche :** `workshop2groupe12`  
**Outils utilisés :** SonarQube, Semgrep, pip-audit, npm audit et GitHub Actions.

---

## 1. Présentation du Workshop

Ce workshop a pour objectif de mettre en place une démarche d'analyse statique de sécurité (SAST – Static Application Security Testing) sur le projet SILA.

L'analyse statique consiste à examiner le code source et les dépendances d'une application afin d'identifier des vulnérabilités potentielles, des erreurs de programmation et des mauvaises pratiques de développement, sans exécuter directement l'application pour réaliser cette analyse.

Deux outils principaux ont été utilisés :

- **SonarQube :** pour analyser la qualité du code, détecter les problèmes de sécurité, de fiabilité et de maintenabilité.
- **Semgrep :** pour rechercher des motifs de code potentiellement dangereux à l'aide de règles de sécurité.


Enfin, les analyses ont été intégrées dans un workflow GitHub Actions afin d'automatiser les contrôles lors des événements Push et Pull Request.

### Objectifs

- Installer et configurer SonarQube.
- Analyser le code source du projet avec SonarQube.
- Effectuer une analyse de sécurité avec Semgrep.
- Comparer les résultats obtenus avec les deux outils.
- Automatiser les analyses avec GitHub Actions.
- Proposer des solutions pour les problèmes détectés.



---

## 2. Environnement de travail

Le projet a été analysé dans l'environnement suivant :

| Élément | Configuration |
|---|---|
| Système d'exploitation | Windows |
| Terminal | Git Bash |
| Gestion de versions | Git |
| Hébergement du code | GitHub |
| Conteneurisation | Docker Desktop |
| Application | SILA |
| Backend | Python / FastAPI |
| Frontend | Next.js / React / TypeScript |
| Base de données | MongoDB |
| Analyse SAST | SonarQube et Semgrep |
| Automatisation | GitHub Actions |

---

## 3. Préparation du projet

Le travail a été réalisé sur une branche dédiée au Workshop 2 afin de séparer les modifications et les résultats de cette activité des autres workshops.

Branche utilisée :

```bash
workshop2groupe12
```


Le dépôt GitHub utilisé est :

```text
https://github.com/soukina-nhaila/Sila.git
```

---

## 4. Analyse statique avec SonarQube

### 4.1. Présentation de SonarQube

SonarQube est une plateforme d'analyse automatique de la qualité et de la sécurité du code source.

Il permet notamment de détecter :

- Les vulnérabilités de sécurité.
- Les problèmes de fiabilité.
- Les problèmes de maintenabilité.
- Les mauvaises pratiques de programmation.
- Les problèmes liés à la qualité du code.

### 4.2. Démarrage de SonarQube avec Docker

SonarQube a été exécuté dans un conteneur Docker.

L'interface Web est accessible à l'adresse :

```text
http://localhost:9000
```

L'état du conteneur peut être vérifié avec :

```bash
docker ps
```

L'état du serveur SonarQube a été vérifié avec :

```bash
curl -sS http://localhost:9000/api/system/status
```

Le serveur a répondu avec le statut :

```json
{
  "status": "UP"
}
```

### 4.3. Création du projet SonarQube

Un projet a été créé depuis l'interface SonarQube avec les informations suivantes :

| Paramètre | Valeur |
|---|---|
| Nom du projet | SILA-Workshop2-G12 |
| Project Key | SILA-Workshop2-G12 |
| Version de SonarQube | 26.10.0.133078 |

Un token d'analyse a ensuite été généré depuis l'interface SonarQube.

Le token a été utilisé localement comme variable d'environnement, sans être ajouté au dépôt GitHub.

Dans Git Bash :

```bash
read -s -p "Enter SonarQube Token: " SONAR_TOKEN
echo
```

Vérification de son fonctionnement :

```bash
curl -sS -u "$SONAR_TOKEN:" \
"http://localhost:9000/api/authentication/validate"
```

Résultat obtenu :

```json
{"valid":true}
```
![](screenshots/5.png)
### 4.4. Analyse du code source

L'analyse a été lancée depuis la racine du projet avec l'image Docker officielle du scanner SonarQube.

Commande utilisée :

```bash
MSYS_NO_PATHCONV=1 docker run --rm \
  -e SONAR_HOST_URL="http://host.docker.internal:9000" \
  -e SONAR_TOKEN="$SONAR_TOKEN" \
  -v "$(pwd -W):/usr/src" \
  -w /usr/src \
  sonarsource/sonar-scanner-cli:latest \
  -Dsonar.projectKey=SILA-Workshop2-G12 \
  -Dsonar.projectName="SILA Workshop 2" \
  -Dsonar.sources=backend/app,frontend/app,frontend/components,frontend/lib \
  -Dsonar.tests=tests \
  -Dsonar.python.version=3.12 \
  -Dsonar.scm.provider=git
```

L'analyse s'est terminée avec succès :

```text
ANALYSIS SUCCESSFUL
EXECUTION SUCCESS
```

![](screenshots/6-1.png)
![](screenshots/6-2.png)


### 4.5. Résultats de SonarQube

Les résultats relevés pendant l'analyse comprennent les catégories suivantes :

| Catégorie | Nombre d'occurrences recensées |
|---|---:|
| Security | 16 |
| Reliability | 10 |
| Maintainability | 1 |
| **Total** | **27** |

![](screenshots/6-4.png)

**le dashboard dans SonarQube de sila-workshop2-grp12**

![](screenshots/6-3.png)

Détail des problèmes trouvés dans SonarQube, la zone issues du projet sila-workshop2  :

#### A. Problèmes de sécurité

| Fichier | Problème détecté | Sévérité |
|---|---|---|
| `backend/app/core.py` | Paramètres bcrypt à renforcer | High |
| `backend/app/seed.py` | Présence potentielle d'un mot de passe codé en dur | Medium |
| `backend/app/seed.py` | Utilisation d'un générateur pseudo-aléatoire | Medium |
| `backend/app/lab.py` | Cookie sans attribut HttpOnly | Low |
| `backend/app/lab.py` | Cookie sans attribut Secure | Low |

Le problème lié au générateur pseudo-aléatoire apparaît à plusieurs endroits du fichier `seed.py`.

#### B. Problèmes de fiabilité

| Fichier | Problème détecté | Sévérité |
|---|---|---|
| `backend/app/main.py` | Positionnement de CORSMiddleware dans la chaîne des middlewares | Blocker |
| `backend/app/lab.py` | Utilisation de `open()` synchrone dans une fonction asynchrone | High |
| `backend/app/auth.py` | Expression régulière pouvant entraîner un temps d'exécution excessif | Medium |
| `frontend/app/login/page.tsx` | Attribut `type` manquant sur un bouton | Medium |
| `frontend/app/register/page.tsx` | Attribut `type` manquant sur un bouton | Medium |
| `frontend/components/Header.tsx` | Attribut `type` manquant sur un bouton | Medium |

Certaines de ces alertes apparaissent à plusieurs emplacements dans les fichiers concernés.

#### C. Problème de maintenabilité

| Fichier | Problème détecté | Sévérité |
|---|---|---|
| `backend/app/main.py` | Organisation de la chaîne des middlewares | Blocker |




---

## 5. Analyse statique avec Semgrep

### 5.1. Présentation de Semgrep

Semgrep est un outil d'analyse statique qui recherche des motifs de code pouvant représenter des problèmes de sécurité.

Il utilise des règles prédéfinies ou personnalisées pour détecter des pratiques dangereuses dans différents langages de programmation.

### 5.2. Exécution de Semgrep avec Docker

L'image Docker de Semgrep a été utilisée pour analyser les répertoires Backend et Frontend.

Commande exécutée :

```bash
MSYS_NO_PATHCONV=1 docker run --rm \
  -v "$(pwd -W):/src" \
  -w /src \
  semgrep/semgrep \
  semgrep scan \
  --config auto \
  --json \
  --output reports/workshop2/semgrep-before.json \
  backend frontend
```

Cette commande permet :

1. De lancer Semgrep dans un conteneur Docker.
2. De monter le projet dans le conteneur.
3. D'utiliser la configuration automatique des règles.
4. D'analyser les répertoires `backend` et `frontend`.
5. De générer un rapport JSON contenant les résultats.

### 5.3. Résultats de Semgrep

L'analyse a porté sur :

- 46 fichiers suivis par Git.
- 3 langages principaux et plusieurs formats complémentaires.
- 1 074 règles disponibles dans la configuration automatique.
- 462 règles effectivement exécutées.

Résultat final :

```text
TOTAL FINDINGS: 1
```

Une seule détection a été relevée :

| Paramètre | Résultat |
|---|---|
| Règle | `python.fastapi.security.wildcard-cors.wildcard-cors` |
| Fichier | `backend/app/main.py` |
| Ligne | 23 |
| Sévérité | WARNING |
| Problème | Configuration CORS autorisant toutes les origines avec `*` |

Message de Semgrep :

```text
CORS policy allows any origin (using wildcard '*').
This is insecure and should be avoided.
```

![](screenshots/2.png)
![](screenshots/2-1.png)
![](screenshots/2-2.png)

### 5.4. Explication du problème détecté

Dans le fichier `backend/app/main.py`, la configuration du mode Vulnerable contient une politique CORS permissive :

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"]
)
```

L'utilisation de `*` permet d'autoriser toutes les origines.

Cette configuration est considérée comme risquée, car elle ne limite pas les origines autorisées à communiquer avec l'application.

Le projet SILA possède également un mode Secure dans lequel les origines autorisées sont définies explicitement à partir de la variable d'environnement `CORS_ORIGINS`.

Le résultat de Semgrep montre donc que l'outil peut identifier une configuration CORS potentiellement dangereuse dans le code source, même lorsque cette configuration appartient à une branche de code destinée au mode Vulnerable.

### 5.5. Rapport JSON

Le rapport généré est enregistré dans :

```text
reports/workshop2/semgrep-before.json
```

Ce fichier contient les informations détaillées de la détection : règle, fichier concerné, ligne et message.

---

## 6. Comparaison entre SonarQube et Semgrep

Les deux outils ont été utilisés sur le même projet, mais ils n'ont pas produit le même nombre de détections.

| Critère | SonarQube | Semgrep |
|---|---|---|
| Type d'analyse | Analyse de qualité et de sécurité | Analyse statique basée sur des règles |
| Sécurité | Plusieurs problèmes détectés | 1 problème détecté |
| Fiabilité | Plusieurs problèmes détectés | Aucun résultat supplémentaire relevé |
| Maintenabilité | Problème détecté | Aucun résultat supplémentaire relevé |
| Rapport | Tableau de bord Web | Rapport JSON |
| Utilisation | Analyse globale de la qualité du code | Recherche ciblée de motifs dangereux |

### 6.1. Analyse des différences

SonarQube a identifié plusieurs problèmes concernant la sécurité, la fiabilité et la maintenabilité.

Semgrep a identifié une configuration CORS permissive dans `backend/app/main.py`.

Les deux outils ont donc signalé des problèmes liés à la sécurité CORS, mais ils n'ont pas détecté exactement le même problème :

- SonarQube a signalé un problème d'organisation de la chaîne des middlewares.
- Semgrep a détecté l'utilisation de `allow_origins=["*"]`.

Les autres problèmes recensés par SonarQube ne figurent pas dans le résultat de cette exécution de Semgrep.

Cela ne signifie pas que Semgrep est incapable de détecter ces problèmes. Les résultats dépendent notamment des règles activées, de la configuration utilisée et du contexte du code analysé.

### 6.2. Complémentarité des outils

SonarQube est particulièrement intéressant pour obtenir une vision globale de la qualité du code et identifier différentes catégories de problèmes.

Semgrep est utile pour effectuer des recherches ciblées sur des motifs de code dangereux et appliquer des règles spécifiques à un langage ou à un framework.

L'utilisation combinée des deux outils permet d'obtenir une analyse plus complète que l'utilisation d'un seul outil.

---

## 7. Intégration dans GitHub Actions

### 7.1. Objectif

Afin d'automatiser les contrôles de sécurité, un workflow GitHub Actions a été configuré dans :

```text
.github/workflows/security.yml
```

Le workflow est déclenché lors des événements suivants :

```yaml
on: [push, pull_request]
```

Il comporte quatre jobs principaux.

### 7.2. Job Semgrep

Ce job lance l'analyse statique avec Semgrep en utilisant la configuration automatique :

```yaml
semgrep:
  runs-on: ubuntu-latest
  container:
    image: semgrep/semgrep
  steps:
    - uses: actions/checkout@v4
    - name: Run Semgrep
      run: semgrep scan --config auto --exclude SECURITY_LAB --exclude backend/app/lab.py backend frontend
```

Les répertoires Backend et Frontend sont analysés.

L'option `--exclude` permet d'exclure certains éléments du périmètre de cette analyse automatisée.

### 7.3. Job Dependencies

Ce job analyse les dépendances Python et JavaScript.

Pour Python :

```yaml
- name: Audit Python dependencies
  run: pip-audit -r backend/requirements.txt
  continue-on-error: true
```

Pour JavaScript :

```yaml
- name: Audit Node.js dependencies
  run: cd frontend && npm audit --audit-level=high
  continue-on-error: true
```

L'option `continue-on-error: true` permet de conserver les résultats des analyses et de poursuivre les autres étapes du workflow même lorsqu'une vulnérabilité est détectée.

Cette option ne signifie pas que les dépendances sont sécurisées ou que les vulnérabilités sont corrigées.

### 7.4. Job Gitleaks

Gitleaks est utilisé pour rechercher des secrets potentiellement exposés dans le dépôt Git.

Il peut notamment détecter des éléments tels que :

- Des clés API.
- Des tokens.
- Des mots de passe.
- Des informations sensibles présentes dans l'historique Git.

Configuration :

```yaml
gitleaks:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0
    - uses: gitleaks/gitleaks-action@v2
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### 7.5. Job Trivy

Trivy est utilisé pour analyser les images Docker du Backend et du Frontend.

Les images sont construites avec :

```bash
docker build -t sila-backend ./backend
docker build -t sila-frontend ./frontend
```

Le workflow analyse ensuite les vulnérabilités de sévérité HIGH et CRITICAL.

Configuration utilisée :

```yaml
- name: Scan backend image
  uses: aquasecurity/trivy-action@v0.36.0
  with:
    image-ref: sila-backend
    severity: HIGH,CRITICAL
    exit-code: "0"

- name: Scan frontend image
  uses: aquasecurity/trivy-action@v0.36.0
  with:
    image-ref: sila-frontend
    severity: HIGH,CRITICAL
    exit-code: "0"
```

L'option `exit-code: "0"` permet de ne pas faire échouer le job uniquement à cause des vulnérabilités détectées pendant le scan.

### 7.6. Résultat de l'intégration

Après la configuration du workflow et les ajustements nécessaires, l'exécution de GitHub Actions s'est terminée avec succès.

Les contrôles automatisés sont exécutés lors des Push et Pull Request sur le dépôt.

Le statut Passed indique que les jobs du workflow ont terminé avec succès selon la configuration définie. Il ne signifie pas que toutes les vulnérabilités identifiées ont été corrigées.

![](screenshots/7.png)

---

## 8. Solutions et recommandations proposées

À partir des résultats obtenus, plusieurs améliorations peuvent être proposées.

| Problème | Solution recommandée |
|---|---|
| CORS trop permissif | Limiter les origines autorisées aux domaines nécessaires |
| Paramètres bcrypt insuffisants | Utiliser des paramètres de hachage adaptés et suffisamment robustes |
| Mot de passe potentiellement codé en dur | Utiliser des variables d'environnement ou un gestionnaire de secrets |
| Générateur pseudo-aléatoire | Utiliser un générateur cryptographiquement sécurisé lorsque les valeurs ont un rôle de sécurité |
| Lecture synchrone dans une fonction asynchrone | Utiliser une API de fichiers asynchrone ou isoler les opérations bloquantes |
| Expression régulière coûteuse | Simplifier l'expression et limiter la taille des entrées |
| Attribut type manquant | Ajouter explicitement `type="button"` ou `type="submit"` selon le comportement attendu |
| Cookie sans HttpOnly | Ajouter l'attribut HttpOnly lorsque le cookie contient des informations sensibles |
| Cookie sans Secure | Activer Secure lorsque l'application est utilisée en HTTPS |
| Dépendances Python vulnérables | Mettre à jour les packages vers des versions corrigées compatibles |
| Dépendances JavaScript vulnérables | Étudier et appliquer les mises à jour compatibles avec Next.js et les autres packages |

Ces recommandations constituent des pistes d'amélioration. Elles n'ont pas été appliquées au code source dans le cadre de ce travail.

---

## 9. Conclusion

Ce workshop a permis de mettre en pratique plusieurs outils de sécurité destinés à l'analyse statique du code et à la vérification des dépendances.
l'utilisation combinée de SonarQube et Semgrep  permet d'améliorer la visibilité sur les risques de sécurité d'une application. L'automatisation avec GitHub Actions facilite la répétition de ces contrôles tout au long du développement.

---

