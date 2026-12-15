# Redéployer et rejouer la démonstration - AP_1

Ce document est le **mode opératoire de relance**. Il complète
[`procedure-deploiement.md`](procedure-deploiement.md), qui reste la référence
pour la **mise en place initiale** (OIDC, sites AD, premier déploiement).

Il couvre, dans cet ordre :

1. **redéployer** le DC Azure (deux phases, clé Tailscale, IP à fixer à la main) ;
2. **nettoyer** ce qui reste hors d'Azure (resource group, device Tailscale,
   métadonnées AD, DNS) pour repartir de zéro.

> Le déploiement est présenté en premier parce que c'est ce qu'on fait le plus
> souvent. Pour un **reset complet**, l'ordre d'exécution reste : nettoyage
> d'abord, redéploiement ensuite — la checklist finale (§10) donne cet ordre.

> Règle d'or : un rejeu de démonstration **ne touche pas** à `SRV-AD`
> (Proxmox), ne le rétrograde pas et ne transfère pas les FSMO.
> Seul le DC Azure est jetable.

---

## 1. Pourquoi le déploiement se fait en deux phases

Le pipeline GitHub **AP_1 - Deploy Azure AD Infrastructure** enchaîne :
`01-Tailscale` → `02-JoinDomain` → `03-PromoteDC`.

La contrainte vient de **Tailscale** : l'IP `100.64.0.4` est une **convention du
projet**, pas une valeur attribuée par l'automatisation. Tailscale donne au
nouveau device une IP aléatoire dans `100.64.0.0/10`, et on ne peut la fixer
qu'**après** que le device a rejoint le tailnet.

D'où deux runs :

| Run | `promoteDc` | Ce qui se passe | Ce qu'on fait ensuite |
|---|---|---|---|
| **Run 1** | `false` | VM créée, Tailscale installé, jonction au domaine | Fixer `100.64.0.4` dans la console Tailscale, vérifier la jonction |
| **Run 2** | `true` | Promotion en DC secondaire + redémarrage | Valider (`04-validate-replication.ps1`) |

La jonction et la promotion **ne dépendent pas** de `100.64.0.4` : elles passent
par `SRV-AD` (`100.64.0.10`). En revanche, le RDP du runbook et la règle NRPT de
`04-validate-replication.ps1` (qui bascule vers `100.64.0.4`) en dépendent.

> Une IP différente n'empêche donc pas le Run 1 de réussir. Elle devient
> gênante pour la suite : sans elle, RDP sur `100.64.0.4` et validation ne
> fonctionnent pas.

---

## 2. Ce qui est jetable et ce qui est permanent

| Élément | Emplacement | À chaque relance |
|---|---|---|
| Resource group `rg-redone-adds-lab` + VM + disques + NSG | Azure | **Supprimer** |
| Device Tailscale `SRV-AD-AZ01` | Tailscale | **Supprimer** puis réaffecter `100.64.0.4` |
| Compte ordinateur / métadonnées DC / DNS `SRV-AD-AZ01` | AD `redone.local` | **Nettoyer** (script `07`) |
| Clé d'authentification Tailscale | Tailscale + secret GitHub | **Garder** si `Reusable` et non expirée, sinon régénérer |
| App registration + service principal + fédération OIDC | Entra ID | **Garder** |
| Rôle `Contributor` sur l'abonnement | Entra ID | **Garder** |
| Device Tailscale `SRV-AD` (`100.64.0.10`), route `10.2.41.0/24` | Tailscale + Proxmox | **Garder** (vérifier que la route reste approuvée) |
| Site AD `Site-Azure`, sous-réseaux | AD Proxmox | **Garder** |
| `SRV-AD` et son état système | Proxmox | **Garder** |

---

## 3. Redéployer : vue d'ensemble

- [ ] **1.** Clé Tailscale valide + secret GitHub (§4)
- [ ] **2.** **Run 1** : `action=deploy`, `promoteDc=false`, `joinDomain=true` (§5)
- [ ] **3.** Affecter `100.64.0.4` au device et vérifier la jonction (§6)
- [ ] **4.** **Run 2** : `action=deploy`, `promoteDc=true`, `joinDomain=true` (§7)
- [ ] **5.** Valider (`04-validate-replication.ps1`) et archiver le rapport (§8)

Durée totale indicative : 20 à 35 minutes.

Si tu repars d'un état sale (ancien RG, ancien device, objet AD restant), fais
d'abord le nettoyage (§9) — la checklist du reset complet est en §10.

---

## 4. Prérequis : la clé d'authentification Tailscale

### 4.1. Faut-il la régénérer ?

