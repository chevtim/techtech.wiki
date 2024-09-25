Note : On va l'ajouter par ligne de commande

Pour commencer, dans l’application Linux « Network Connections » on va entrer dans Wired Connection 1 et dans l’onglet IPv4 setting on pourra changer l’IP de cette machine pour être dans le même réseau que le serveur AD.

![image](https://github.com/user-attachments/assets/83433cfe-c288-44a9-95b9-bb83f58397b8)

1. Dans le CMD, on va commencer par mettre à jour de la machine
`sudo apt update && apt upgrade –y`
2. Une fois les mises à jour effectuées, on peut installer les paquets nécessaires à la jonction au domaine

`sudo apt install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit –y`
* Si cette commande donne quelque chose comme ceci :
![image](https://github.com/user-attachments/assets/62d5bfe1-b4ac-4617-aeaa-003f0e5690f2)
Ça voudra dire qu’il y a déjà quelque chose qui tourne. On va noter le numéro qui apparaît, dans ce cas 3304, et on va lancer la commande suivante :

`sudo kill -9 *numéro*`
	Et relancez la commande précédente.


1. On va tout de suite s’assurer que le domaine est bien joignable par le client Ubuntu avec la commande suivante
`realm discover TECHTECH.LOCALDOMAIN`
* Qui devra donner quelque chose comme ceci (_techtech.localdomain_ devrait être le nom de votre domaine) : 
![image](https://github.com/user-attachments/assets/f6a371f3-ec58-4598-8420-4a87889938ef)

4. On peut alors rejoindre directement le domaine à l’aide du compte administrateur avec la commande
`realm join --user=Administrateur TECHTECH.LOCALDOMAIN`
* Vous serez invité à saisir le **mot de passe de l’administrateur du domaine**
5. A ce stade, mon client Ubuntu a bien rejoint mon domaine et apparaît **dans la console Utilisateurs et Ordinateurs Active Directory** de mon serveur Windows
![image](https://github.com/user-attachments/assets/703e1a14-91d5-4d15-a626-e3ae4b19fd14)

6. On va quand même vérifier qu’on a bien accès à la base de données qui contient les utilisateurs, tout simplement en testant l’existence d’un utilisateur.

* Par exemple, sur mon AD j’ai un utilisateur qui se log comme « tchat ». On va donc essayer de se connecter à ce compte comme ceci :
`id tchat@TECHTECH.LOCALDOMAIN`
* Si tout s’est bien passé, on devrait avoir les informations sur ce compte :
![image](https://github.com/user-attachments/assets/9007ae5d-7097-4584-916d-a55494f8073f)

7. Nous allons modifier une petite configuration pour permettre la création automatique du répertoire home de l’utilisateur. Pour cela, éditez le fichier common-session 
`sudo nano /etc/pam.d/common-session`
* A la fin du fichier, ajoutez la ligne suivante :
`session optional pam_mkhomedir.so skel=/etc/skel umask=077`
8. Ensuite on va tenter une première connexion sur la machine Ubuntu avec le compte de Tigrou Chat, mais en ligne de commandes. Pour cela, saisissez la commande :
`su – tchat@TECHTECH.LOCALDOMAIN`
* Pour se déconnecter, taper « exit »
9. Pour se connecter en mode graphique, ce sera la même chose mais depuis le démarrage de la machine.
* Après redémarrage ou logout, cliquez sur « Absent de la liste ? » et saisissez le nom de connexion de l’utilisateur suivi de « @nom-domaine » pour ouvrir sa session
![image](https://github.com/user-attachments/assets/8ed19c1e-cc37-47b9-b14c-02589822b7a5)

**Voilà, notre utilisateur de domaine dispose maintenant de sa propre session sur un poste client Ubuntu**

Réalisé par Yaiza