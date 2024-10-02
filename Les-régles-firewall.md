# Partie théorique
## Fonctionnement de base
Les firewalls agissent comme des filtres entre différents segments de réseau, en analysant les paquets de données et en décidant de les accepter, de les rejeter ou de les rediriger, selon des critères prédéfinis.
##  Composants d'une règle de Firewall
Chaque règle de firewall comprend plusieurs éléments :
- **Source** : Adresse IP ou plage d’adresses d’où provient le trafic (par exemple, une adresse IP interne ou externe).
- **Destination** : Adresse IP ou plage d’adresses où le trafic est dirigé.
- **Protocole** : Type de protocole (TCP, UDP, ICMP, etc.) utilisé pour la communication.
- **Port** : Port source ou destination du trafic (par exemple, 80 pour HTTP, 443 pour HTTPS).
- **Action** : Que faire du trafic, comme :
  - **Allow** (permettre) : Autorise le passage du trafic.
  - **Deny** (refuser) : Bloque le trafic.
  - **Drop** : Abandonne le paquet sans réponse.
## Types de règles
- Règles entrantes (Inbound) : Gèrent le trafic entrant vers un réseau ou un serveur.
- Règles sortantes (Outbound) : Gèrent le trafic quittant un réseau ou un serveur
## Meilleures pratiques
- **Principe du moindre privilège** : N’autoriser que le trafic nécessaire.
- **Bloquer par défaut** : Refuser tout le trafic par défaut, puis autoriser explicitement ce qui est requis.
- **Surveiller et mettre à jour les règles régulièrement** : Les besoins du réseau évoluent, il est donc important de réévaluer et d’adapter les règles.
# Partie pratique
## Installions de OPNsense
1. Faites une nouvelle VM avec l'image ISO 
- Mémoire MiB: 3040
- Cores: 2
- Sockets: 2
2. Allumer la VM
3. Connectez-vous avec pour **login: root** et **pswd: opnsense**
4. Sélectionnez **2) Set interface IP address** pour changer l'adresse Ip de l'interface
5. Ensuite accéder l'interface web avec l'adresse marqué dans la console
> ![image](https://github.com/user-attachments/assets/7ddf1928-03f8-48a9-b1b7-309e2c0d96cc)
6. 
 

