# Installation de la base de données
1. Installer **Oracle Database 21x Express Edition for Windows x64 **.
2. Décompresser le dossier-
3. Dans le dossier, ouvrez **setup** et commencer l'installation.

# Installation du SQL Developer et Datamodeler
1. Dans le dossier décompressé, aller sur l'application correspondant.
2. L'installation va commencer.
3. Cliquez sur**Non**sur la page qui apparaît lors de l'installation 
> ![image](https://github.com/user-attachments/assets/b214adc1-5505-4009-894b-2bae1a733df9)

# Connexion de SQL Developer à la base de données
1. Appuyez sur faire une **Nouvelle connexion**.
> ![image](https://github.com/user-attachments/assets/7bcbf30a-f96d-45e6-9af2-1ae18bcfc76b)
2. Aller dans ce chemin.
> ![image](https://github.com/user-attachments/assets/2c100f3a-8509-46a6-8291-2f10b98d87ad)
3. Ouvrez **listener** et attribuez une adresse IP fixe à votre ordinateur (celui qui se trouve dans le fichier).
4. Faites la connexion avec les informations suivante : 
> ![image](https://github.com/user-attachments/assets/7b9e210b-ee08-4759-946e-16d547a3eb10)

## Problèmes de connexion

### Si celui ci affiche Compte verrouillé : 
1. Connectez-vous sur SQL*Plus avec sys as sysdba.
2. Tapez la commande suivante :
**ALTER USER system ACCOUNT UNLOCK;**

### Si il affiche que le mot de passe et nom de l'utilisateur est faux : 
1. Restez connecté avec sys as sysdba.
2. Tapez la commande suivante pour changer le mot de passe :
**ALTER USER system IDENTIFIED BY Admlocal1;**
3. Réessayez de vous connecter.

# Connexions de Datamodeler 
1. Allez dans Fichier.
2. Cliquez sur Importer.
3. Sélectionnez Dictionnaire de données.
4. Dans la page qui s'ouvre, cliquez sur Ajouter.
5. Effectuez la connexion avec les mêmes informations que pour SQL Developer.
6. Cliquez sur Suivant.
7. Sélectionnez sys et cliquez sur Suivant.
8. Sélectionnez tous les objets.
9. Cliquez sur Terminer pour finaliser la connexion.

# Peuplement de la Base de données
1. Aller dans le SQL PLus 
2. Connectez-vous en sys/Admlocal1@192.168.6.40/XEPDB1 as sysdba
3. Créer d'abord un utilisateur techtech pour mettre tout dedans
* CREATE USER techtech IDENTIFIED BY techtech;
* GRANT CONNECT, RESOURCE TO techtech;
* ALTER USER techtech QUOTA UNLIMITED ON users;




2. Peuplé avec le script qui se trouve dans le dossier partagée





Réalisé par Undarmaa



