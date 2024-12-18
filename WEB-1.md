# Observations
Je commence par tester la commande links http://www.woodytoys.lab et elle nous amènent vers le bon site. Je teste ensuite la commande http://blog.woodytoys.lab mais celle-ci ne nous emmène pas sur le bon site, elle nous emmène sur le site www.
### photo preuve 

# Recherche de la source de l'erreur via Wireshark 
Grace à Wireshark on remarque qu'on envoie bien une requête à blog et pas à www donc le problème ne vient pas de la.
### screen wireshark 

Alors testons avec netsat et la on peut observer que le service apache2 écoute le port 80 et le 8000 ce qui n'est pas normal.
### screen netsat

# Problème
Je vérifie donc que le blog écoute le port 8000 en utlisant la commande apache2 -s
### screen du résultat

On peut constater que c'est bien le cas. On essaye de se connecter au site avec le port 8000 et cela fonctionne, on se connecte bien au blog. Ce qui signifie que le port était le seul problème.
### screen du résultat

# Résolution
Modifions le port d'écoute dans le fichier blog-woodytoys-lab.conf
### screen de la modif
On constagte que maintenant cela fonctionne. 
### screen de quand ca fonctionne 
