### Conception et Planification du TP pour Yanstart_Corp

L'objectif est de gérer la page d'accueil de Yanstart_Corp avec une petite base de données pour un login (nom d'utilisateur et mot de passe). Nous allons utiliser des conteneurs orchestrés avec Docker Swarm et intégrer les outils de provisioning et de déploiement pour automatiser le tout.

#### Structure du TP

1. **Création de l'application web**
2. **Déploiement sur Docker Swarm**
3. **Validation du fonctionnement du service réseau**
4. **Mise en place du monitoring**
5. **Automatisation du déploiement**

### 1. Création de l'application web

**Description :** Développer une simple application web avec une page d'accueil et une fonctionnalité de login.

- **Technologies utilisées :** Python (Flask), SQLite pour la base de données.
- **Étapes :**
  - Créer un répertoire pour le projet.
  - Développer l'application Flask.
  - Créer une base de données SQLite pour stocker les informations de login.
  - Dockeriser l'application.

**Exemple de structure de fichiers :**
```
/yanstart_corp
│   Dockerfile
│   app.py
│   requirements.txt
│   /templates
│       login.html
│       index.html
│   /static
│       style.css
│   yanstart_corp.db
```

**Contenu des fichiers :**

- **app.py :**
  ```python
  from flask import Flask, render_template, request, redirect, url_for
  import sqlite3

  app = Flask(__name__)

  def init_sqlite_db():
      conn = sqlite3.connect('yanstart_corp.db')
      conn.execute('CREATE TABLE IF NOT EXISTS users (username TEXT, password TEXT)')
      conn.close()

  @app.route('/')
  def home():
      return render_template('index.html')

  @app.route('/login/', methods=['GET', 'POST'])
  def login():
      if request.method == 'POST':
          username = request.form['username']
          password = request.form['password']
          conn = sqlite3.connect('yanstart_corp.db')
          cursor = conn.execute("SELECT * FROM users WHERE username=? AND password=?", (username, password))
          if cursor.fetchone():
              return redirect(url_for('home'))
          else:
              return "Invalid credentials. Please try again."
      return render_template('login.html')

  if __name__ == '__main__':
      init_sqlite_db()
      app.run(host='0.0.0.0')
  ```

- **Dockerfile :**
  ```dockerfile
  FROM python:3.9-slim
  WORKDIR /app
  COPY . /app
  RUN pip install -r requirements.txt
  CMD ["python", "app.py"]
  ```

- **requirements.txt :**
  ```
  Flask==2.0.1
  ```

### 2. Déploiement sur Docker Swarm

**Description :** Déployer l'application Dockerisée sur Docker Swarm.

- **Étapes :**
  - Initialiser Docker Swarm.
  - Créer un service Docker pour déployer l'application.

**Commandes pour Docker Swarm :**
```sh
# Initialiser Docker Swarm
docker swarm init

# Créer un réseau overlay pour les services
docker network create --driver overlay yanstart_net

# Créer un service pour l'application
docker service create --name yanstart-corp-service --network yanstart_net -p 80:5000 yanstart-corp:latest
```

### 3. Validation du fonctionnement du service réseau

**Description :** Vérifier que le service est bien en cours d'exécution et accessible.

- **Étapes :**
  - Utiliser `docker service ls` pour vérifier le statut des services.
  - Accéder à l'application via l'IP du nœud ou le port redirigé.

**Commandes :**
```sh
docker service ls
docker service ps yanstart-corp-service
```

### 4. Mise en place du monitoring

**Description :** Mettre en place un système de monitoring pour surveiller le service.

- **Étapes :**
  - Déployer Prometheus et Grafana sur Docker Swarm.
  - Configurer Prometheus pour surveiller les métriques du cluster.

**Commandes :**
```sh
# Déployer Prometheus
docker service create --name prometheus --network yanstart_net -p 9090:9090 prom/prometheus

# Déployer Grafana
docker service create --name grafana --network yanstart_net -p 3000:3000 grafana/grafana
```

### 5. Automatisation du déploiement

**Description :** Utiliser des outils d'automatisation pour gérer le déploiement et la configuration.

- **Provisionnement avec Terraform :**
  - Écrire des fichiers de configuration Terraform pour créer l'infrastructure nécessaire (par exemple, des instances de serveur).

**Exemple de fichier Terraform :**
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_instance" "yanstart_corp_instance" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  tags = {
    Name = "yanstart-corp-instance"
  }
}
```

- **Déploiement avec Ansible :**
  - Écrire des playbooks Ansible pour déployer et configurer l'application sur les serveurs provisionnés.

**Exemple de playbook Ansible :**
```yaml
- hosts: all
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

### Réalisation pas à pas

#### Étape 1 : Créer l'application web

1. Créez le répertoire du projet et placez-y les fichiers nécessaires (`Dockerfile`, `app.py`, `requirements.txt`, répertoires `templates` et `static`).
2. Développez l'application Flask selon les fichiers fournis.
3. Dockerisez l'application en créant une image Docker avec la commande :
   ```sh
   docker build -t yanstart-corp:latest .
   ```

#### Étape 2 : Déploiement sur Docker Swarm

1. Initialisez Docker Swarm :
   ```sh
   docker swarm init
   ```
2. Créez un réseau overlay :
   ```sh
   docker network create --driver overlay yanstart_net
   ```
3. Déployez le service Docker :
   ```sh
   docker service create --name yanstart-corp-service --network yanstart_net -p 80:5000 yanstart-corp:latest
   ```

#### Étape 3 : Validation du service réseau

1. Vérifiez le statut des services :
   ```sh
   docker service ls
   docker service ps yanstart-corp-service
   ```
2. Accédez à l'application via l'IP du nœud principal ou le port redirigé.

#### Étape 4 : Mise en place du monitoring

1. Déployez Prometheus :
   ```sh
   docker service create --name prometheus --network yanstart_net -p 9090:9090 prom/prometheus
   ```
2. Déployez Grafana :
   ```sh
   docker service create --name grafana --network yanstart_net -p 3000:3000 grafana/grafana
   ```

#### Étape 5 : Automatisation du déploiement

1. Utilisez Terraform pour provisionner l'infrastructure nécessaire.
2. Utilisez Ansible pour déployer et configurer l'application sur les serveurs provisionnés.

En suivant ces étapes, vous pourrez migrer l'ensemble du TP de Kubernetes vers Docker Swarm et réaliser le déploiement de manière structurée et automatisée.