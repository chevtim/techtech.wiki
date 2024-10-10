# Sauvegarder la configuration complète du routeur source
1. Sauvegarde via l'interface Web (LuCI) :
- Accède à l'interface web LuCI du routeur source
- Va dans **System > Backup / Flash Firmware**.
- Clique sur **Generate Archive** pour télécharger un fichier de sauvegarde de la configuration complète.
- Le fichier aura un nom comme backup-OpenWrt-2024-10-10.tar.gz.
2. Faites la même pour le routeur source en cas de problème

# Restaurer la configuration sur le routeur cible
- Connecte-toi à l'interface LuCI du routeur cible (nouveau routeur).
- Va dans System > Backup / Flash Firmware.
- Sous la section Restore backup, sélectionne le fichier de sauvegarde que tu as téléchargé précédemment (backup-OpenWrt-*.tar.gz) 
- Clique sur Upload archive pour restaurer la configuration.