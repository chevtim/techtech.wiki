# À faire en premier
Dans le serveur, on va aller dans le Gestionnaire de serveur et dans le menu gauche, dans l'onglet "Serveur local" on va chercher la partie "Serveur à distance" et on va l'activer s'il est désactivé.

![image](https://github.com/user-attachments/assets/79ee2a71-82de-4407-ada3-c65de9482713)

Vérifiez ceci dans tous les serveurs que vous voulez contrôler à distance.


# Comment configurer les RSAT?
! Avoir internet activé !
1. Aller dans les paramètres
2. Barre de recherche → Fonctionnalités facultatives
3. Rechercher "RSAT"
4. Installer les fonctionnalités dont vous avez besoin

# Si par les paramètres ça ne fonctionne pas
! Avoir internet activé !
1. Ouvrir le CMD
`Get-WindowsCapability -METTRE_NOM_DE_FONCTIONNALITE RSAT* -Online | Add-WindowsCapability -Online`

S'il y a des problèmes, essayez de supprimer et réinstaller les produits RSAT ou vérifier si le compte que vous utilisez ait les autorisations nécessaires.

# Problème avec WinRM
![image](https://github.com/user-attachments/assets/85c870af-ff29-46e2-8470-4fd104a174ca)



_Réalisé par Yaiza Louzan_