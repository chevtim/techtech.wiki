## Introduction

Lorsque vous gérez un cluster Proxmox, il peut arriver qu'un nœud soit définitivement hors ligne ou qu'il doive être retiré du cluster. Pour cela, Proxmox fournit des commandes permettant de supprimer un nœud et d'ajuster le quorum. Voici les étapes et commandes à utiliser pour retirer un nœud en toute sécurité.

## Étape 1 : Vérifier l'État du Cluster et du Quorum

Avant de retirer un nœud, il est important de vérifier l'état du cluster et de s'assurer que le quorum est maintenu.

### Commande : `pvecm status`

Utilisez la commande suivante pour obtenir des informations sur le quorum et l’état des nœuds dans le cluster.

```
pvecm status
```

```plaintext
Cluster information
-------------------
Name:             CLUSTER-1
Config Version:   5
Transport:        knet
Secure auth:      on

Quorum information
------------------
Date:             Thu Nov  7 08:09:48 2024
Quorum provider:  corosync_votequorum
Nodes:            1
Node ID:          0x00000001
Ring ID:          1.d2
Quorate:          Yes

Votequorum information
----------------------
Expected votes:   1
Highest expected: 1
Total votes:      1
Quorum:           1
Flags:            Quorate

Membership information
----------------------
    Nodeid      Votes Name
0x00000001          1 192.168.6.20 (local)
```

- **Quorum** est atteint (`Quorate: Yes`).
- **Expected votes** représente le nombre de votes nécessaires pour maintenir le quorum.
- **Membership information** liste les nœuds dans le cluster. Le nœud `node2` est celui que nous souhaitons retirer dans cet exemple.

## Ajuster le Quorum en Mode Dégradé

Si vous retirez un nœud d’un cluster à deux nœuds, le quorum pourrait être perdu, ce qui désactivera les actions dans le cluster. Pour éviter cela, vous pouvez forcer le quorum temporairement en mode dégradé sur un seul nœud.

Cette commande permet de configurer le cluster pour qu’il fonctionne avec un quorum d’un seul vote.

```
pvecm expected 1
```

> **Note** : Cette commande doit être utilisée avec prudence car elle force le quorum, ce qui peut conduire à des risques si d’autres nœuds du cluster sont remis en ligne.


## Retirer le Nœud du Cluster

Une fois le quorum forcé, vous pouvez maintenant retirer le nœud.

### Commande : `pvecm delnode`

La commande suivante permet de supprimer un nœud du cluster. Remplacez `node2` par le nom exact du nœud que vous souhaitez retirer.

```
pvecm delnode [nom du noeud]
```

Si le nœud est hors ligne ou ne répond plus, cette commande le retirera du cluster, et il n’apparaîtra plus dans la liste des nœuds (refaites un pvecm status) .