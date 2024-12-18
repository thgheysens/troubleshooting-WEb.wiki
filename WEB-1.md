# Observations
Je commence par tester la commande links http://www.woodytoys.lab et elle nous amènent vers le bon site. Je teste ensuite la commande http://blog.woodytoys.lab mais celle-ci ne nous emmène pas sur le bon site, elle nous emmène sur le site www.

# Recherche de la source de l'erreur via Wireshark 
Grace à Wireshark on remarque qu'on envoie bien une requête à blog et pas à www donc le problème ne vient pas de la.
![image](https://github.com/user-attachments/assets/4140a81d-fa31-4137-832c-7a450641b139)

Alors testons avec netsat et la on peut observer que le service apache2 écoute le port 80 et le 8000 ce qui n'est pas normal.
![image](https://github.com/user-attachments/assets/795ffc82-732b-4519-ab82-a52ca753df6d)

# Problème
Je vérifie donc que le blog écoute le port 8000 en utlisant la commande apache2ctl -s
![image](https://github.com/user-attachments/assets/da3fde82-f9d8-4236-afb3-34ec70bc5923)

On peut constater que c'est bien le cas. On essaye de se connecter au site avec le port 8000 et cela fonctionne, on se connecte bien au blog. Ce qui signifie que le port était le seul problème.
![image](https://github.com/user-attachments/assets/b58b2325-0206-43ec-a239-0f34ff297ce8)
![image](https://github.com/user-attachments/assets/02f16a8e-0b65-42b5-8a70-7f6346e6b20e)


# Résolution
Modifions le port d'écoute dans le fichier blog-woodytoys-lab.conf
![image](https://github.com/user-attachments/assets/6e54f577-4f2b-499a-a269-1bb7db1ca5ea)

On constagte que maintenant cela fonctionne. 
![image](https://github.com/user-attachments/assets/b63da7a5-86ab-43c6-8825-7b40c638278d)
