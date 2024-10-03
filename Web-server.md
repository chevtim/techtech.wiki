IP : 192.168.6.6

! Voir comment installer une VM sur Proxmox

# Installation Debian 12
Choisir vos préférences puis cocher web server:
![image](https://github.com/user-attachments/assets/65433283-45f6-4904-9d6f-cd462f04ab2d)

# Installation Apache
1. Mettre à jour la VM
`sudo apt update`
2. Installer apache
`sudo apt install apache1 -y`
3. Vérifier la bonne installation de apache
`sudo systemctl status apache2`
-> Si il n'a a pas marqué "Running" il faudra redémarrer le service:
- `sudo systemctl start apache2` ou `sudo systemctl restart apache2`
4. Pour tester le fonctionnement
Aller dans une page web et taper "http://localhost". La page suivante devrait apparaître:

![image](https://github.com/user-attachments/assets/776aa3df-9880-4e02-a96f-8733d9e2b818)


_Réalisé par Yaiza Louzan_