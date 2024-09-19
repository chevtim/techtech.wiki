# Installation de la base de données
1. Installer Oracle Database 21x Express Edition for Windows x64 
2. Décompresser le dossier
3. Dans le dossier ouvrez **setup** et commencer l'installation

# Installation du SQL Developer et Datamodeler
1. Dans le dossier décompresser aller sur l'application en question
2. les installations vont commencer 
3. Faites **non** sur la page qui apparait lors de l'installation 
> ![image](https://github.com/user-attachments/assets/b214adc1-5505-4009-894b-2bae1a733df9)

# Connexion de SQL Developer à la base de données
1. Appuyez sur faire une nouvelle connexion
> ![image](https://github.com/user-attachments/assets/7bcbf30a-f96d-45e6-9af2-1ae18bcfc76b)
2. Aller dans ce chemin
> ![image](https://github.com/user-attachments/assets/2c100f3a-8509-46a6-8291-2f10b98d87ad)
3. Ouvrez listener et mettez une adresse ip fixe à votre ordinateur (celui qui se trouve dans le fichier)
4. Faites la connexion 

## Problème de connexion

### Si celui ci affiche Compte verrouillé : 
1. Connectez-vous sur SQL plus en sys as sysdba
2. Tapez la commande suivante  : **ALTER USER system ACCOUNT UNLOCK;**

### Si il affiche que le mot de passe et nom de l'utilisateur est faux : 
1. rester connecter en sys as sysdab
2. Tapez la commande suivante qui permet de changer le mdp : **ALTER USER system IDENTIFIED BY Admlocal1;**
3. Réessayer de faire la connexion

# Connexions de Datamodeler 
1. Aller dans **fichier **
2. Cliquer sur **Importer**
3. Sélectionner sur **Dictionnaire de données**
4. Dans la page qui s'ouvre appuyez sur **Ajouter **







