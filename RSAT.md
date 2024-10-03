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

Quand on essaye d'actualiser le gestionnaire de serveur depuis le client, et on a l'erreur suivante, c'est qu'on doit mettre une bonne plage d'IP dans les GPO.
![image](https://github.com/user-attachments/assets/320741ea-7b46-4895-a856-736e44ad15fa)

1. Dans la barre de recherche du serveur, aller dans "Edit Group Policy"
2. Computer Configuration -> Administrative Templates -> Windows Components -> Windows Remote Management -> WinRM Service -> Allow remote server management through WinRM
3. Editer ou cliquer 2x
4. Vérifier que "Enabled" soit coché
5. Sous IPv4 filter, mettre toute la plage IP de notre domaine
- Exemple: 192.168.6.0-192.168.6.255
6. Apply et OK

Ensuite, en retourne sur notre machine client et on réactualise. Normalement, il n'y aura plus d'erreur. Voici une capture d'écran d'avant et après:
![image](https://github.com/user-attachments/assets/be80e0ce-0936-4cd4-b042-8f602614611e)




_Réalisé par Yaiza Louzan_