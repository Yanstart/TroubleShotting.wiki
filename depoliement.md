Si vous n'avez pas de compte AWS, nous pouvons ajuster notre approche pour utiliser une autre méthode d'automatisation du déploiement. Puisque vous êtes sur un VPS OVH, nous allons utiliser ce serveur pour déployer l'application directement en utilisant Ansible. Voici comment procéder :

### Étape 1 : Préparer l'environnement Ansible

1. **Installer Ansible** :
   Assurez-vous qu'Ansible est installé sur votre VPS OVH :
   ```sh
   sudo apt-get update
   sudo apt-get install -y ansible
   ```

### Étape 2 : Créer les fichiers de configuration Ansible

1. **Créer un répertoire pour le projet Ansible** :
   ```sh
   mkdir ansible_project
   cd ansible_project
   ```

2. **Créer un fichier d'inventaire Ansible (`hosts.ini`)** :
   ```ini
   [servers]
   localhost ansible_connection=local
   ```

3. **Créer un playbook Ansible (`deploy.yml`)** :
   ```yaml
   - hosts: servers
     become: yes
     tasks:
       - name: Update APT package index
         apt:
           update_cache: yes

       - name: Install Docker
         apt:
           name: docker.io
           state: present

       - name: Start Docker service
         systemd:
           name: docker
           state: started
           enabled: yes

       - name: Deploy yanstart-corp container
         docker_container:
           name: yanstart_corp
           image: yanstart-corp:latest
           state: started
           ports:
             - "80:5000"
   ```

### Étape 3 : Déployer l'application avec Ansible

1. **Exécuter le playbook Ansible** :
   Utilisez la commande suivante pour exécuter le playbook et déployer votre application :
   ```sh
   ansible-playbook -i hosts.ini deploy.yml
   ```

### Commandes complètes

```sh
# Installer Ansible
sudo apt-get update
sudo apt-get install -y ansible

# Créer le répertoire du projet Ansible
mkdir ansible_project
cd ansible_project

# Créer et éditer le fichier hosts.ini
nano hosts.ini

# Contenu du hosts.ini
[servers]
localhost ansible_connection=local

# Créer et éditer le fichier deploy.yml
nano deploy.yml

# Contenu du deploy.yml (voir ci-dessus)

# Exécuter le playbook Ansible pour déployer l'application
ansible-playbook -i hosts.ini deploy.yml
```

En suivant ces étapes, vous serez en mesure de déployer votre application sur votre VPS OVH en utilisant Ansible. Cela évite la nécessité d'avoir un compte AWS et permet d'utiliser directement votre infrastructure existante.