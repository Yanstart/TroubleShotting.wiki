### 5. Automatisation du déploiement

Pour automatiser le déploiement, nous utiliserons Terraform pour le provisionnement des ressources et Ansible pour le déploiement et la configuration des applications. Voici les étapes détaillées :

#### Étape 1 : Provisionnement avec Terraform

1. **Installer Terraform** :
   Si ce n'est pas déjà fait, téléchargez et installez Terraform depuis [le site officiel](https://www.terraform.io/downloads.html).

2. **Créer des fichiers de configuration Terraform** :
   Créez un fichier nommé `main.tf` avec le contenu suivant pour provisionner une instance AWS EC2 :

   ```hcl
   provider "aws" {
     region = "us-west-2"
   }

   resource "aws_instance" "yanstart_corp_instance" {
     ami           = "ami-0c55b159cbfafe1f0"  # Exemple d'AMI pour us-west-2
     instance_type = "t2.micro"
     tags = {
       Name = "yanstart-corp-instance"
     }

     provisioner "remote-exec" {
       inline = [
         "sudo apt-get update",
         "sudo apt-get install -y docker.io",
         "sudo systemctl start docker",
         "sudo systemctl enable docker",
       ]

       connection {
         type        = "ssh"
         user        = "ubuntu"
         private_key = file("~/.ssh/id_rsa")
         host        = self.public_ip
       }
     }
   }

   output "instance_ip" {
     value = aws_instance.yanstart_corp_instance.public_ip
   }
   ```

3. **Initialiser et appliquer Terraform** :
   Ouvrez un terminal et exécutez les commandes suivantes pour initialiser et appliquer la configuration Terraform :

   ```sh
   terraform init
   terraform apply
   ```

   **Note** : Assurez-vous d'avoir configuré vos [credentials AWS](https://registry.terraform.io/providers/hashicorp/aws/latest/docs#authentication).

#### Étape 2 : Déploiement avec Ansible

1. **Installer Ansible** :
   Si ce n'est pas déjà fait, installez Ansible en suivant les instructions sur [le site officiel](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html).

2. **Créer des fichiers de configuration Ansible** :

   **Inventaire Ansible** (`hosts.ini`) :
   ```ini
   [servers]
   yanstart ansible_host=<instance_ip> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa
   ```

   Remplacez `<instance_ip>` par l'adresse IP publique de l'instance EC2 obtenue avec Terraform.

   **Playbook Ansible** (`deploy.yml`) :
   ```yaml
   - hosts: servers
     become: yes
     tasks:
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

3. **Exécuter le playbook Ansible** :
   Utilisez la commande suivante pour exécuter le playbook Ansible et déployer l'application :

   ```sh
   ansible-playbook -i hosts.ini deploy.yml
   ```

### Commandes récapitulatives

```sh
# Terraform : Initialiser et appliquer la configuration
terraform init
terraform apply

# Ansible : Exécuter le playbook de déploiement
ansible-playbook -i hosts.ini deploy.yml
```

### Vérification

1. **Vérifier que l'application est déployée** :
   Une fois le playbook Ansible exécuté, accédez à l'IP publique de votre instance EC2 pour vérifier que l'application est déployée :
   ```
   http://<instance_ip>
   ```
