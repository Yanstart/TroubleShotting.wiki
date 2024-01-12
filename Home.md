trouble shooting mail

# Situation 1            
## Symptôme    
Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.   
### Première manipulation    
Mettre en marche l'ensemble des serveurs distincts (DHCP, Resolver, SOA, Mail )  

**Collecte de données**  
État vérifié des serveurs HHCP et MAIL à l'aide des commandes (ps -A et netstat -nltp) : Bon      
Ping réussi vers 192.168.0.2 depuis le serveur pour confirmer la connectivité avec le serveur mail : Bon    
Tentative d'envoi d'un email via Mutt depuis le poste client 1 sous l'utilisateur toto : Échec de la session SMTP    
![image](https://github.com/zawil-10/Admin_I/assets/104717728/e65ad272-e337-4249-8066-f25cca057839)  

**Observations**   
La connexion au serveur est bonne. Comme le problème concerne l'envoi d'e-mails, cela indique probablement un problème de configuration avec Postfix, qui est probablement à l'origine du souci  

**Souligner le problème**     
Une erreur est repérée dans le fichier de configuration main.cf à la ligne dédiée à l'adresse du réseau  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/ecf84fef-d665-49aa-af08-15819c3cbd7c)  
Étant donné que l'adresse du réseau autorisant les connexions SMTP est définie comme 182.168.0.0/24, les clients situés sur le réseau 192.168.0.0/24 ne peuvent pas établir de connexion avec Postfix sur le serveur, empêchant ainsi l'envoi de courriels  

**Résolutions**  
Modifier l'adresse dans la section 'mynetworks' en remplaçant par 192.168.0.0/24. Ensuite, redémarrer le serveur pour valider la mise à jour de la configuration et tester l'envoi d'un nouvel e-mail.  
Ensuite, de retour sur le poste client, nous passons à l'utilisateur toto et répétons la commande Mutt pour envoyer un courriel à l'adresse mail tutu@formation.lab. Le résultat obtenu confirme la réussite de l'envoi du courrier électronique   
![image](https://github.com/zawil-10/Admin_I/assets/104717728/23a27c4b-be4a-44a3-876d-501456695b28)   

Ensuite, je tente d'envoyer des e-mails entre ces deux utilisateurs pour vérifier que la communication entre eux est établie.  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/f3dcfb48-20ff-4b97-a912-0d460d5b8988)  

![image](https://github.com/zawil-10/Admin_I/assets/104717728/46e5931e-685f-4a8d-97bb-cc652abfadad)  

 Maintenant, pour vérifier si l'envoi du mail fonctionne correctement, je vais réaliser une capture Wireshark. Selon les résultats obtenus, je recherche la confirmation de l'acceptation de l'email par le serveur SMTP avec le code 250 OK, indiquant son acceptation réussie pour la livraison. Ensuite, je repère le paquet contenant les données du message, incluant l'en-tête et le corps de l'email. Enfin, je recherche le paquet de réponse de fin envoyé par le serveur SMTP, généralement marqué par "QUIT".  

![image](https://github.com/zawil-10/Admin_I/assets/104717728/5fd3d92f-8131-47e6-8cb5-c2539276945d)  

![image](https://github.com/zawil-10/Admin_I/assets/104717728/433bd7ce-0f40-4911-a710-f84e7681fe7a)



# Situation 2      
## Symptôme     
Les employés se plaignent de ne pas savoir consulter leurs mails via mutt  
### Première manipulation   
Mettre en marche l'ensemble des serveurs distincts (DHCP, Resolver, SOA, Mail )  
État des divers serveurs vérifié via les commandes (ps -A et netstat -nltp) : Bon    
Ping réussi vers l'adresse IP du serveur pour confirmer la connectivité avec le serveur mail : Bon    
Envoi d'un e-mail via Mutt depuis le poste client 1 (utilisateur toto) à l'adresse tutu@formation.lab : Bon   
Mutt a été ouvert avec succès sur le poste client 2, étant connecté en tant qu'utilisateur tutu  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/0e33b7a2-6aac-447b-aa73-bb928c536a24)  
Aucun nouveau courriel reçu : Échec   
Vérification sur le serveur de messagerie pour confirmer la réception du courrier dans le fichier /var/mail/tutu : Bon            
![image](https://github.com/zawil-10/Admin_I/assets/104717728/ee61f766-6342-4862-87dd-784296be8a21)    
**Observations**  

Le courriel envoyé est enregistré sur le serveur, mais la confirmation de réception pour l'utilisateur 'tutu' est impossible. Comme 'mutt' utilise 'dovecot' pour la réception des courriels des utilisateurs, la première étape consiste à examiner le fichier de configuration de 'dovecot' sur le serveur 'Mail'.   
![image](https://github.com/zawil-10/Admin_I/assets/104717728/a5484e97-a6eb-4da2-9585-296890b5d79f)

Dans le fichier dovecot, il est observé que l'emplacement du courrier est incorrect, comme le montre l'image ci-dessus. Par conséquent, il est nécessaire de le remplacer par INBOX=/var/mail/%u  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/7c58c944-3989-4bbe-a59e-e75ddef32820)

Redémarrons le service Dovecot, puis relançons Mutt pour l'utilisateur 'tutu' afin de confirmer la réception du message  
![image](https://github.com/zawil-10/Admin_I/assets/104717728/64ad7753-7675-4d2c-a5ab-7956320df887)

