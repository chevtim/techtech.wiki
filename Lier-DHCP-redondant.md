

---

### Introduction :

J'ai mis en place une redondance pour le serveur **DHCP** afin que, si le serveur principal cesse de fonctionner, un second serveur prenne automatiquement le relais.

---

# Installation :

1. **Installer le rôle DHCP** sur le serveur secondaire (redondant).
2. **Autoriser le serveur DHCP redondant** à se lier au domaine Active Directory.
3. **Sur le serveur DHCP principal**, accédez à l'étendue DHCP et configurez le failover.
   
   ![image](https://github.com/user-attachments/assets/529faac8-8802-4492-a277-cf8f4d5aebdd)

4. Sélectionnez le **serveur redondant** pour établir la redondance.
5. Choisissez l'option **Load Balance** (répartition de charge) : cela permet aux deux serveurs DHCP de distribuer des adresses IP simultanément.
6. **Définissez un mot de passe** pour sécuriser la connexion de la liaison de basculement (failover).
7. **Autorisez le nouveau serveur DHCP** dans Active Directory.

---

Cette version corrige certaines fautes et clarifie les étapes. Tout semble en ordre pour la configuration du failover DHCP.