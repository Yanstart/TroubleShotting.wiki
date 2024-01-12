# Situation 1

Après vérification par inet, le client possède l'adresse 192.168.0.13/32

Il en possède bien une donc cela n'est pas la cause du problème.

Depuis le client je fais un ping vers 8.8.8.8 qui passe, mais j'ai un souci avec le ping vers 'www.google.com' il y'a donc un souci avec le dns. En faisant un ping avec 'www.google.com' sur le resolver ça passe donc le souci se trouve ailleurs.

en allant creuser du coté de DHCP, car un dig de l'adresse du resolver observer dans wireshark nous montre qu'il n'a pas de communication entre le client et le resolver.

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/6c5781ef-8b31-4986-8d10-7c26a7e58290)


On peut voir qu'il manque l'option "option domain-name-servers [ip du resolver];)" à la config nous l'ajoutons donc...

On lance le DHCP à l'aide de la commande dhcpd -cf /etc/dhcp/dhcpd.conf et faisons un ps -A pour vérifier que le processus du DHCP tourne bien. on ressaie le ping 'www.google.com' tout marche!!!

# Situation 2

en utilisant la m^eme logique que précédemment, on se rend compte que le problème ne vient pas du SOA car il peut nous renvoyer l'ip de "www.formation.lab" lorsque nous précisons son ip lors du dig, nos soupçons se penchent donc sur le resolveur qui ne nous renvoit pas vers le SOA lors que nous lui demandons des informations sur la zone "formation.lab.". Nous allons donc analyser le fichier de configuration du resolveur.

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/9f36b239-034d-4fdb-bfcc-f9991f1c7d25)

## Résolution du problème

Nous voyons que dans le fichier de configuration du resolveur qu'il y a aucune configuration pour la zone "formation.lab." ce qui explique que lorsque l'on dig "www.formation.lab" du client rien n'arrive car le resolveur doit normalement posséder une configuration pour la zone "formation.lab." de type forward ainsi que pour sa zone reverse "0.168.192.in-addr.arpa". Il faut indiquer au résolveur qu'il peut forwarder les requêtes concernant cette zone au serveur SOA, nous allons donc rajouter cela à la configuration.

Nous relançons le resolveur et faisons un ping et un dig sur "www.formation.lab" depuis le poste client tout en capturant une trace wireshark entre le switch et le SOA.

Nous obsrvons sur la trace wireshark que lors du ping vers "www.formation.lab" le resolveur (source:192.168.0.1) nous renvoit bien vers le SOA (destination:192.168.0.2) et que la resolution du nom de domaine s'effectue. Pour ce qui est du dig nous observons que le resolveur nous renvoit l'ip de "www.formation.lab" comme étant "192.168.0.4".

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/5fa87211-1862-4205-929b-397614145794)
 
Nous testons le reverse avec la commande dig -x [ip de www.formation.lab] et donne ceci.

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/f9f27e23-d115-46c7-852e-18ea37742693)

# Situation 3

## Collecte des symptômes
Premier outil
Comme pour toutes les situations nous allons d'abord tester la resolution d'un nom de domaine du resolveur avec la commande ping "www.google.com".

Ensuite nous allons tester la connexion avec le SOA avec un ping sur "www.formation.lab" tout en capturant écoutant entre le switch et le resolveur pour voir ce qui se passe. Nous allons aussi garder les log du serveur du resolveur pour voir ce qui s'y passe.

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/dad4443f-b851-40c7-968e-8ff1524f09f1)

Comme nous pouvons voir sur les logs du resolveur nous avons des query failed mais penchons nous sur la trace wireshark qui est beaucoup plus explicite. D'abord trouvons les différents acteurs de cette trames, l'ip 192.168.0.10 correspond à notre poste client, l'ip 192.168.0.1 correspond à notre serveur resolveur et l'ip 192.168.0.2 correspond à notre serveur SOA.

Dans les 4 premiers packets nous pouvons voir différentes requêtes entre le poste client et le resolveur voir ci-dessous. Nous observons dans les 2 premiers packets que le client demande au serveur l'ip de "www.formation.lab" et que dans les 2 packets suivant le resolveur repond qu'il n'y a pas de nom de domaine correspond à "www.formation.lab" dans le SOA donc notre premier suspect est un problème dans le SOA.

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/e587c795-f660-4e1d-ac3e-89f445138982)

Nous allons ensuite analyser les requêtes entre le resolveur et le SOA en filtrant le flux UDP de la requete de type A du resolveur voir ci-dessous. Nous pouvons voir que dans la première trame le resolveur demande l'ip de "www.formation.formation.lab" au SOA, dans la deuxième trame nous pouvons voir la reponse du SOA au resolveur et nous pouvons voir un Server failure de type A pour "www.formation.formation.lab". Nous pouvons observer qu'il y a déjà un problème dans le nom de domaine "www.formation.formation.lab" alors que nous avons demandé pour "www.formation.lab".

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/ca2ce857-201a-43d0-a618-ef6c5f528970)

## Description du problème
Au vu des erreurs que nous avons obtenu lors de l'analyse des packets envoyé au resolveur et ensuite au SOA après un ping sur "www.formation.lab" nous pouvons déduire que l'erreur provient du SOA comme spécifié par wireshark lors qu'il essaye d'obtenir l'ip de "www.formation.lab" au près du SOA. Pour résoudre ce problème dirigeons-nous vers le fichier de configuration du SOA.

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/1c862322-b147-4dab-a4bc-9715261e349a)

Résolution du problème
D'abord analysons la configuration de la zone "formation.lab." dans le named.conf du SOA, le problème n'a pas l'air de venir de là paramètre renseignés sont correctes.


Rendons-nous maintenant de la fichier zone qui s'occupe de la zone "formation.lab.". Et là bingo nous pouvons voir dans le fichier le nom du serveur qui fait autorité (ligne : "@ IN SOA soa.formation.lab vvds.ephec.be." ) n'est pas un FQDN ainsi que pour le nom du serveur de nom qui s'occupe de la zone (ligne: "@ IN NS soa.formation.lab") les deux devraient être "soa.formation.lab." et non "soa.formation.lab". Changeons cela et testons la configuration


Nous allons essayer de faire un ping du poste client vers "www.formation.lab" tout en utilisant wireshark entre le switch et le resolveur. Nous pouvons voir cette fois que le ping fonctionne et que les packets trames wireshark ne possèdent pas d'erreur. Et que lorsque le client (192.168.0.10) demande l'ip de "www.formation.lab" le resolveur (192.168.0.1) lui renvoie "192.168.0.4" ce correspond à l'ip du www configurer dans le fichier zone de formation.lab .

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/dc3f78b7-6e55-406e-a4bd-2a76fcfc4b2b)

Nous pouvons aussi vérifier si le reverse fonctionne depuis le poste client avec un nslookup [ip du serveur www.formation.lab] ou dig -x [ip du serveur www.formation.lab].

![image](https://github.com/Yanstart/TroubleShotting/assets/67079434/c9e68bf7-e792-42b6-81b1-dc70a3096354)