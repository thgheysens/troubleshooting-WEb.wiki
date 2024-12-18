# Observations
Je commence par démarrer le fichier de réparation de config avec repair-config.sh ce qui fonctionne. Je vérifie ensuite la connexion au serveur depuis le poste de direction avec links http://www.woodytoys.lab

![image](https://github.com/user-attachments/assets/a58111be-7a36-40a7-9fe1-cc2aeaadfdb2)

# Recherche de la source de l'erreur via Wireshark 
On observe à partir de l'interface `links` et de la trace **Wireshark** qu'une connexion avec le serveur a bien été établie. Cependant, le serveur renvoie un code d'erreur **404**, indiquant qu'il ne trouve pas la ressource demandée. De plus, la commande `netstat -nltpu` confirme que le serveur écoute correctement sur le port **80**, ce qui prouve qu'il est bien actif.
![image](https://github.com/user-attachments/assets/5bdba62d-7054-4db3-b998-97cf4b9de71e)
![image](https://github.com/user-attachments/assets/b328f59e-ac5b-45dd-b7b9-14cc591fe0b9)

# Problème
Comme l'URL de base sans chemin peut poser problème, je teste avec `links http://www.woodytoys.lab/index.html` pour vérifier si la ressource est accessible en la spécifiant explicitement. Avec `links`, la page s'affiche correctement, et **Wireshark** montre un code de retour **200**, prouvant que le serveur a bien identifié la ressource. Cela confirme qu'il y a un problème lorsque la ressource n'est pas spécifiée explicitement.
![image](https://github.com/user-attachments/assets/1c435f23-b670-4d7c-8cc5-731b9b7a5974)

# Résolution
En regardant dans le fichier de config [www.woodytoys.lab](http://www.woodytoys.lab/), on remarque que le DirectoryIndex est configuré sur home.html alors qu'il devrait etre sur index.html.
![image](https://github.com/user-attachments/assets/614a6941-d18a-4973-a048-3d120ce4cadf)
Il nous reste donc à remplacer home.html par index.html

![image](https://github.com/user-attachments/assets/d7a4b1e5-2378-4285-89f2-1653b177bbfb)
![image](https://github.com/user-attachments/assets/971f3eb2-0ef8-4fec-a34b-511cfae001fa)

