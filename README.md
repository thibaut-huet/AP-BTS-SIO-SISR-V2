# RedOne - Infrastructure, migration Active Directory vers Azure et sécurisation DevSecOps

**Auteur :** Thibaut HUET
**Contexte :** BTS SIO option SISR - Ateliers Professionnels (AP_1 et AP_2)
**Entreprise (fictive) :** RedOne, PME de type GSB
**Domaine :** `redone.local`

---

## 1. En une phrase

Ce dépôt raconte une même histoire en trois temps : une **infrastructure Active
Directory on-premise** (le socle), sa **migration vers Azure en Infrastructure
as Code** (AP_1), puis la **mise en place d'une chaîne DevSecOps** qui analyse
et sécurise le code de cette migration (AP_2).

```text
Socle on-prem          AP_1                         AP_2
Infrastructure   ->    Migration AD vers Azure  ->  Analyse qualité et sécurité
(Proxmox, AD,          (Bicep, GitHub Actions,      (SonarQube, Tailscale,
 DNS, DHCP, NAS)        Tailscale, réplication)      Quality Gate)
```

---

## 2. Le contexte : l'entreprise RedOne

RedOne est une PME fictive utilisée comme fil rouge des ateliers. Son
infrastructure existante repose sur un hyperviseur **Proxmox VE** et un réseau
local unique, `10.2.41.0/24`.

| Équipement | Rôle | Adresse |
|---|---|---|
| `SRV-AD` (DC1) | Contrôleur de domaine principal, DNS, DHCP, rôles FSMO | `10.2.41.10` |
| `SRV-AD2` (DC2) | Contrôleur de domaine secondaire, DNS (haute disponibilité) | `10.2.41.11` |
| `TRUENAS-01` | Stockage ZFS, partages SMB joints au domaine | `10.2.41.12` |
| `CLIENT01` à `CLIENT03` | Postes Windows joints au domaine | DHCP `10.2.41.19-100` |
| `userdebian` | Poste client Linux de test | DHCP |

Le domaine `redone.local` centralise les identités, les GPO, l'authentification
des postes et l'accès aux partages SMB. Cette base est documentée dans le
dossier [`Infrastructure/`](Infrastructure/).

### Vue d'ensemble du socle

```mermaid
flowchart LR
    subgraph PROXMOX["Proxmox VE - site RedOne - 10.2.41.0/24"]
        SRVAD["SRV-AD (DC1)<br/>AD DS / DNS / DHCP / FSMO<br/>10.2.41.10"]
        SRVAD2["SRV-AD2 (DC2)<br/>AD DS / DNS<br/>10.2.41.11"]
        NAS["TRUENAS-01<br/>ZFS / SMB<br/>10.2.41.12"]
        CLIENTS["CLIENT01-03<br/>userdebian"]
    end

    CLIENTS -->|"Authentification / GPO"| SRVAD
    CLIENTS -->|"Bascule DNS"| SRVAD2
    NAS -->|"Partages SMB"| CLIENTS
    SRVAD <-->|"Réplication AD / DNS"| SRVAD2
```

---

## 3. AP_1 - Migration de l'Active Directory vers Azure

### Objectif

Migrer l'annuaire vers Azure sans convertir brutalement la VM Proxmox, en
respectant une démarche **DevOps / Infrastructure as Code** :

1. décrire l'infrastructure Azure en **Bicep** versionné ;
2. automatiser le déploiement avec **GitHub Actions** (CI/CD, OIDC) ;
3. déployer un **contrôleur de domaine additionnel** `SRV-AD-AZ01` ;
4. le raccorder au site Proxmox via **Tailscale** (WireGuard) ;
5. laisser la **réplication AD native** synchroniser annuaire, DNS, GPO et SYSVOL.

> Point clé : on ne migre pas le disque de la VM. On déploie une VM **neuve** et
> on utilise la réplication AD, pour éviter le risque d'**USN Rollback**.

### Résultat attendu

- DC Azure opérationnel et répliqué (`repadmin`, `dcdiag`) ;
- pipeline capable de rejouer le déploiement ;
- bascule FSMO et rétrogradation de l'ancien DC **documentées mais non
  exécutées** (scénario de fermeture définitive, hors démonstration rejouable).

### Périmètre et contraintes

- abonnement gratuit/étudiant limité à **4 vCPU régionaux** : une seule VM
  Azure (le DC), pas de client Azure déployé ;
