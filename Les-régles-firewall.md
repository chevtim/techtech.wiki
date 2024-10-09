# Partie théorique
## Configuration de Sécurité Réseau
* Personne ne devrait accéder à l'un de nos réseaux à partir de l'interface WAN. Nos clients doivent pouvoir naviguer sur Internet, ils doivent donc pouvoir accéder à la WAN mais ils ne doivent aller nulle part ailleurs car nous voulons pas que les clients parcourent notre réseau interne. 
* Mes appareils IOT ne doivent en aucun cas pouvoir sortir. Je ne veux pas que ces appareils téléphone au fournisseur. Ils doivent donc être confinés dans leur zone.
* Les personnes dans le LAN interne devraient pouvoir naviguer sur internet et elles devraient pouvoir naviguer dasn la zone IOT, par exemple les interfaces WEB de la caméra qui se trouve dans la zone IOT, etc.
> <img src="https://github.com/user-attachments/assets/08694ce8-03ec-45f7-b128-dbb46371c939" alt="Schéma réseau" width="300">
## Paramètres de configuration
En regardant la page de configuration, nous pouvons voir principalement trois paramètres qui peuvent être définis :
* **Input (entrée
* **Output (sortie)**
* **Forward (avant)**
### Options disponibles pour chaque paramètre :
* **Accept (accepter)**
* **Drop (abandonner)**
* **Reject (rejeter)**

# Pratique

## Configurer OpenWrt comme pare-feu pour notre réseau domestique et le wifi pour les invités

1. Logez vous sur l'interface web par défaut c'est l'adresse **192.168.1.1**
2. Allez sous **Network** -> **Firewall**. 
> Comment vous pouvez le voir, il existe déjà deux zones de pare-feu prédéfinies, à savoir LAN qui est  réseau interne et WAN qui est essentiellement Internet.
> <img src="https://github.com/user-attachments/assets/b855f54f-7735-4ae6-adaa-850cc3eb54d8" alt="Schéma réseau" width="500">
3. Créer deux autres zones en cliquant sur **ADD**
4. Appeler le premier **GuestZone** et cliquer sur **Save**
5. Faites la même chose pour **IOTzones**
## Applications des règées pour les zones
### Zone WAN
Nous n'avons pas vraimenr besoin de changer quoi que ce soit. Nous voulons rejeter le trafic entrant.
### Zone LAN
Les trois valeurs sont définies pour accepter. Il n'y qu'une chose à savoir en ce qui concerne les paramètres de transfert.
1. cliquer sur **Edit**
2. Ouvrez la liste déroulante de **Allow forward to destination zones** 
3. Cochez la case IOT et sauvegarder les modifications
### Zone Guest
Nous voulons pas que nos invités ouvrent la page Web de la configuration du routeur ou essaient de ssh dans le routeur.
1. Cliquer sur **Edit **
2. mettez **reject** à l'**Input**
3. Sous **Allow forward to destination zones** cochez wan et wan6
4. **Save** et faites **save&apply**
### Exceptions pour le Guest
Comme nous refusons l'accès au routeur lui-même, un client du réseau invité est bloqué de deux services essentiels: 
* DNS
*DHCP : l'adresse doit etre fourni de manoère transparente par le seveur DHCP sur le routeur.
Donc, pour DNS et DHCP, nous devons définir deux règles d'exception
1. Allez dans l'onglet **traffic rules**
2. Ajouter une nouvelle règle (**Add**)
3. Appeler le **Guest DCHP et DNS**
4. Sélectionner **GuestZone** pour la ligne **Source zone**
5. Sélectionner **Device (input)** pour **Destination zone**
6. Taper 53 6 68 pour la **Destination port**
7. Enregistre et fait **Save&apply**
## Comment route des adresses IP privés sur internet ?
Nous disons simplement au routeur de masquer tout ce qui sort sur Internet avec l'adresse IP publique de son interface WAN. Il peut être fait de deux façons.
1. Dans **General Settings ** cochez toutes les cases **Masquerading**
2. **Save&Apply**
## Ajouter les interfaces
1. Cliquez sur **Network**, puis **Interfaces**





