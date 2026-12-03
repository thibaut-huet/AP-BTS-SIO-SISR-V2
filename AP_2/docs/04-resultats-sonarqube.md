# Résultats SonarQube et analyse des anomalies - AP_2

> **Étape 4 du parcours.** La plateforme est installée (doc 01), l'accès privé
> est en place (doc 02) et le pipeline envoie l'analyse (doc 03). Ce document
> présente les résultats obtenus, explique l'origine de chaque anomalie et
> indique si elle devrait être corrigée — **sans modifier le code**.

---

## 1. Objectif et périmètre

Ce rapport documente l'analyse statique du code de l'AP_1 par SonarQube
Community Build (projet `redone-ap1-iac`). Il ne cherche pas à obtenir un
tableau de bord vide : il explique **pourquoi** les anomalies remontées
existent et **ce qu'il faudrait faire** dans un contexte de production.

| Élément | Valeur |
|---|---|
| Projet SonarQube | `redone-ap1-iac` |
| Sources analysées | `AP_1/` + `build/arm/main.json` |
| Règles appliquées | profil par défaut `Sonar way` |
| Politique de filtrage | Quality Gate par défaut de l'instance |
| Décision de correction | **aucune modification du code dans le cadre de l'AP_2** |

> Les anomalies ci-dessous sont **assumées et documentées**. Le module Key Vault
> est volontairement permissif : il sert de cas d'usage concret pour montrer
> que l'analyse SAST détecte de vrais problèmes de configuration Azure.

---

## 2. Synthèse des anomalies

| Règle | Libellé SonarQube | Fichier | Zone concernée | Décision |
|---|---|---|---|---|
| **S6329** | *Public network access to cloud resources should be disabled* | `AP_1/bicep/modules/keyvault.bicep` | `publicNetworkAccess: 'Enabled'` et `defaultAction: 'Allow'` | **Assumé** (démonstration AP_2) |
| **S6383** | *Azure Role-Based Access Control should not be disabled* | `AP_1/bicep/modules/keyvault.bicep` | `enableRbacAuthorization: false` + `accessPolicies` | **Assumé** (simplicité du lab) |
| **S6378** | *Managed Identities should be used for Azure resources that authenticate to other services* | `AP_1/bicep/modules/vm-adds.bicep` | bloc `identity` absent de la VM | **À évaluer** (non requis ici) |
| **S6388** | *Cloud storage encryption should not be disabled* | `AP_1/bicep/modules/vm-adds.bicep` | `osDisk.managedDisk` sans `diskEncryptionSet` | **À documenter** (non bloquant) |

Répartition :

- **2 anomalies sur le Key Vault** : conséquence directe de la configuration
  volontairement permissive du module optionnel.
