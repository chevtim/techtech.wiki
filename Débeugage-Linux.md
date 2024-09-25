A chaque fois qu'il y a un problème sur linux, c'est avec cette commande qu'on va commencer:

- `history`
pour voir les anciennes commandes qu'on a pu faire

par exemple, si on a trouvé une commande de services "sssd" on peut regarder ce qu'on peut en faire 
-> `sudo systemctl **3x TAB**`

dans ce cas, j'ai trouvé une commande "status" donc je vais écrire `sudo systemctl status sssd` pour vraiment nous concentrer sur le service en question. Si on veut voir tous les services, on peut écrire `sudo system status`.

Si on ne trouve rien mais qu'en faisant `sudo systemctl` c'est en rouge et il y a marqué "**degraded**"

![image](https://github.com/user-attachments/assets/7c89e63b-002e-41e3-9392-cd6de898249d)


on peut essayer de trouver le service qui ne marche pas en faisant sudo `systemctl --failed`

![image](https://github.com/user-attachments/assets/70990cdd-ea42-488c-8fcc-6120cc2a0c12)


et on peut voir ici que c'est quand même le service sssd qui ne fonctionne pas. On va donc essayer de les redémarrer:
``sudo systemctl *nom du service" restart``

Réalisé par Yaiza