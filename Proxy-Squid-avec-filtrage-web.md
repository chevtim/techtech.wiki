# Installation de Squid
1. Aller dans l'invite de commande et connectez-vous via SSH -> **ssh root@192.168.6.1**
2. Exécutez les commandes suivantes :
- **opkg update**
- **opkg install squid**
3. Ouvrez le fichier de configuration
- vi /etc/squid/squid.conf
## Configurer le Proxy
Ajoutez la ligne suivante pour que Squid écoute sur le port 3128 
- **http_port 3128 intercept**
- **intercept**:  c'est pour activer le proxy transparent
## Configurer le filtrage web
Ajouter une ACL pour bloquer le site crazygame.com 
- **# Bloquer le site crazygame.com**
- **acl crazy_game dstdomain .crazygame.com**
- **http_access deny crazy_game**
## Sauvegarde les modifications
Pour enregistrer et quitter dans vi, appuyez sur Échap, puis tapez :wq et appuyez sur Entrée.
## Redémarrer le service Squid
Après avoir effectué les modifications, redémarrez le service Squid pour appliquer les changements : 
- **/etc/init.d/squid restart**
## Test
Tester l'accès au site : 
- Ouvrez un navigateur et essayez d'accéder à crazygame.com. Vous devriez voir un message d'erreur indiquant que l'accès est interdit.
![image](https://github.com/user-attachments/assets/c4de45aa-96ea-4ebf-8979-63717d1ffc82)

## Mettre en place sur le routeur principal

Réalisé par Undarmaa

