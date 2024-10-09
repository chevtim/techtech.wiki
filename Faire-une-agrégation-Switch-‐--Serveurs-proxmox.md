## introduction : 

J'ai fait une agrégations pour de la redondance des câbles et augmentée le débit des ports en passant de 1 Gigabits par seconde a 4    

# Configuration de LACP

1. **Configurer l'agrégation** sur le switch (documentation déjà réalisée).
2. **Accéder à l'interface réseau de Proxmox** et ouvrir la configuration des cartes réseau.
   
   ![image](https://github.com/user-attachments/assets/f942993e-c191-49a2-8d6e-6da3c88681e6)

3. **Supprimer le bridge vmbr0**.  
   ⚠️ **ATTENTION : Ne pas sauvegarder avant d'avoir terminé toute la configuration**.
   
4. **Créer un port bond**.
5. **Configurer le port bond** :
   - Assigner les interfaces réseau à agréger.
   - Sélectionner le protocole **LACP**.

   ![image](https://github.com/user-attachments/assets/fe72f38b-21aa-4575-b882-4488d0198540)

6. **Retourner sur vmbr0** et lui attribuer le port bond0 en tant que bridge.

réalisé par Timéo.