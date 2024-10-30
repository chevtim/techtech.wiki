# Partie théorique
## Configuration de Sécurité Réseau
* Personne ne devrait accéder à l'un de nos réseaux à partir de l'interface WAN. Nos clients doivent pouvoir naviguer sur Internet, ils doivent donc pouvoir accéder à la WAN mais ils ne doivent aller nulle part ailleurs car nous voulons pas que les clients parcourent notre réseau interne. 
* Mes appareils IOT ne doivent en aucun cas pouvoir sortir. Je ne veux pas que ces appareils téléphone au fournisseur. Ils doivent donc être confinés dans leur zone.
* Les personnes dans le LAN interne devraient pouvoir naviguer sur internet et elles devraient pouvoir naviguer dans la zone IOT, par exemple les interfaces WEB de la caméra qui se trouve dans la zone IOT, etc.
> <img src="https://github.com/user-attachments/assets/08694ce8-03ec-45f7-b128-dbb46371c939" alt="Schéma réseau" width="300">
## Paramètres de configuration
En regardant la page de configuration, nous pouvons voir principalement trois paramètres qui peuvent être définis :
* **Input (entrée)**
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
## Applications des règles pour les zones
### Zone WAN
Nous n'avons pas vraiment besoin de changer quoi que ce soit. 
1. Rejeter le trafic entrant.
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
> ![image](https://github.com/user-attachments/assets/9c9e489c-a25a-478c-8cad-9b21076738cc)
4. **Save** et faites **save&apply**
# Exceptions pour le Guest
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
### Guest
1. Cliquez sur **Network**, puis **Interfaces**
2. Ajouter une nouvelle interfaces en appuyant sur **Add new interface**
3. Mettez les informations suivante : 
![image](https://github.com/user-attachments/assets/51e7013a-b5de-4a9d-a2f2-dc8cc8b732bd)
4. Faites **Create interface**
6. Mettez les informations suivantes : 
- IPv4 adress : **192.168.2.1**
- IPv4 netmask : **255.255.255.0**
- Firewall Setting : 
> ![image](https://github.com/user-attachments/assets/076daade-aeaf-4d5b-98b3-5f067ff43dd8)
- Vérifier que le DHCP est activé 
> ![image](https://github.com/user-attachments/assets/53145de2-5652-4367-884f-3c17720b836b)
### IOT
1. Faites les mêmes choses mais mettez lui une adresse **192.168.3.1**
2. Pour finir faites **Save&Apply**
## Ajouter les interfaces Wi-Fi
### Guest
1. Cliquer sur **Network**-> **Wireless**
2. Cliquer Add sur la carte réseau Wifi de 2,4 GHz
3. Sous **ESSID** tapez **WLAN-TECHTECH-GUEST**
4. Sélectionner **GUEST** pour le **Network**
5. Dans l'onglet **MAC-Filter** sélectionner **disable**
6. Faites Save&Apply
### Lan
1. Faites la même chose pour le LAN
2. Nommez le WLAN-TECHTECH-LAM
3. Dans l'onglet **Wireless Security** sélectioner **WPA2-PSK (strong security)**
5. Mettez lui en mot de passe : **Admlocal1**
# Faire les tests
1. Connecter le routeur au wifi du l'école avec une câble RJ45
## Test Guest
2. Depuis un pc vérifier : 
- L'accés à internet
- Son adresse IP -> il doit être en 192.168.2.x
- Faire un ping du WAN 192.168.1.1 -> ils doivent pas communiquer ensemble
## Test LAN
- L'accès à internet
- Faire un ping du WAN -> doivent pouvoir se communiquer entre 
# Faire la migration sur le routeur principale ## Sauvegarde de la configuration du routeur principal
1. Connectez-vous à l'interface web du routeur principal.
2. Allez dans **System **-> ****Backup / Flash Firmware.**
3. Cliquez sur **Generate ****Archive **pour télécharger la configuration actuelle sur votre ordinateur
## Restaurer la sauvegarde sur le routeur de test
1. Connectez-vous à l'interface web du routeur de test.
2. Allez dans **System -> Backup / Flash Firmware**.
3. Cliquez sur Restore Backup ou un bouton similaire, puis sélectionnez le fichier de sauvegarde que vous avez téléchargé depuis le routeur principal.
Suivez les instructions à l'écran pour restaurer la configuration.
## Refaire la configuration des régles firewall
- Quand c'est fait il faut faire des tests pour valider que ça fonctionne
- Si oui, mettre le routeur dans le réseau de techtech -> ne pas oublier d'enlever l'acces point 

Réalisé par Undarmaa





