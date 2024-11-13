# Créer le container
1. Sur Proxmox, on ajoute l'image disque dont on a besoin
   Dans le menu de gauche de proxmox, on va dans local, le dossier dans lequel on va enregistrer les modèles
   Aller sur CT Templates -> Templates
   Dans la barre de recherche, chercher ubuntu 22

![image](https://github.com/user-attachments/assets/da5605c0-99d4-46e7-97a4-d3cbe4e6f682)

1. Dans le menu pve (ou celui où on veut mettre le contenaire) on ajoute un CT (en haut à droite -> Create CT)
2. On met le nom et le mot de passe qu'on veut (ici, WIREGUARD/WIREGUARD) -> next
3. Pour le modèle, on va choisir le modèle qu'on a téléchargé précédemment -> next

![image](https://github.com/user-attachments/assets/a15101f2-3a5f-46ff-81bc-218b6ac3fdc9)


4. On laisse le disque, CPU et mémoire par défaut -> next
5. Sous network, on va mettre l'adresse IP et la passerelle dont on aura besoin (ici, on a mit 192.168.6.9/24 pour l'IPv4 et 192.168.6.1 pour la passerelle)

6. On laisse le DNS par défaut -> next
7. Vérifier les informations -> Finish
8. On attend que la fenêtre affiche "TASK OK" et on ferme
   
 Fini!


# Network Configuration
1. Sous notre PVE (ici appelé "proxmoxhyperv"), à droite, on pourra voir une option "Shell" qui nous ramènera à sa console.
2. La première commande qu'on va pouvoir mettre dans la console sera :
   
    `nano /etc/pve/lxc/123.conf`

    **Attention**, remplacer _123_ par le numéro de votre container

![image](https://github.com/user-attachments/assets/a6383b6b-a81a-492e-a0af-d00a56032742)

2. Après avoir fait _enter_, on sera face à un fichier qui aura besoin de deux lignes de plus à la fin:

`lxc.cgroup2.devices.allow: c 10:200 rwm`
`lxc.mount.entry: /dev/net dev/net none bind,create=dir`

Avant:

![sans lignes ajoutées](https://github.com/user-attachments/assets/03a74bbc-a054-49bc-b99a-42ef529d1017)

Après:

![lignes ajoutées](https://github.com/user-attachments/assets/59316754-781b-4dd7-980c-7ec47ecfead3)

3. Deuxième commande:

`chown 100000:100000 /dev/net/tun`

4. Troisième commande:

`ls -l /dev/net/tun`

Qui devra nous donner ceci:

` crw-rw-rw- 1 100000 100000 10, 200 Dec 22 13:26 /dev/net/tun`

# Premiers pas dans le container
1. Allumer le container et aller dans sa console
2. Dans login, mettre _root_ , et mettre le mot de passe qu'on a choisi auparavant
3. `ip a` pour voir si tout est correctement configuré
4. Mettre `apt update && upgrade -y` pour tout mettre à jour
   ou séparément: `apt update` et `apt upgrade -y`
5. Installer wireguard avec
   
    `wget https://git.io/wireguard -O wireguard-install.sh && bash wireguard-install.sh`

6. Si l'adresse publique est la bonne, faire _enter_. Sinon, mettre la bonne ou mettre l'adresse IP pour être en local pour l'instant.
7. Faire _enter_ pour le port par défaut (51820)
8. Nommer le client (ici, WIREGUARD)
9. Sélectionner un DNS (ici, current system resolvers) -> y
10. Choisir si on veut les mises à jour automatiques ou non -> y
11. Presser n'importe quelle touche
    Ici, on aura un QR Code. Scannez-le avec l'application WireGuard pour pouvoir accéder au VPN (en étant connecté au WiFi de l'entreprise)

![image](https://github.com/user-attachments/assets/56c8a825-fc43-4443-8608-f753e43dab13)


12. Configurer wireguard 
    1.  Mettre la commande `sudo apt install wireguard`    

# Liens utiles
- Tutoriel youtube: https://www.youtube.com/watch?v=i0YjvtZ4nMI
- Page GitHub de l'installation: https://github.com/Nyr/wireguard-install
- Proxmox OpenVPN: https://pve.proxmox.com/wiki/OpenVPN_in_LXC
- Wineguard officiel: https://www.wireguard.com/install/

_Réalisé par Yaiza Louzan_