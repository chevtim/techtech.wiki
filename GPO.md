# Pour ajouter une GPO sur Windows Server:

1. Dans la barre de recherche, taper `gpmc.msc` pour ouvrir l'application GPO
2. Ouvrir la partie de notre domaine et le dossier "Group Policy Objects" 
3. Clic droit sur la page blanche et faire "new"
4. Nommer la GPO (dans ce cas, on veut faire une GPO pour les administrateurs donc elle est nommée "Admin")
![image](https://github.com/user-attachments/assets/c4c4d908-dcbb-42c4-b58b-e53900eb896d)

5. "Add" et ajouter les administrateurs

# Stratégie de mot de passe
Allez dans Configuration ordinateur – Stratégies – Paramètres Windows – Paramètres de sécurité – Stratégie de comptes – Stratégie de mot de passe.
Définissez ensuite :
Longueur minimale du mot de passe : Le nombre de caractères minimum du mot de passe
Le mot de passe doit respecter les exigences de complexité : cochez Activé pour exiger des mots de passe avec au moins 1 chiffre, 1 majuscule, 1 minuscule et 1 caractère spécial.
Durée de vie maximale du mot de passe : si vous le souhaitez, à quelle fréquence vos utilisateurs doivent changer de mot de passe.

![Capture d'écran 2024-11-14 095810](https://github.com/user-attachments/assets/34916a69-5089-4ac2-90a6-bdf2ca34c2bd)

# Verrouillage de compte si trop de tentatives de mdp
Allez dans Configuration ordinateur – Stratégies – Paramètres Windows – Paramètres de sécurité – Stratégie de comptes – Stratégie de verrouillage du compte.
Définissez les valeurs souhaitées pour Durée de verrouillage des comptes, Réinitialiser le compteur de verrouillages du compte après et Seuil du verrouillage du compte.

![Capture d'écran 2024-11-14 095909](https://github.com/user-attachments/assets/daebf58f-b31f-4687-9086-236fc317edb6)

# Source
https://www.lecoindunet.com/gpo-les-plus-utilisees#h-1-politique-de-mots-de-passe

_Réalisé par Yaiza et Timéo_

