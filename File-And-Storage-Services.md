# Installer le rôle File and Storage
- Ajouter des rôles et des fonctionnalités :
1. Aller dans le Gestionnaire de serveur.
2. Clique sur Gérer en haut à droite puis sur Ajouter des rôles et des fonctionnalités.
3. Choisis Installation basée sur un rôle ou une fonctionnalité, puis Suivant.
4. Sélectionne ton serveur cible et clique sur Suivant.

- Sélection du rôle :
1. Dans la liste des rôles, coche File and Storage Services et ses sous-services (comme Serveur de fichiers).
2. Clique sur Suivant, puis Installer.
- Finalisation :
1. Une fois l'installation terminée, clique sur Fermer.

# Créer la partition R:/
1. Ouvrir l'outil de gestion des disques :
- Clique droit sur le menu Démarrer et choisis Gestion des disques.
- Clique droit sur l’espace non alloué, mettez lui un espace de 100GB.
- Formaté le en NTFS et mettez lui la lettre R:/.
- Nomme la partition DATA.
![image](https://github.com/user-attachments/assets/fc8189e8-d29e-4c55-b1a8-9c824a575716)

#Créer des dossiers partagées
- Ouvre l’explorateur de fichiers et accède à la partition D:/.
- Crée un dossier pour chaque département : Admission, RH, Direction, Développement, Support, IT.
- Clique droit sur chaque dossier (par exemple Admission), choisis Propriétés.
- Va dans l’onglet Partage, clique sur Partager et ensuite sélectionner Avancé.
- Ajouter les groupes et mettez les permission.


Réalisé par Undarmaa