- `TRUENAS-01` reste sur Proxmox ; une migration vers Azure Files est proposée
  mais hors périmètre ;
- la cible cloud natif (Entra ID + Intune) est une perspective documentée.

📖 Détail complet : [`AP_1/README.md`](AP_1/README.md)

---

## 4. AP_2 - Sécurisation et analyse qualité du code de l'AP_1

### Objectif

L'AP_2 est un projet **distinct** : il ne déploie aucune ressource Azure. Il
ajoute une chaîne **DevSecOps** qui analyse le code produit par l'AP_1 et bloque
les régressions de qualité ou de sécurité.

### La chaîne mise en place

1. **SonarQube Community** auto-hébergé sur une VM Debian Proxmox
   (Docker Compose + PostgreSQL 16) ;
2. accès **privé via Tailscale**, sans IP publique ;
3. workflow **GitHub Actions** qui compile le Bicep en ARM puis lance le
   **SonarScanner** ;
4. **Quality Gate** bloquante (`sonar.qualitygate.wait=true`).

```mermaid
flowchart LR
    GH["GitHub Actions<br/>runner éphémère tag:ci"]
    SQ["VM Debian - SonarQube<br/>Docker + PostgreSQL 16<br/>via Tailscale"]
    CODE["Code AP_1<br/>Bicep -> ARM"]

    CODE --> GH
    GH -->|"SonarScanner"| SQ
    SQ -->|"Quality Gate"| GH
```

### Résultat attendu

- analyse statique (SAST) à chaque `push` et `pull request` ;
- Quality Gate `Sonar way` respectée ;
- **4 anomalies documentées** (Key Vault et VM), dont l'origine volontaire est
  expliquée : le module Key Vault de l'AP_1 est conservé pour illustrer la
  détection SAST.

📖 Détail complet : [`AP_2/README.md`](AP_2/README.md)

---

## 5. Vue d'ensemble de la cible

```mermaid
flowchart LR
    subgraph PROXMOX["Proxmox VE - site RedOne"]
        SRVAD["SRV-AD (DC1)<br/>10.2.41.10"]
        SRVAD2["SRV-AD2 (DC2)<br/>10.2.41.11"]
        NAS["TRUENAS-01<br/>10.2.41.12"]
        CLIENTS["Clients<br/>CLIENT01-03 / userdebian"]
        SQ["VM Debian SonarQube<br/>10.2.41.4 / Tailscale"]
    end

    subgraph AZURE["Azure - VNet 10.3.0.0/16"]
        DCAZ["SRV-AD-AZ01 (DC3)<br/>10.3.1.4<br/>AD DS / DNS"]
    end

    subgraph GITHUB["GitHub"]
        ACTIONS["GitHub Actions<br/>CI/CD + analyse"]
    end

    SRVAD <-->|"Réplication AD<br/>Kerberos / RPC / LDAP"| DCAZ
    SRVAD ---|"Tailscale"| DCAZ
    ACTIONS -->|"Déploiement Bicep (OIDC)"| AZURE
    ACTIONS -->|"SonarScanner via Tailscale"| SQ
    CLIENTS -->|"Authentification"| SRVAD
    NAS -->|"SMB"| CLIENTS
```

Légende :

- **DC1 / DC2** : contrôleurs de domaine existants sur Proxmox ;
- **DC3** : contrôleur de domaine **additionnel** dans Azure (réplication
  multimaître, pas de bascule brutale) ;
- **Tailscale** : réseau privé overlay WireGuard, utilisé à la fois pour la
  réplication AD et pour joindre SonarQube depuis GitHub Actions.

---

## 6. AP_1 et AP_2 en un tableau

| | **AP_1** | **AP_2** |
|---|---|---|
| **Objet** | migrer l'AD de RedOne vers Azure | auditer et sécuriser le code de l'AP_1 |
| **Livrable** | DC Azure opérationnel et répliqué | SonarQube + pipeline d'analyse bloquant |
| **Moyens** | Bicep, GitHub Actions, OIDC, Tailscale | Docker Compose, SonarQube, PostgreSQL, Tailscale |
| **Réseau** | Tailscale pour joindre le DC on-prem | Tailscale pour joindre SonarQube |
| **Preuve** | `repadmin`, `dcdiag`, pipeline vert | Quality Gate, anomalies documentées |
| **Ne fait pas** | pas de bascule FSMO en démonstration | ne déploie aucune ressource Azure |