- **2 anomalies sur la VM** : liées à des choix de simplicité du laboratoire
  (pas d'identité managée, pas de clé de chiffrement gérée par le client).

---

## 3. Détail des anomalies

### 3.1. S6329 — Accès réseau public au Key Vault

**Extrait concerné** (`AP_1/bicep/modules/keyvault.bicep`, lignes 59 à 64) :

```bicep
publicNetworkAccess: 'Enabled'
networkAcls: {
  defaultAction: 'Allow'
  bypass: 'AzureServices'
  ipRules: []
  virtualNetworkRules: []
}
```

**Pourquoi SonarQube la signale.** Le coffre est joignable depuis n'importe
quelle adresse IP, et aucune règle ne restreint les appelants. SonarQube
considère qu'un coffre de secrets ne devrait être accessible que par un réseau
privé (Private Endpoint) ou une liste d'IP/VNet explicite.

**Pourquoi elle est présente ici.** C'est un **choix volontaire de
démonstration** : le module Key Vault n'est pas nécessaire au déploiement de
l'AP_1 et n'existe que pour illustrer la détection SAST de l'AP_2. Une
configuration restrictive n'aurait produit aucune anomalie à montrer.

**Faudrait-il la changer ?** **Oui, en production.** La correction consisterait
à :

- passer `publicNetworkAccess` à `'Disabled'` ;
- créer un **Private Endpoint** dans le VNet et l'associer à la zone DNS
  privée `privatelink.vaultcore.azure.net` ;
- ou, à défaut, passer `defaultAction` à `'Deny'` et renseigner `ipRules` /
  `virtualNetworkRules`.

**Décision retenue :** anomalie **assumée et documentée**, non corrigée dans
l'AP_2 pour conserver l'exemple de détection. En contexte réel, ce serait une
non-conformité à corriger avant mise en production.

---

### 3.2. S6383 — RBAC Azure désactivé sur le Key Vault

**Extrait concerné** (`AP_1/bicep/modules/keyvault.bicep`, lignes 56 et 66 à 77) :

```bicep
enableRbacAuthorization: false
...
accessPolicies: [
  {
    tenantId: tenant().tenantId
    objectId: deployer().objectId
    permissions: {
      secrets: [ 'get' 'list' 'set' 'delete' 'recover' 'backup' 'restore' 'purge' ]
    }
  }
]
```

**Pourquoi SonarQube la signale.** Le coffre utilise les **politiques d'accès
historiques** au lieu du contrôle d'accès basé sur les rôles (Azure RBAC).
SonarQube recommande RBAC pour un modèle d'autorisation centralisé, auditable
et cohérent avec le reste d'Azure.

**Pourquoi elle est présente ici.** La politique d'accès sur
`deployer().objectId` permet au compte de déploiement d'écrire les secrets sans
avoir à créer une attribution de rôle supplémentaire sur le plan de données.
C'est plus simple pour un laboratoire rejoué souvent.

**Faudrait-il la changer ?** **Oui, en production.** Il faudrait :

- passer `enableRbacAuthorization` à `true` ;
- supprimer le bloc `accessPolicies` ;
- attribuer au principal de déploiement le rôle **Key Vault Secrets Officer**
  sur le coffre (et **Key Vault Reader** pour la lecture) ;
- conserver le principe de moindre privilège en limitant la portée au coffre.

**Décision retenue :** anomalie **assumée**, non corrigée. Elle illustre la
différence entre l'ancien modèle « access policies » et le modèle RBAC
moderne.

---

### 3.3. S6378 — Absence d'identité managée sur la VM

**Extrait concerné** (`AP_1/bicep/modules/vm-adds.bicep`, ligne 95) :

```bicep
resource vm 'Microsoft.Compute/virtualMachines@2023-09-01' = {
  name: vmName
  location: location
  tags: tags
  properties: { ... }
  // pas de bloc identity
}
```

**Pourquoi SonarQube la signale.** La règle est déclenchée dès qu'une ressource
capable d'utiliser une identité managée n'en déclare pas. Une identité managée
éviterait de stocker des secrets dans la VM pour s'authentifier auprès d'autres
services Azure (Key Vault, Storage, etc.).

**Pourquoi elle est présente ici.** La VM n'a **pas besoin de s'authentifier
auprès d'un service Azure** dans le scénario actuel :

- les secrets sont injectés par le pipeline via des paramètres `@secure()` ;
- les extensions Azure (`CustomScript`, `JsonADDomainExtension`) reçoivent leurs
  paramètres dans `protectedSettings` ;
- le coffre n'est pas lu par la VM (problème « poule et œuf » documenté dans
  l'AP_1).

L'absence d'identité est donc cohérente avec l'architecture, pas un oubli.

**Faudrait-il la changer ?** **Pas obligatoirement.** Si la VM devait un jour
lire un secret dans le Key Vault ou écrire dans un compte de stockage, il
faudrait ajouter :

```bicep
identity: {
  type: 'SystemAssigned'
}
```

puis attribuer à cette identité le rôle adapté sur la ressource cible.

**Décision retenue :** point **à évaluer** si le périmètre évolue ; aucune
modification dans l'AP_2, car l'ajout d'une identité sans usage réel
n'apporterait pas de sécurité supplémentaire.

---

### 3.4. S6388 — Chiffrement explicite du disque OS absent

**Extrait concerné** (`AP_1/bicep/modules/vm-adds.bicep`, lignes 122 à 130) :

```bicep
osDisk: {
  createOption: 'FromImage'
  osType: 'Windows'
  deleteOption: 'Delete'
  diskSizeGB: osDiskSizeGb
  managedDisk: {
    storageAccountType: 'StandardSSD_LRS'
  }
}
```

**Pourquoi SonarQube la signale.** Aucun `diskEncryptionSet` ni bloc
`encryptionSettings` n'est déclaré. SonarQube en déduit que le disque n'est pas
explicitement chiffré avec une clé maîtrisée par le client.

**Précision importante.** Les disques managés Azure sont **chiffrés au repos
par défaut** (Server-Side Encryption avec des clés gérées par la plateforme).
La règle ne signifie donc pas que les données sont stockées en clair : elle
cible l'absence de **chiffrement explicite avec une clé gérée par le client**
(customer-managed key, CMK) ou de configuration de chiffrement au niveau du
disque.

**Pourquoi elle est présente ici.** Le laboratoire utilise le chiffrement par
défaut d'Azure, sans Key Vault de chiffrement ni Disk Encryption Set. C'est
suffisant pour une VM de démonstration et cela évite une dépendance
supplémentaire.

**Faudrait-il la changer ?** **En production, oui, selon les exigences.** Il
faudrait :

- créer un **Disk Encryption Set** adossé à un Key Vault (avec clé CMK) ;
- référencer ce set dans `managedDisk.diskEncryptionSet.id` ;
- ou activer **Azure Disk Encryption** (BitLocker) via une extension ;
- documenter la rotation des clés.

**Décision retenue :** anomalie **non bloquante** pour le laboratoire,
documentée comme limite connue. Le chiffrement par défaut d'Azure protège le
disque au repos, mais sans contrôle de la clé par le client.

---

## 4. Points conformes relevés

Toutes les analyses ne sont pas négatives. Les choix suivants sont conformes
aux bonnes pratiques et ne déclenchent pas d'anomalie :

- `enablePurgeProtection: true` et `softDeleteRetentionInDays: 7` sur le
  Key Vault ;
- secrets marqués `@secure()` dans les modules Bicep ;
- aucun mot de passe en clair dans le dépôt ;
- authentification du pipeline par **OIDC** (pas de clé JSON Azure) ;
- NSG sans RDP exposé directement sur Internet ;
- accès administratif via **Tailscale** uniquement ;
- compilation Bicep → ARM avant analyse, pour rendre l'IaC réellement
  auditable par SonarQube.

---

## 5. Décision et suivi

| Anomalie | Correction en production | Priorité | Statut dans l'AP_2 |
|---|---|---|---|
| **S6329** accès public Key Vault | Private Endpoint ou `defaultAction: Deny` + règles IP/VNet | Haute | Assumée, non corrigée |
| **S6383** RBAC désactivé | `enableRbacAuthorization: true` + rôle *Key Vault Secrets Officer* | Haute | Assumée, non corrigée |
| **S6378** identité managée absente | `identity: { type: 'SystemAssigned' }` si usage réel | Moyenne | À évaluer |
| **S6388** chiffrement explicite absent | Disk Encryption Set avec CMK ou Azure Disk Encryption | Moyenne | Documentée comme limite |

> **Aucune de ces corrections n'est appliquée dans le dépôt.** L'objectif de
> l'AP_2 est de **détecter et expliquer**, pas de durcir l'AP_1. Les corriger
> supprimerait le cas d'usage pédagogique du module Key Vault.

### 5.1. Retrouver ces anomalies dans SonarQube

1. Ouvrir `http://100.105.124.41:9000` depuis le tailnet.
2. **Projects → `redone-ap1-iac` → Issues**.
3. Filtrer par règle (`S6329`, `S6383`, `S6378`, `S6388`) ou par fichier
   (`keyvault.bicep`, `vm-adds.bicep`).
4. Utiliser **Why is this an issue?** pour afficher l'explication de la règle
   et **How can I fix it?** pour la recommandation officielle.

### 5.2. Perspectives

- Étudier une variante « durcie » du module Key Vault (Private Endpoint, RBAC)
  dans une branche séparée, sans modifier la version de démonstration.
- Ajouter un second projet SonarQube pour comparer les résultats avant/après
  durcissement.
- Étendre l'analyse aux scripts PowerShell via `PSScriptAnalyzer` ou un plugin,
  car SonarQube Community Build ne les analyse pas nativement.

---

## 6. Conclusion

Les quatre anomalies remontées par SonarQube ne sont pas des erreurs de
déploiement : elles sont **cohérentes avec les choix du laboratoire**.

- Le **Key Vault** est volontairement permissif pour fournir un cas concret de
  détection SAST.
- La **VM** n'a pas besoin d'identité managée ni de clé de chiffrement gérée
  par le client dans le scénario actuel.

Le rapport distingue donc clairement ce qui relève de la **démonstration
pédagogique** (S6329, S6383) de ce qui relève d'une **limite assumée** (S6378,
S6388), et indique pour chaque point la correction à appliquer dans un contexte
de production — sans jamais modifier le code de l'AP_1.
