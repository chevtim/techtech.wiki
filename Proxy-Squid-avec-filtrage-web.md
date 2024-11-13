# Installation de Squid
1. Dans l'interface du routeur aller dans **System -> software** et installé les trois paquets :
> ![image](https://github.com/user-attachments/assets/4dd1895d-e6d9-4422-98c9-19553f5619f2)
 
# Configurer le routeur pour utiliser le proxy Squid
1. **Network -> Firewall -> Port Forwards -> ADD**
2. Ensuite mettez les informations suivantes
> ![image](https://github.com/user-attachments/assets/22f4bf4b-9455-4959-bdd2-43efd24b9029)
3. Puis dans la page **Advenced Settings** 
> ![image](https://github.com/user-attachments/assets/a5bb47e2-2e84-4980-9111-ed4dd0568fd4)
4. Faites **Save & Apply**
5. Activer le proxy sur votre pc
> ![image](https://github.com/user-attachments/assets/4c44be81-3466-49fb-a64b-ee9c8a053588)
# Bloquer des sites 
1. Aller dans **services -> Squid -> Advenced setting** 
2. Au tout début des régles ACL insérer ceci : 
- **acl blocked_sites dstdomain soundcloud.com spotify.com deezer.com pandora.com applemusic.com last.fm shazam.com**
- **http_access deny blocked_sites**

Réalisé par Undarmaa