---

## 7. Contenu du dépôt

```text
AP-BTS-SIO-SISR-V2/
├── README.md                     # ce document : vue d'ensemble
│
├── Infrastructure/               # socle on-premise RedOne (Proxmox)
│   ├── Active Directory/         # DC1 : AD DS, DNS, DHCP, OU, utilisateurs
│   ├── Active Directory secondaire/  # DC2 : réplica AD, DNS, DHCP
│   ├── TrueNAS/                  # NAS ZFS, SMB joint au domaine
│   ├── debianuser/               # poste client Linux de test
│   └── CLIENT02+03/              # postes clients Windows
│
├── AP_1/                         # migration AD vers Azure
│   ├── README.md
│   ├── bicep/                    # infrastructure as code
│   ├── scripts/                  # scripts PowerShell du DC Azure
│   └── docs/                     # architecture, runbook, compétences...
│
├── AP_2/                         # analyse qualité et sécurité
│   ├── README.md
│   ├── docker/                   # stack SonarQube + PostgreSQL
│   └── docs/                     # 4 volets de mise en œuvre
│
├── .github/workflows/            # pipelines actifs (racine obligatoire)
│   ├── ap1-validate.yml
│   ├── ap1-deploy-infra.yml
│   └── ap2-SonarQube.yml
└── sonar-project.properties      # configuration du SonarScanner
```

> GitHub Actions ne lit que `.github/workflows/` **à la racine**. Les copies
> présentes dans `AP_1/.github/` sont des versions autonomes.

---

## 8. Par où commencer

| Vous voulez... | Lire |
|---|---|
| Comprendre l'infrastructure de départ | [`Infrastructure/`](Infrastructure/) |
| Comprendre la migration vers Azure | [`AP_1/README.md`](AP_1/README.md) |
| Comprendre la chaîne DevSecOps | [`AP_2/README.md`](AP_2/README.md) |
| Voir les choix techniques de l'AP_1 | [`AP_1/docs/architecture.md`](AP_1/docs/architecture.md) |
| Suivre le déploiement pas à pas | [`AP_1/docs/procedure-deploiement.md`](AP_1/docs/procedure-deploiement.md) |
| Voir les compétences BTS SIO couvertes | [`AP_1/docs/competences-bts-sio.md`](AP_1/docs/competences-bts-sio.md) |
| Voir les résultats SonarQube | [`AP_2/docs/04-resultats-sonarqube.md`](AP_2/docs/04-resultats-sonarqube.md) |

---

## 9. Compétences BTS SIO SISR mobilisées

| Domaine | AP_1 | AP_2 |
|---|---|---|
| **Infrastructure** | VNet, NSG, VM, AD DS, DNS, sites AD | VM Debian, Docker, PostgreSQL |
| **Sécurité** | OIDC, secrets, moindre privilège, NSG | SAST, détection de secrets, Quality Gate |
| **Réseau** | Tailscale / WireGuard, flux AD | Tailscale, ACL par tag |
| **Exploitation** | réplication, `repadmin`, `dcdiag`, rollback | logs, conteneurs, sauvegarde des volumes |
| **Mode projet** | Git, Bicep, CI/CD, documentation | Git, CI/CD, rapport d'analyse |

Le détail est dans
[`AP_1/docs/competences-bts-sio.md`](AP_1/docs/competences-bts-sio.md).

---

## 10. Périmètre, limites et avertissement

- **Laboratoire pédagogique** : les mots de passe utilisés dans la maquette ne
  doivent jamais être réutilisés en production.
- **Aucun secret réel** n'est versionné : les paramètres sensibles sont marqués
  `@secure()` et injectés par GitHub Secrets.
- **Un seul DC dans Azure** : ce n'est pas une haute disponibilité cloud
  complète (le second DC est hors quota).
- **Bascule FSMO et rétrogradation** : documentées et scriptées, mais **non
  exécutées** dans la démonstration rejouable.
- **SonarQube** : instance unique de laboratoire, sans haute disponibilité ni
  sauvegarde automatique.
- **Tailscale** : choix pragmatique pour l'atelier ; en entreprise, un VPN
  IPsec ou ExpressRoute serait privilégié pour un réseau hybride permanent.

---

*Projet réalisé dans le cadre du BTS SIO option SISR - Ateliers Professionnels.*