| Situation | Action |
|---|---|
| Clé créée avec **Reusable** et non expirée | **Rien à faire** |
| Clé non `Reusable` (consommée au premier run) | **Régénérer** |
| Clé expirée | **Régénérer** |

Symptôme d'une clé invalide, dans le journal de l'extension `01-Tailscale` :
`invalid key: API key ... not valid`.

### 4.2. Générer une nouvelle clé

Console Tailscale > **Settings** > **Keys** > **Generate auth key** :

- **Pre-approved** : coché (sinon le device reste en attente) ;
- **Reusable** : **obligatoire** pour relancer ;
- **Expiration** : courte (1 jour) ;
- **Tags** : `tag:dc-azure` (nécessaire pour les ACL Tailscale).

Copier la valeur `tskey-auth-...`.

### 4.3. Mettre à jour le secret GitHub

Le workflow utilise `environment: azure-lab`, donc un secret d'**environnement**
prime sur un secret de dépôt.

Dépôt GitHub > **Settings** > **Secrets and variables** > **Actions** :

1. **Environment secrets** : ouvrir l'environnement `azure-lab` ;
2. Mettre à jour `TAILSCALE_AUTH_KEY` (ou le créer) ;
3. Si le secret existe aussi au niveau **Repository secrets**, le mettre à jour
   également pour éviter toute ambiguïté.

Les autres secrets (`VM_ADMIN_PASSWORD`, `DOMAIN_JOIN_PASSWORD`,
`DSRM_PASSWORD`) ne changent pas.

---

## 5. Run 1 : infrastructure + jonction

GitHub > **Actions** > **AP_1 - Deploy Azure AD Infrastructure** >
**Run workflow** (branche `main`) :

| Champ | Valeur |
|---|---|
| `action` | `deploy` |
| `promoteDc` | `false` |
| `joinDomain` | `true` |

