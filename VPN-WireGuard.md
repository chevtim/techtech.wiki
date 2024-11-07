# Créer le container
1. Sur Proxmox, on ajoute l'image disque dont on a besoin
   Dans le menu de gauche de proxmox, on va dans local, le dossier dans lequel on va enregistrer les modèles
   Aller sur CT Templates -> Templates
   Dans la barre de recherche, chercher wireguard

![image](https://github.com/user-attachments/assets/f874b53b-3641-447d-b37c-5a9aa50ec5b4)

1. Dans le menu pve (ou celui où on veut mettre le contenaire) on ajoute un CT (en haut à droite -> Create CT)
2. On met le nom et le mot de passe qu'on veut (ici, WIREGUARD/WIREGUARD) -> next
3. Pour le modèle, on va choisir le modèle qu'on a téléchargé précédemment -> next

![image](https://github.com/user-attachments/assets/25903de0-6b61-4b70-9e6c-01ef7ffc4ba2)


4. On laisse le disque, CPU et mémoire par défaut -> next
5. Sous network, on va mettre l'adresse IP et la passerelle dont on aura besoin (ici, on a mit 192.168.6.9/24)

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

1. Après avoir fait _enter_, on sera face à un fichier qui aura besoin de deux lignes de plus à la fin:

`lxc.cgroup2.devices.allow: c 10:200 rwm`
` lxc.mount.entry: /dev/net dev/net none bind,create=dir`

Avant:

![sans lignes ajoutées](https://github.com/user-attachments/assets/03a74bbc-a054-49bc-b99a-42ef529d1017)

Après:

![lignes ajoutées](https://github.com/user-attachments/assets/59316754-781b-4dd7-980c-7ec47ecfead3)

1. Deuxième commande:

`chown 100000:100000 /dev/net/tun`

3. Troisième commande:

`ls -l /dev/net/tun`

Qui devra nous donner ceci:

` crw-rw-rw- 1 100000 100000 10, 200 Dec 22 13:26 /dev/net/tun`

# Premiers pas dans le container
1. Allumer le container et aller dans sa console
2. Dans login, mettre _root_ , et mettre le mot de passe qu'on a choisi auparavant
3. Écrire nos informations demandées
4. `ip a` pour voir si tout est correctement configuré

_Réalisé par Yaiza Louzan_