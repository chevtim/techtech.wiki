# Changer l'IP
1. Aller dans le panneau de configuration
2. Réseau et Internet
3. Centre Réseau et partage
4. Modifier les paramètres de la carte
5. Choisir la carte
6. Propriétés
7. Enlever le protocole IPv6 et cliquer 2x sur IPv4
8. Mettre "utiliser l'adresse IP suivante" et mettre une IP fixe par rapport à votre domaine
- Par exemple, notre domaine contient les IP 192.168.6.0 donc on peut mettre une IP 192.168.6.x et que le x ne soit pas déjà pris
- Dans "Masque par défaut" laisser celui qu'il met automatiquement (cliquez dessus et il apparaîtra)
- "Passerelle par défaut" mettre le net id de votre domaine (ici, 192.168.6.1)
9. Cocher "Serveur DNS préféré" mettre l'IP de votre serveur DNS
- Dans ce cas, 192.168.6.2
10. Cocher "Valider les paramètres en quittant" et mettre OK
- Quand une fenêtre "résolution des problèmes apparaîtra, on pourra la quitter)

# Ajouter le PC au domaine
1. Aller les paramètres puis "Système"
2. Tout en bas, aller dans "Informations système"
3. Sous "Spécifications de l'appareil" on pourra voir une option "Domaine ou groupe de travail". Cliquez.
dans "Afficher le nom de votre PC"
4. Aller dans "Modifier..." puis cochez "Domaine" et écrire le nom de votre domaine
5. Si tout va bien, l'ordinateur vous demandera le nom d'utilisateur et mot de passe d'un compte du domaine

![image](https://github.com/user-attachments/assets/65237eec-7c00-4398-b65b-aff4d2844567)



_Réalisé par Yaiza Louzan et un peu Timéo Chevalier_