Durée : 10 à 20 minutes. Le workflow crée le resource group, déploie la VM,
installe Tailscale, joint le domaine (l'extension redémarre la VM).

> Attention : un **push** sur `main` qui modifie `AP_1/bicep/**` ou
> `AP_1/scripts/**` déclenche automatiquement ce workflow (avec
> `promoteDc=false`). Ce n'est pas un run manuel.

### 5.1. Vérifier les extensions

```bash
az vm extension list -g rg-redone-adds-lab --vm-name SRV-AD-AZ01 -o table
```

Attendu :

| Extension | Statut |
|---|---|
| `01-Tailscale` | `Provisioning succeeded` |
| `02-JoinDomain` | `Provisioning succeeded` |

En cas d'échec, le journal est dans
`C:\WindowsAzure\Logs\CustomScript\01-tailscale.log` sur la VM (accès par le
portail > **Run command**, ou via l'IP Tailscale affichée).

### 5.2. Vérifier côté AD

Sur `SRV-AD` :

```powershell
Get-ADComputer -Filter "Name -eq 'SRV-AD-AZ01'" -Properties LastLogonDate |
    Format-List Name, LastLogonDate
```

La `LastLogonDate` doit être **du jour**.

---

## 6. Fixer l'IP `100.64.0.4` et vérifier la jonction

### 6.1. Affecter l'IP

Console Tailscale > **Machines** > ouvrir `SRV-AD-AZ01` du run en cours >
**Edit** > **IPv4 address** > saisir `100.64.0.4` > **Save**.

Vérifier au passage :

- le device porte le tag `tag:dc-azure` ;
- il est **connected** ;
- les suffixes `-1`, `-2` n'apparaissent plus.

### 6.2. Se connecter et contrôler

RDP sur `100.64.0.4` (ou `mstsc /v:100.64.0.4`), PowerShell admin :

```powershell
tailscale status
tailscale ip -4
tailscale ping 100.64.0.10
nltest /dsgetdc:redone.local
(Get-CimInstance Win32_ComputerSystem).Domain
Resolve-DnsName redone.local
Get-DnsClientNrptRule | Where-Object Namespace -contains '.redone.local'
```

Attendu :

- IP locale `100.64.0.4` ;
- ping OK vers `SRV-AD` ;
- domaine `redone.local` ;
- NRPT `.redone.local` → `100.64.0.10` (avant promotion).

> Si `tailscale ip -4` renvoie une autre adresse que `100.64.0.4`, l'affectation
> n'a pas été prise : rouvrir le device dans la console et réenregistrer.

---

## 7. Run 2 : promotion en DC

GitHub > **Actions** > **Run workflow** :

| Champ | Valeur |
|---|---|
| `action` | `deploy` |
| `promoteDc` | `true` |
| `joinDomain` | `true` |

Le run déploie la ressource `runCommands 03-PromoteDC`, qui installe AD DS et
promeut la VM. **La VM redémarre** : le statut du run peut passer en `failed`,
c'est un comportement connu (voir `troubleshooting.md` §5).

Relancer un run avec `promoteDc=true` sur une VM déjà promue est sans danger :
le script `03` vérifie `DomainRole` et sort proprement.

---

## 8. Valider et archiver

Après redémarrage, RDP sur `100.64.0.4`, puis :

```powershell
.\04-validate-replication.ps1
```

Ce script contrôle les services, la réplication, `dcdiag`, l'heure, et bascule
la règle NRPT vers `100.64.0.4` (le DC Azure devient sa propre référence DNS).

Depuis `SRV-AD` :

```powershell
Get-ADDomainController -Filter * | Format-Table Name, Site, IPv4Address   # 3 DC
repadmin /replsummary                                                     # 0 échec
dcdiag /test:replications /test:advertising /test:dns
```

Archiver `C:\WindowsAzure\Logs\CustomScript\04-replication-report.txt`.

---

## 9. Nettoyer pour repartir de zéro

À faire **avant** un redéploiement si des restes d'un run précédent existent.
Trois nettoyages distincts, dans cet ordre.

### 9.1. Supprimer le resource group

```bash
az group delete --name rg-redone-adds-lab --yes
az group exists --name rg-redone-adds-lab   # doit retourner false
```

Attendre la fin complète : `az group create` échoue si le groupe est encore en
cours de suppression.

> Variante « je veux juste arrêter les coûts » (conserver la VM et son disque) :
> `az vm deallocate -g rg-redone-adds-lab -n SRV-AD-AZ01`.

### 9.2. Supprimer le device Tailscale

Console Tailscale > **Machines** :

1. Supprimer **tous** les devices `SRV-AD-AZ01`, `SRV-AD-AZ01-1`,
   `SRV-AD-AZ01-2`… d'un run précédent. Un device encore présent force le
   nouveau à prendre un suffixe.
2. **Ne pas toucher** au device `SRV-AD` (DC on-prem, `100.64.0.10`).
3. Vérifier que la route `10.2.41.0/24` annoncée par `SRV-AD` est toujours
   **approuvée** (`SRV-AD` > **Subnet routes**). Une recréation de device ou un
   changement de clé peut faire perdre l'approbation.

> L'IP `100.64.0.4` n'est jamais attribuée automatiquement et une IP ne peut pas
> être portée par deux devices : d'où la suppression préalable.

### 9.3. Nettoyer AD et DNS

Depuis `SRV-AD`, script `07-cleanup-azure-dc.ps1`. Il traite les deux cas :

- **cas A** : la VM n'a jamais été promue → suppression du compte ordinateur ;
- **cas B** : la VM a été promue → suppression des métadonnées DC
  (`NTDS Settings`, objet serveur, CNAME GUID), puis du compte ordinateur.

```powershell
# Simulation (aucune modification)
.\07-cleanup-azure-dc.ps1 -WhatIf

# Nettoyage réel (comportement par défaut)
.\07-cleanup-azure-dc.ps1

# Si Tailscale a suffixé le nom
.\07-cleanup-azure-dc.ps1 -ComputerName 'SRV-AD-AZ01-1'
```

Le script refuse de continuer si la machine répond encore sur le réseau
(port LDAP 389) ou détient des rôles FSMO : elle est alors encore en service,
il faut la rétrograder d'abord (`Uninstall-ADDSDomainController`).

Journal : `C:\WindowsAzure\Logs\CustomScript\07-cleanup-azure-dc.log`.

**Vérification :**

```powershell
Get-ADDomainController -Filter * | Format-Table Name, Site, IPv4Address
repadmin /replsummary
```

Attendu : `SRV-AD-AZ01` absent et **aucune erreur 58**
(`..._msdcs.redone.local`). Si la suppression n'a pas encore répliqué :

```powershell
repadmin /syncall /AdeP
```

**Si des objets résistent**, contrôler puis supprimer dans cet ordre :

```powershell
$sites = "CN=Sites,CN=Configuration,DC=redone,DC=local"
Get-ADObject -Filter "Name -eq 'SRV-AD-AZ01'" -SearchBase $sites -SearchScope Subtree `
    -Properties * | Format-List Name, DistinguishedName, objectClass

Remove-ADObject -Identity "CN=NTDS Settings,CN=SRV-AD-AZ01,CN=Servers,CN=Default-First-Site-Name,$sites" `
    -Recursive -Confirm:$false

Remove-ADObject -Identity "CN=SRV-AD-AZ01,CN=Servers,CN=Default-First-Site-Name,$sites" `
    -Recursive -Confirm:$false
```

Méthode Microsoft : `ntdsutil` > `metadata cleanup` > `select operation target`
> `list sites` > `select site <n>` > `list servers in site` >
`select server <n>` > `quit` > `remove selected server`.

---

## 10. Reset complet : checklist ordonnée

- [ ] **1.** Supprimer le resource group Azure (§9.1) et attendre la fin
- [ ] **2.** Supprimer le device Tailscale `SRV-AD-AZ01` et les suffixes (§9.2)
- [ ] **3.** Nettoyer AD + DNS sur `SRV-AD` (§9.3)
- [ ] **4.** Clé Tailscale : garder ou régénérer + secret GitHub (§4)
- [ ] **5.** **Run 1** : `action=deploy`, `promoteDc=false`, `joinDomain=true` (§5)
- [ ] **6.** Affecter `100.64.0.4` au nouveau device, vérifier la jonction (§6)
- [ ] **7.** **Run 2** : `action=deploy`, `promoteDc=true`, `joinDomain=true` (§7)
- [ ] **8.** Valider et archiver (§8)

---

## 11. Relances partielles (sans reset complet)

| Besoin | Procédure |
|---|---|
| Relancer seulement le pipeline après un échec Azure | Corriger la cause, relancer **Run 1** ; aucun nettoyage AD si la jonction a réussi |
| La jonction a échoué (compte déjà existant, DNS) | Nettoyer AD/DNS (§9.3), puis **Run 1** |
| La promotion a échoué | Diagnostiquer (`troubleshooting.md` §5). Si partiellement promue : `Uninstall-ADDSDomainController` sur la VM, nettoyer (§9.3), **Run 1** + **Run 2** |
| Changer juste l'IP Tailscale | Console Tailscale, le pipeline n'a pas à être relancé |
| Arrêter les coûts sans supprimer la VM | `az vm deallocate -g rg-redone-adds-lab -n SRV-AD-AZ01` |
| Rétrograder le DC on-prem (hors démo) | `06-demote-onprem-dc.ps1` (mode vérification par défaut, `-ExecuteDemotion` pour agir) |

---

## 12. Erreurs fréquentes

| Message / symptôme | Cause | Résolution |
|---|---|---|
| `le compte existe déjà` à la jonction | Compte ordinateur ou métadonnées DC non nettoyés | §9.3 |
| `erreur 58 - <GUID>._msdcs.redone.local` dans `repadmin` | CNAME GUID et/ou métadonnées DC résiduels | §9.3, puis `repadmin /syncall /AdeP` |
| `erreur 8213` sur `Remove-ADComputer` | L'objet a un enfant (`serviceConnectionPoint`, `NTDS Settings`) | Nettoyage script `07` (cas B) |
| Device Tailscale en `SRV-AD-AZ01-1` | Ancien device non supprimé | §9.2 |
| `invalid key: API key ... not valid` | Clé non `Reusable` déjà consommée | §4 |
| `AuthorizationFailed` / `No subscriptions found` | Rôle `Contributor` scopé sur le RG supprimé | Vérifier l'attribution scopée sur l'abonnement (§3.4.2 du runbook) |
| `az group create` échoue | Suppression du RG encore en cours | Attendre `az group exists` = `false` |
| `Le nom unique fourni doit appartenir à l'une des partitions` | Script `07` obsolète (DN construit avec le nom DNS) | Utiliser la version du dépôt (`$domain.DistinguishedName`) |
| Jonction OK mais RDP sur `100.64.0.4` impossible | IP statique non affectée | §6 |
| `1 route is advertised but not approved` | Route `10.2.41.0/24` désapprouvée | Approuver la route dans la console Tailscale |
| Run 2 en `failed` après redémarrage | Redémarrage pendant la promotion | Vérifier `Get-Service NTDS` et valider (§8) |

---

## 13. Rappels de sécurité

- Ne jamais lancer `07-cleanup-azure-dc.ps1` sur un DC **encore joignable** :
  rétrograder d'abord.
- Ne jamais supprimer le device Tailscale `SRV-AD` ni sa route approuvée.
- `TAILSCALE_AUTH_KEY`, mots de passe DSRM et domaine : uniquement dans GitHub
  Secrets / Key Vault, jamais dans le dépôt.
- Le nettoyage AD est irréversible : vérifier la cible avec `-WhatIf` avant le
  premier run d'une session.
