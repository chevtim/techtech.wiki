# Installation rôle DHCP
1.	Ouvrir le Gestionnaire de Serveur
*  Connectez-vous au serveur Windows Server.
* Ouvrez le Gestionnaire de serveur depuis le menu Démarrer ou en utilisant l'icône sur la barre des tâches.
2.	Ajouter un Rôle
* Dans le Gestionnaire de serveur, cliquez sur Ajouter des rôles et fonctionnalités.
* Cliquez sur Suivant jusqu'à ce que vous arriviez à la page Sélection des rôles du serveur.
3.	Sélectionner le Rôle DHCP
* Cochez la case Service de rôle DHCP.
* Cliquez sur Suivant.
4.	Confirmer et Installer
* Passez en revue les fonctionnalités requises et cliquez sur Suivant.
* Cliquez sur Installer pour commencer l'installation. Attendez que l'installation soit terminée.
5.	Compléter l'Installation
* Après l'installation, cliquez sur Fermer. Une notification vous demandera peut-être de configurer le rôle DHCP, vous pouvez cliquer sur cette notification pour commencer la configuration.

# Configuration du Service DHCP
1.	Ouvrir la Console DHCP
* Dans le Gestionnaire de serveur, cliquez sur Outils et sélectionnez DHCP. La console de gestion DHCP s'ouvrira.
2.	Créer un Nouveau Scope
* Dans la console DHCP, développez l'arborescence de votre serveur DHCP (il devrait s'afficher sous SRV-DHCP).
* Faites un clic droit sur Scopes (Portées) et sélectionnez New Scope (Nouveau Scope).
3.	Assistant de Création de Scope
* Bienvenue : Cliquez sur Suivant.
* Nom du Scope : Entrez TechTech-EMP pour le nom du scope. Cliquez sur Suivant.
* Plage d'Adresses IP :
* * Dans le champ Plage d'adresses, entrez 192.168.6.1 pour le début et 192.168.6.254 pour la fin. (Assurez-vous que l’adresse finale est après les adresses exclues). Cliquez sur Suivant.
* Adresses Exclues :
* * Cliquez sur Ajouter et entrez 192.168.6.1 pour le début et 192.168.6.29 pour la fin. Cliquez sur Ajouter, puis sur Suivant. Faites ceci pour 192.168.6.40
* Durée du Bail :
* * Modifiez la durée du bail à 8 jours en utilisant le menu déroulant. Cliquez sur Suivant.
* Configurer les Options DHCP :
* * Vous pouvez configurer les options de serveur DNS, passerelles, etc., ou choisir Aucune option si vous ne souhaitez pas configurer ces options maintenant. Cliquez sur Suivant.
* Activer le Scope :
* * Choisissez Oui, je souhaite activer ce scope maintenant. Cliquez sur Suivant, puis sur Terminer.


Réalisé par Undarmaa

