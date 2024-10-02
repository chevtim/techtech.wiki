# Comment configurer les RSAT?
! Avoir internet activé !
1. Aller dans les paramètres
2. Barre de recherche -> Fonctionnalités facultatives
3. Rechercher "RSAT"
4. Installer les fonctionnalités dont vous avez besoin

# Si par les paramètres ça ne foncionne pas
! Avoir internet activé !
1. Ouvrir le CMD
`Get-WindowsCapability --METTRE_NOM_DE_FONCTIONNALITE* RSAT* -Online | Add-WindowsCapability -Online`





_Réalisé par Yaiza Louzan_