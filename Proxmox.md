# Informations d'accès
- Mail: timeo.chevalier@divtec.ch
- User: root
- Mot de passe: Admlocal1
- Etiquette: AIF-101304

## Installation Proxmox
1. Mettre l’image ISO de proxmox sur une USB flash
2. Aller dans le boot menu de l'hyperviseur
a. Comme installation de base, F9 (dépend du modèle)
3. Choisir le support d'installation (l’USB précédente)
4. Choisir l'option Install Promox VE (Graphical)
5. Management Network Configuration
a. MAC de l'interface de eno1: 5c:ba:2c:22:b3:a0 (igb)
b. Hostname: proxmoxhyperv.localdomain
c. IP: 192.168.6.20
d. DNS Server: 127.0.0.1
6. Installer


## Comment se connecter à l'hyperviseur?
1. Avec un câble réseau, se connecter à l’aide d’un switch sur l’hyperviseur
2. Changer l’adresse IP pour qu’on soit dans le même réseau que l’hyperviseur
![image](https://github.com/user-attachments/assets/2453c1ad-430c-4ad8-a7ad-73191289c181)
* Par exemple, si l’adresse IP de l’hyperviseur est 192.168.6.20, on peut mettre 192.168.6.21 pour notre ordinateur
3. Dans un navigateur, mettre l’adresse IP de l’hyperviseur dans la barre de recherche. On sera ensuite sur la page web Proxmox
4. Il nous demandera les user et mot de passe donc on pourra mettre root et Admlocal1, dans ce cas. (Les informations qu’on a pu mettre lors de l’installation de l’hyperviseur).

## Créer un serveur
1. Charger l'image ISO
* Dans le menu de droite, aller dans local et "ISO images" puis "upload" pour charger une image ISO
![image](https://github.com/user-attachments/assets/3e237868-7b2f-4adb-a20d-ddd8ad0c68a0)
![image](https://github.com/user-attachments/assets/13c4ca5e-c6d7-45cd-8480-57b1ce443345)


2. Dans la partie du menu à droite, cliquer sur le bouton "Créer une VM"
![image](https://github.com/user-attachments/assets/4275e99a-a898-454e-a5c9-67b1ac4971f0)


3.	Onglet général
* Nom: Ajouter le nom de la vm, par exemple, SRV-DOM
4.	Onglet système d'exploitation
* Choisir l'image ISO chargée précédemment
* Type: Microsoft Windows
5. Onglet système
* Machine: q35
* BIOS: UEFI
6. Onglet disques
7. Onglet processeur
* 4 coeurs (2 pour la BDD)
* Support de processeur: 1 (2 pour la BDD)
8. Onglet mémoire
* 3'000 Mb
9. Onglet réseau
* (Après avoir mis OK, si on n'a pas de Network Device, en haut on clique dans le bouton "Add" et on ajoute un Network Device)

Réalisé par Yaiza, Undarmaa