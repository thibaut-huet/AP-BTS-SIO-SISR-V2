# Projet SonarQube et workflow GitHub Actions - AP_2

> **Étape 3 du parcours.** La VM SonarQube est installée (doc 01) et joignable
> via Tailscale (doc 02). Il reste à créer le projet, configurer les secrets et
> lancer l'analyse automatique.

---

## 1. Créer le projet et le token dans SonarQube

1. Ouvrir `http://100.105.124.41:9000` et se connecter (`admin`).
2. Changer le mot de passe administrateur quand il le demande.
3. **Créer le projet** : *Projects → Create project*.
   - Choisir **Local project** (libellé **Manually** dans certaines versions),
     et **pas** *GitHub*.
     > **Pourquoi local et pas GitHub ?** L'option *GitHub* associe SonarQube
     > au dépôt via une GitHub App : le serveur doit joindre `github.com` en
     > HTTPS et l'application doit être installée sur le dépôt. Ici SonarQube
     > est auto-hébergé derrière Tailscale, sans IP publique, et l'analyse est
     > **poussée par le SonarScanner** depuis le runner GitHub Actions avec
     > `SONAR_TOKEN`. L'intégration GitHub n'apporte donc rien et ajoute une
     > dépendance réseau inutile.
   - **Project key** : `redone-ap1-iac` (exactement, sans espace).
   - **Display name** : `RedOne - AP_1 Infrastructure as Code`.
   - **Méthode d'analyse** : si SonarQube demande *How do you want to
     analyze your repository?*, choisir **GitHub Actions**, et **pas**
     *Locally*.
     > Cet écran ne fait qu'afficher le mode d'emploi de la CI choisie
     > (extrait YAML, secrets à créer, rappel du token). Il ne configure rien
     > de définitif sur le projet : il doit simplement correspondre à la
     > réalité du pipeline, c'est-à-dire **GitHub Actions**. *Locally*
     > proposerait un scan depuis un poste avec `sonar-scanner`, ce qui n'est
     > pas le fonctionnement de l'AP_2.
   - **New Code** : garder **Follow the instance default**
     (*Use the instance's default*). Choisir *Custom* seulement si l'on veut
     imposer une autre définition du code nouveau (version précédente, nombre
     de jours, branche de référence) ; ce n'est pas nécessaire ici.
   - **Quality Gate** : garder **Follow the instance default**
     (*Use the instance's default*, c'est-à-dire la Quality Gate `Sonar way`).
     Choisir *Custom* seulement si l'on crée une gate dédiée aux seuils de
     l'AP_2. Le projet hérite alors d'une gate que
     `sonar.qualitygate.wait=true` évaluera de la même façon ; il n'y a donc
     rien à modifier côté pipeline.

> **Politique de filtrage retenue :** celle **par défaut** établie par
> l'instance, à savoir la Quality Gate `Sonar way`. Aucune règle de filtrage ou
> de seuil spécifique n'est ajoutée ; les anomalies remontées par SonarQube
> (dont celles du module Key Vault volontairement permissif de l'AP_1) sont
> donc évaluées selon cette politique standard.
4. **Générer un token** : avatar → *My Account → Security →
   Generate Tokens* (ou directement depuis l'écran GitHub Actions, bouton
   *Generate a token* — le résultat est identique, voir §2).
   - Nom : `github-actions-ap2`.
   - Type : *Project Analysis Token* ou *User Token*.
   - Copier le token immédiatement : il n'est plus affiché ensuite.

> Le `projectKey` doit être **identique** à celui de
> [`../../sonar-project.properties`](../../sonar-project.properties).

---

## 2. Configurer les secrets GitHub

Dépôt GitHub → **Settings → Secrets and variables → Actions → New repository
secret**.

| Secret | Valeur | Origine |
|---|---|---|
| `SONAR_TOKEN` | token généré à l'étape 1 | SonarQube |
| `SONAR_HOST_URL` | `http://100.105.124.41:9000` (sans `/` final) | IP Tailscale de la VM |
| `TS_OAUTH_CLIENT_ID` | Client ID OAuth | doc 02 §5 |
| `TS_OAUTH_SECRET` | Client Secret OAuth | doc 02 §5 |

> Aucun secret n'est écrit dans le dépôt. Ils sont injectés dans le job
> uniquement.

> **Coller proprement.** Dans le champ *Value*, ne collez que la valeur :
> pas d'espace avant/après, pas de guillemets, et pas de `Entrée` final.
> Un blanc parasite dans `SONAR_TOKEN` ou `SONAR_HOST_URL` fait échouer le
> scan avec `invalid header value` (voir §6).

> **Écran GitHub Actions de SonarQube.** SonarQube ne propose que
> `SONAR_TOKEN` et `SONAR_HOST_URL` ; c'est normal, il ignore l'existence de
> Tailscale. Les secrets `TS_OAUTH_CLIENT_ID` et `TS_OAUTH_SECRET` (doc 02 §5)
> restent **indispensables** : sans eux, le runner ne rejoint pas le tailnet
> et ne peut pas joindre `http://100.105.124.41:9000`.
>
> Le bouton *Generate a token* de cet écran **remplace** l'étape 4 du §1 : il
> crée le même type de token, il n'y a pas à le générer deux fois.

> **Écran « Create Workflow YAML File ».** SonarQube demande *What option
> best describes your project?* : choisir **Other** (Go, PHP, …). Le projet
> n'est ni Maven, ni Gradle, ni JS/TS, ni .NET, ni Python, ni Rust : c'est de
> l'IaC (Bicep compilé en ARM) analysé par le SonarScanner. Ce choix ne sert
> qu'à générer un extrait YAML générique, il ne modifie pas le projet.
>
> **Ne pas remplacer** `.github/workflows/ap2-SonarQube.yml` par l'extrait
> proposé. Le workflow du dépôt contient déjà les étapes que SonarQube ne
> connaît pas (compilation Bicep → ARM, connexion Tailscale, `fetch-depth: 0`).
> L'extrait n'est qu'une aide : ici tout le nécessaire est déjà en place.

---

## 3. Emplacement des fichiers

| Fichier | Emplacement attendu | Rôle |
|---|---|---|
| `ap2-SonarQube.yml` | `.github/workflows/` **à la racine** | workflow exécuté par GitHub |
| `sonar-project.properties` | **racine** du dépôt | configuration du scanner |
| `docker-compose.yml` | sur la VM Debian (`~/sonarqube/`) | stack SonarQube |

> GitHub Actions ne lit **que** `.github/workflows/` à la **racine**. Un
> workflow placé dans `AP_1/.github/workflows/` ou
> `AP_2/.github/workflows/` ne sera jamais exécuté.

---

## 4. Le workflow expliqué

Fichier : [`../../.github/workflows/ap2-SonarQube.yml`](../../.github/workflows/ap2-SonarQube.yml)

### 4.1. Déclencheurs

```yaml
on:
  push:
    branches: [ main ]
  pull_request:
    types: [opened, synchronize, reopened]
  workflow_dispatch:
```

- `push` sur `main` : analyse après fusion ;
- `pull_request` : analyse avant fusion, pour bloquer une régression ;
- `workflow_dispatch` : lancement manuel depuis l'interface GitHub.

### 4.2. Étapes

| Étape | Rôle |
|---|---|
| `actions/checkout@v4` (`fetch-depth: 0`) | historique complet, nécessaire au *new code* |
| `tailscale/github-action@v4` | nœud éphémère `tag:ci`, tunnel WireGuard |
| Installation du CLI Bicep | télécharge le binaire officiel |
| Compilation Bicep → ARM | produit `build/arm/main.json` |
| `SonarSource/sonarqube-scan-action@v8` | envoie l'analyse et attend la Quality Gate |

### 4.3. Pourquoi compiler le Bicep ?

SonarQube Community Build analyse nativement l'**Azure Resource Manager
(ARM JSON)**, mais **pas** le Bicep source (aucune édition ne le fait
directement). Le workflow compile donc `AP_1/bicep/main.bicep` en ARM avant
l'analyse. Sans cette étape, SonarQube n'analyserait aucun template
d'infrastructure.

### 4.4. Quality Gate bloquante

`sonar-project.properties` contient :

```properties
sonar.qualitygate.wait=true
```

Le job attend le verdict et **échoue** si la Quality Gate n'est pas respectée.
C'est ce qui transforme l'analyse en contrôle bloquant.

---

## 5. Lancer et lire le résultat

1. GitHub → onglet **Actions** → **AP_2 - Analyse SonarQube (IaC)** →
   **Run workflow**.
2. Suivre les 5 étapes :

| Étape | Résultat attendu |
|---|---|
| Récupération du code | OK |
| Connexion au réseau privé Tailscale | OK, nœud `tag:ci` créé |
| Installation du CLI Bicep | version affichée |
| Compilation Bicep → ARM | `build/arm/main.json` créé |
| Analyse SonarQube | scan envoyé, Quality Gate évaluée |

3. Si tout est vert : SonarQube → *Projects* → `redone-ap1-iac` → *Issues* et
   *Quality Gate* sont disponibles.

---

## 6. Dépannage

| Symptôme | Piste |
|---|---|
| Tailscale échoue | secrets OAuth invalides, `tag:ci` absent des ACL |
| `curl` vers `:9000` impossible | conteneurs arrêtés, VM hors tailnet |
| Compilation Bicep en échec | relancer `bicep build AP_1/bicep/main.bicep` en local |
| `401 Unauthorized` | `SONAR_TOKEN` invalide ou expiré |
| `invalid header value` | espace ou retour à la ligne collé avec `SONAR_TOKEN` ou `SONAR_HOST_URL` : réenregistrer le secret sans saut de ligne (voir ci-dessous) |
| `Project not found` | `sonar.projectKey` incohérent avec le projet |
| Quality Gate rouge | ce n'est pas un bug : consulter les *Issues* |

### `Failed to query server version: invalid header value`

Le scanner construit un en-tête HTTP `Authorization` à partir de
`SONAR_TOKEN`. Si la valeur du secret contient un **espace**, un **retour à la
ligne** ou des **guillemets** en trop (copier-coller depuis le terminal ou
depuis l'interface), l'en-tête est refusé. GitHub masque la valeur fautive par
`***` dans le log, d'où le message peu parlant.

Correction :

1. GitHub → *Settings → Secrets and variables → Actions*.
2. Ouvrir `SONAR_TOKEN` puis *Update*, **supprimer** la valeur, et la recoller
   proprement : le token seul (`squ_...`), **sans** espace, retour à la ligne,
   ni guillemets.
3. Faire de même pour `SONAR_HOST_URL` :
   `http://100.105.124.41:9000`, sans slash final ni blanc.
4. Relancer le workflow.

Variante fiable en ligne de commande, qui évite le copier-coller (le secret est
lu sur l'entrée standard, `printf '%s'` n'ajoute **aucun** retour à la ligne,
contrairement à `echo`) :

```bash
read -rsp 'SONAR_TOKEN : ' TOKEN; printf '%s' "$TOKEN" | gh secret set SONAR_TOKEN; unset TOKEN
read -rsp 'SONAR_HOST_URL : ' URL; printf '%s' "$URL" | gh secret set SONAR_HOST_URL; unset URL
```

> Le log de l'erreur peut afficher la valeur masquée suivie d'un saut de ligne,
> par exemple ``invalid header value: "***`` puis une ligne contenant `"` :
> c'est la preuve visuelle du retour à la ligne dans le secret.

Le workflow vérifie désormais ces deux secrets au début du job (étape
*Vérification des secrets SonarQube*) et échoue avec un message explicite si
l'un contient un caractère parasite.

Dépannage Tailscale détaillé : [`02-integration-tailscale.md`](02-integration-tailscale.md) §10.

---

## 7. Checklist finale

- [ ] Projet `redone-ap1-iac` créé dans SonarQube.
- [ ] Token SonarQube généré et stocké dans `SONAR_TOKEN`.
- [ ] `SONAR_HOST_URL` = IP Tailscale de la VM, sans slash final.
- [ ] Client OAuth Tailscale créé, `tag:ci` autorisé dans les ACL.
- [ ] 4 secrets GitHub présents.
- [ ] Écran d'analyse : *GitHub Actions*, puis option *Other* (extrait YAML ignoré).
- [ ] Workflow à la racine `.github/workflows/ap2-SonarQube.yml`.
- [ ] `sonar-project.properties` à la racine.
- [ ] Workflow vert, Quality Gate `Passed`.

Si toutes les cases sont cochées, l'AP_2 est opérationnel et démontrable.
