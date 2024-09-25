# DNS
Après quelques complications dans le sujet DNS, voilà quelques précisions :

1. Dans le « client » visé par le DNS, mettre l’IP du serveur DNS dans la partie «  Preferred DNS server »
![image](https://github.com/user-attachments/assets/a74bfba3-0bbf-48ee-b34f-f56fdef0fc5d)

2. Si dans le Best Pratices Analyzer il y a des erreurs après le chargement (Server Manager -> DNS -> descendre jusqu’à trouver BPA -> Tasks -> Start BPA scan) et qu’elles contiennent des adresses IPv6, désactivez l’option IPv6 dans les paramètres.

# Sauvegarde physique
1. Dans powershell, écrire cette commande :
Install-WindowsFeature -Name Windows-Server-Backup
![image](https://github.com/user-attachments/assets/1e26e23a-4e96-426b-867e-1502ea88fac1)

2.	On prend un disque externe vide et on le formate de sorte à qu’il n’y ai qu’un volume et on l’insère dans l’hyperviseur
3.	Dans le gestionnaire de disques, on vérifie que le disque soit vide
4.	On ouvre le gestionnaire de serveur et on va dans Outils -> Windows Server Backup
5.	Dans l’application, on va dans l’onglet Local Backup et dans le menu à droite on va dans Backup Schedule
6.	On choisit nos options 
* Specify backup time (ici, 12h30)
* Specify Destination Type (ici, Backup to a hard disk)
* On choisit notre disque et les éléments à sauvegarder
* Finish

Réalisé par Yaiza

 