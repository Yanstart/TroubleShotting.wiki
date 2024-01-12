 ### Contexte
Le site web interne de l'entreprise que vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?    

## Première situation   
D'abord, nous démarrons toutes les machines du réseau. Ensuite, nous procédons à la collecte des symptômes en vérifiant le fonctionnement habituel des différentes machines. Nous tentons également d'accéder au site internet en utilisant la commande :  links http://www.formation.lab
![image](https://github.com/zawil-10/Admin_I/assets/104717728/5d0f3b96-3938-42e4-952b-177cf85943c6)  
Nous constatons l'indisponibilité d'accès au site. Afin de mieux comprendre ce qui se passe, nous allons effectuer une capture Wireshark sur le client-1.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/e95b53e1-2ed1-4324-be28-580a7445c200)
**collecte des symptômes**  

Il est clair qu'après l'utilisation de la commande links, aucune page n'est trouvée et une erreur "Connexion refusée" apparaît. Cette situation est confirmée dans la trace Wireshark où l'adresse du directeur (IP=192.168.0.16) tente de contacter le serveur WWW (IP=192.168.0.4). En analysant de manière plus détaillée une trame spécifique que le serveur WWW renvoie au directeur, on observe que le serveur WWW envoie continuellement les flags (RST, ACK). Le flag ACK indique que le serveur a bien reçu les demandes du directeur, mais il envoie ensuite un flag RST, ce qui signifie que la connexion est interrompue.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/80fcd427-6bf2-4968-9b3e-c9813b75693f)  
Nous allons examiner le côté du serveur web et constatons qu'Apache ne démarre pas.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/14ea14f9-6618-4cdc-999b-5e736939ed44)
Nous constatons qu'il y a une erreur du côté du serveur Apache, ce qui m'a amené à exécuter les commandes suivantes :  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/01b3e252-8f3c-44df-91cc-c3d3f7157d29)  
Suite au redémarrage du serveur Apache, j'ai utilisé la commande "ps -A" pour vérifier qu'il fonctionne correctement  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/94a82900-a74e-4f15-b603-0a853860e74b)   
En lançant la commande "netstat -nltp", nous avons remarqué qu'il écoutait sur le port 8080. Nous devons le modifier pour le configurer sur le port par défaut, qui est le 80.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/7e615fda-415a-4bb2-a1bd-7dc80a40a59a)   
Après avoir modifié le numéro de port, j'ai tenté à nouveau d'accéder au site depuis le client1 et voici le résultat obtenu   
![image](https://github.com/zawil-10/Admin_I/assets/104717728/2991f0ea-676d-419d-a65e-1aecead47e87)  
Ensuite, j'ai réalisé une capture Wireshark entre le client1 et le switch pour examiner ce qui se déroule à ce niveau.   
![image](https://github.com/zawil-10/Admin_I/assets/104717728/46111417-788a-4c64-8b62-7365d3cdb392)      
Dans cette observation, il est évident que le code HTML a été transmis avec succès, comme en atteste l'affichage du statut 200, indiquant un succès d'envoi.   
## Deuxième situation    
### Contexte  
La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats.... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html.  Qu'a-t-il pu se passer ?   
**collecte des symptômes**      
      
Une fois toutes les machines démarrées, je me rends sur le client 1 pour tenter de me connecter au site [www.formation.lab](http://www.formation.lab/) en utilisant la commande links http://www.formation.lab -force-html.        
![image](https://github.com/zawil-10/Admin_I/assets/104717728/35cc35e4-6fc5-4a8c-8558-dfd9eafbf323)    
Le site affiche un message d'erreur, ce qui me pousse à entreprendre une capture Wireshark afin d'approfondir la compréhension de l'origine du problème  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/9e2a6249-4ef6-4743-8109-92a3983b7650)  
J'observe une communication active entre le client et le serveur sans aucune perte de données, ce qui me conduit à conclure qu'il s'agit d'un problème de configuration.   
Par conséquent, je vais examiner le contenu du fichier de configuration apache.conf en utilisant la commande cat apache.conf.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/16cacc12-ec95-48b8-b046-e34da37da94d)  
Nous constatons que le fichier apache.conf est correctement configuré, mais qu'il ne contient pas la commande DirectoryIndex index.html. Cette commande permet de définir l'ordre de priorité des fichiers index à charger lorsqu'un utilisateur accède à un répertoire sur le serveur web.   
![image](https://github.com/zawil-10/Admin_I/assets/104717728/cfc763a6-1413-47b5-804c-1fd31be696cc)  
Une fois que j'ai intégré la commande DirectoryIndex index.html dans le fichier apache.conf, je retourne sur le client1 pour vérifier s'il peut accéder au site formation.lab.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/aac1747d-5069-4e04-97f5-9186ba3c401c)   
Nous constatons que le client peut effectivement accéder au site.    
Ensuite, nous réalisons une capture d'écran supplémentaire pour confirmer le bon fonctionnement et vérifier qu'il y a bien un échange de données.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/06aef0a6-9d9f-4142-bde9-3c24f085acc1)



 






















