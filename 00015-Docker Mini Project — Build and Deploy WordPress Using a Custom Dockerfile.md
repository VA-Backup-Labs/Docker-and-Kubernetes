# **Docker Mini Project — Build and Deploy WordPress Using a Custom Dockerfile**

Build a custom WordPress Docker image using **Ubuntu 26.04 LTS, Apache, PHP, and MySQL**, and deploy a working WordPress application using Docker bridge networking.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🌍 Lab Overview**

In this lab, you will build a custom Docker image instead of using the prebuilt WordPress Docker image. You will install the required application dependencies, configure Docker networking, deploy a database container, and access WordPress from your browser.

| Parameter        | Details                  |
| ---------------- | ------------------------ |
| Module           | Docker                   |
| Lab Type         | Mini Project             |
| Difficulty       | Beginner to Intermediate |
| Duration         | 30–40 Minutes            |
| Environment      | AWS EC2                  |
| Operating System | Ubuntu 26.04 LTS         |
| Web Server       | Apache HTTP Server 2.4   |
| Database         | MySQL 8.4 LTS            |
| Application      | WordPress                |
| Networking       | Docker Bridge Network    |

## **📦 Updated Technology Stack — November 2026**

| Component            | Previous Version | Updated Version                         |
| -------------------- | ---------------- | --------------------------------------- |
| EC2 Operating System | Ubuntu 24.04 LTS | Ubuntu 26.04 LTS                        |
| Docker Base Image    | `ubuntu:20.04`   | `ubuntu:26.04`                          |
| PHP                  | PHP 7.4          | PHP 8.5                                 |
| Apache               | Apache 2.4       | Latest repository version of Apache 2.4 |
| MySQL                | MySQL 5.7        | MySQL 8.4 LTS                           |
| WordPress            | Latest           | Latest stable release                   |
| Image Metadata       | `MAINTAINER`     | `LABEL`                                 |
| WordPress Download   | HTTP             | HTTPS                                   |
| Database Storage     | Anonymous volume | Named Docker volume                     |

**Version Note:** Ubuntu 26.04 LTS provides PHP 8.5, which is supported by modern WordPress releases. MySQL 8.4 LTS remains supported and meets the official WordPress requirements.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+2



MySQL 9.7 LTS is also available. This lab intentionally uses the supported MySQL 8.4 LTS release series as a stable training baseline rather than an Innovation release.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://hub.docker.com\&sz=32)

Docker Hub+1



━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🎯 Learning Objectives**

By the end of this lab, you will be able to:

- Build a custom Docker image using a Dockerfile.
- Install Apache, PHP, and WordPress inside a container.
- Create and configure a custom Docker bridge network.
- Use Docker volumes for persistent database storage.
- Deploy WordPress and MySQL as separate containers.
- Understand container-to-container communication using DNS.
- Access a containerized application through port mapping.
- Verify and troubleshoot a multi-container application.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🧰 Prerequisites**

- AWS EC2 instance running **Ubuntu 26.04 LTS**.
- Recommended instance type: `t3.medium` or equivalent.
- Docker Engine installed and running.
- Docker permissions configured for the current user.
- Internet connectivity.
- Basic knowledge of Linux and Docker.

## **EC2 Security Group Configuration**

| Type | Port | Source |
| ---- | ---- | ------ |
| SSH  | 22   | My IP  |
| HTTP | 80   | My IP  |

**Note:** Do not open MySQL port `3306` in the EC2 Security Group. WordPress communicates with MySQL internally through Docker networking.

## **Verify the Operating System and Docker**

```
cat /etc/os-release
docker --version
docker info
```

**Expected:** Ubuntu 26.04 LTS and Docker Engine information should be displayed.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🏗️ Lab Architecture**

```
                  User Browser
                       │
                       │ HTTP : 80
                       ▼
          ┌─────────────────────────────┐
          │      AWS EC2 Instance       │
          │      Ubuntu 26.04 LTS       │
          │                             │
          │        Docker Engine        │
          │              │              │
          │        Port 80:80           │
          │              │              │
          │  ┌───────────▼───────────┐  │
          │  │   vyomanant-bridge Network │  │
          │  │                       │  │
          │  │ ┌───────────────────┐ │  │
          │  │ │     wordpress     │ │  │
          │  │ │                   │ │  │
          │  │ │ Ubuntu 26.04 LTS  │ │  │
          │  │ │ Apache 2.4        │ │  │
          │  │ │ PHP 8.5           │ │  │
          │  │ │ WordPress         │ │  │
          │  │ └─────────┬─────────┘ │  │
          │  │           │           │  │
          │  │     mysql:3306        │  │
          │  │           │           │  │
          │  │ ┌─────────▼─────────┐ │  │
          │  │ │       mysql       │ │  │
          │  │ │   MySQL 8.4 LTS   │ │  │
          │  │ └─────────┬─────────┘ │  │
          │  └───────────┼───────────┘  │
          │              │              │
          │  ┌───────────▼───────────┐  │
          │  │      mysql-data       │  │
          │  │     Docker Volume     │  │
          │  └───────────────────────┘  │
          └─────────────────────────────┘
```

## **Application Components**

| Component           | Purpose                            |
| ------------------- | ---------------------------------- |
| `vyomanant-wordpress:v1` | Custom WordPress Docker image      |
| `wordpress`         | WordPress application container    |
| `mysql:8.4`         | Official MySQL Docker image        |
| `mysql`             | MySQL database container           |
| `vyomanant-bridge`       | User-defined Docker bridge network |
| `mysql-data`        | Persistent MySQL database storage  |
| Port `80`           | External application access        |
| Port `3306`         | Internal database communication    |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🚀 Step-by-Step Instructions**

# **📦 Task 1 — Create and Build the WordPress Docker Image**

## **🔹 Step 1 — Create the Working Directory**

Create a directory to store the Dockerfile.

```
mkdir wordpress
cd wordpress
```

Create the Dockerfile.

```
vi Dockerfile
```

## **🔹 Step 2 — Write the Dockerfile**

Paste the following content into the Dockerfile.

```
FROM ubuntu:26.04

LABEL maintainer="Vyomanant Academy"
LABEL description="Custom WordPress Image with Ubuntu, Apache and PHP"

# Install Apache, PHP and required extensions
RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y \
    apache2 \
    php \
    libapache2-mod-php \
    php-mysql \
    php-curl \
    php-gd \
    php-mbstring \
    php-xml \
    php-zip \
    php-intl \
    curl \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Download and extract the latest stable WordPress
RUN curl -fsSL https://wordpress.org/latest.tar.gz -o /tmp/wordpress.tar.gz && \
    tar -xzf /tmp/wordpress.tar.gz -C /tmp && \
    cp -R /tmp/wordpress/. /var/www/html/ && \
    rm -rf /tmp/wordpress /tmp/wordpress.tar.gz

# Configure Apache and WordPress permissions
RUN rm -f /var/www/html/index.html && \
    chown -R www-data:www-data /var/www/html && \
    a2enmod rewrite

# Set the working directory
WORKDIR /var/www/html

# Expose HTTP port
EXPOSE 80

# Start Apache in foreground mode
CMD ["apache2ctl", "-D", "FOREGROUND"]
```

Save and exit the file.

### **📖 Understand the Dockerfile Instructions**

| Instruction | Purpose                                       |
| ----------- | --------------------------------------------- |
| `FROM`      | Defines the base operating system image       |
| `LABEL`     | Adds image metadata                           |
| `RUN`       | Executes commands during the image build      |
| `WORKDIR`   | Sets the working directory                    |
| `EXPOSE`    | Documents the application port                |
| `CMD`       | Defines the default container startup command |

### **📖 Understand the Installed Packages**

| Package              | Purpose                             |
| -------------------- | ----------------------------------- |
| `apache2`            | HTTP web server                     |
| `php`                | PHP application runtime             |
| `libapache2-mod-php` | Integrates PHP with Apache          |
| `php-mysql`          | Enables MySQL database connectivity |
| `php-curl`           | Supports external HTTP requests     |
| `php-gd`             | Supports image processing           |
| `php-mbstring`       | Supports multibyte characters       |
| `php-xml`            | Supports XML processing             |
| `php-zip`            | Supports ZIP archives               |
| `php-intl`           | Supports internationalization       |
| `curl`               | Downloads WordPress                 |
| `ca-certificates`    | Enables trusted HTTPS connections   |

**Technical Note:** Generic PHP package names are intentionally used instead of hardcoding `php8.5` for every package. Ubuntu 26.04 LTS supplies PHP 8.5 through its repositories.

PHP-FPM is not required in this architecture because Apache uses `libapache2-mod-php` to execute PHP applications.

## **🔹 Step 3 — Build the Docker Image**

```
docker build -t vyomanant-wordpress:v1 .
```

### **Command Explanation**

| Parameter        | Purpose                            |
| ---------------- | ---------------------------------- |
| `docker build`   | Builds a Docker image              |
| `-t`             | Assigns an image name and tag      |
| `vyomanant-wordpress` | Image name                         |
| `v1`             | Image tag                          |
| `.`              | Current directory as build context |

Verify the newly created image.

```
docker images
```

**Expected:**

```
REPOSITORY        TAG
vyomanant-wordpress    v1
ubuntu            26.04
```

The Ubuntu base image may not appear separately depending on the Docker builder and image store being used.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🌐 Task 2 — Configure Docker Networking and Storage**

## **🔹 Step 4 — Create a Custom Docker Bridge Network**

```
docker network create --driver bridge vyomanant-bridge
```

Verify the network.

```
docker network ls
```

**Expected:**

```
NETWORK ID     NAME          DRIVER    SCOPE
xxxxxxxxxxxx   vyomanant-bridge   bridge    local
```

**Why It Matters:** Containers connected to a user-defined bridge network can communicate with each other using their container names.

## **🔹 Step 5 — Create a Docker Volume**

Create a named volume to store the MySQL database files.

```
docker volume create mysql-data
```

Verify the volume.

```
docker volume ls
```

**Expected:**

```
DRIVER    VOLUME NAME
local     mysql-data
```

**Why It Matters:** Docker volumes allow database files to survive the removal and recreation of a container.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🐬 Task 3 — Deploy the MySQL Database**

## **🔹 Step 6 — Launch the MySQL Container**

Use the official MySQL 8.4 LTS Docker image.

```
docker run -d --network vyomanant-bridge --name mysql \
-e MYSQL_DATABASE=wordpress \
-e MYSQL_USER=admin \
-e MYSQL_PASSWORD='WpLab@2026_DB' \
-e MYSQL_ROOT_PASSWORD='MySQL@2026_Root' \
-v mysql-data:/var/lib/mysql \
mysql:8.4
```

### **MySQL Configuration**

| Parameter         | Value             |
| ----------------- | ----------------- |
| Container Name    | `mysql`           |
| Docker Image      | `mysql:8.4`       |
| Database Name     | `wordpress`       |
| Database Username | `admin`           |
| Database Password | `WpLab@2026_DB`   |
| Root Password     | `MySQL@2026_Root` |
| Network           | `vyomanant-bridge`     |
| Volume            | `mysql-data`      |
| Database Port     | `3306`            |

**Security Note:** These are demonstration credentials for an isolated training environment. Do not reuse them in production or commit real credentials to GitHub.

Verify the container.

```
docker ps
docker logs mysql
```

**Expected:** MySQL should eventually report that it is ready to accept connections on port `3306`.

```
ready for connections
```

MySQL may take a few moments to initialize the database.

## **🔹 Step 7 — Verify the MySQL Database**

Connect to MySQL using the application database user.

```
docker exec -it mysql mysql -u admin -p
```

Enter the database password when prompted.

```
WpLab@2026_DB
```

Execute the following SQL command.

```
SHOW DATABASES;
```

**Expected:**

```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| performance_schema |
| wordpress          |
+--------------------+
```

Exit the MySQL console.

```
exit;
```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🌐 Task 4 — Deploy the WordPress Container**

## **🔹 Step 8 — Launch the WordPress Container**

```
docker run -d --network vyomanant-bridge --name wordpress \
-p 80:80 \
vyomanant-wordpress:v1
```

### **Command Explanation**

| Parameter           | Purpose                                      |
| ------------------- | -------------------------------------------- |
| `-d`                | Runs the container in detached mode          |
| `--network`         | Connects the container to the custom network |
| `--name`            | Assigns a container name                     |
| `-p 80:80`          | Maps EC2 port 80 to container port 80        |
| `vyomanant-wordpress:v1` | Custom Docker image                          |

Verify both containers.

```
docker ps
```

**Expected:**

```
CONTAINER ID   IMAGE               STATUS    PORTS                 NAMES
xxxxxxxxxxxx   vyomanant-wordpress:v1   Up        0.0.0.0:80->80/tcp    wordpress
xxxxxxxxxxxx   mysql:8.4           Up        3306/tcp, 33060/tcp    mysql
```

**Observation:** Only the WordPress container publishes a port to the EC2 instance. MySQL remains accessible through the internal Docker network.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🌍 Task 5 — Configure WordPress Using the Browser**

## **🔹 Step 9 — Access the WordPress Application**

Open your browser and enter the EC2 Public IP address.

```
http://<EC2-PUBLIC-IP>
```

**Expected:** The WordPress installation page should appear.

1. Select your preferred language.
2. Click Continue.
3. Click Let's go!

## **🔹 Step 10 — Configure the Database Connection**

Enter the following database connection details.

| Field         | Value           |
| ------------- | --------------- |
| Database Name | `wordpress`     |
| Username      | `admin`         |
| Password      | `WpLab@2026_DB` |
| Database Host | `mysql`         |
| Table Prefix  | `wp_`           |

Click **Submit**, followed by **Run the installation**.

### **🧠 Why Do We Use&#x20;**`mysql`**&#x20;Instead of&#x20;**`localhost`**?**

```
WordPress Container
        │
        │ Database Host: mysql
        │
        ▼
Docker Internal DNS
        │
        │ Resolves mysql container IP
        ▼
MySQL Container : 3306
```

Both containers are connected to the `vyomanant-bridge` network.

Docker provides internal DNS resolution, allowing WordPress to communicate with MySQL using its container name.

**Do not use&#x20;**`localhost`**&#x20;as the database hostname.** Inside the WordPress container, `localhost` refers to the WordPress container itself.

## **🔹 Step 11 — Complete the WordPress Installation**

Enter the following example details.

| Field                    | Example Value                           |
| ------------------------ | --------------------------------------- |
| Site Title               | Vyomanant Academy Blog                  |
| Username                 | `wpadmin`                               |
| Password                 | Generate a strong temporary password    |
| Email                    | `admin@example.com`                     |
| Search Engine Visibility | Check the option to discourage indexing |

Click **Install WordPress**.

After installation, click **Log In** and enter your WordPress administrator credentials.

**Expected:** The WordPress administration dashboard should appear.

## **Application URLs**

| Page                     | URL                                   |
| ------------------------ | ------------------------------------- |
| WordPress Website        | `http://<EC2-PUBLIC-IP>`              |
| Administration Dashboard | `http://<EC2-PUBLIC-IP>/wp-admin`     |
| Login Page               | `http://<EC2-PUBLIC-IP>/wp-login.php` |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🔎 Verification**

## **Verify the Installed Software Versions**

Check the operating system inside the WordPress container.

```
docker exec wordpress cat /etc/os-release
```

Check the PHP version.

```
docker exec wordpress php -v
```

Check the Apache version.

```
docker exec wordpress apache2 -v
```

Check the MySQL version.

```
docker exec mysql mysql --version
```

### **Expected Versions**

| Component | Expected Version                    |
| --------- | ----------------------------------- |
| Ubuntu    | 26.04 LTS                           |
| PHP       | 8.5.x                               |
| Apache    | 2.4.x                               |
| MySQL     | 8.4.x                               |
| WordPress | Latest stable release at build time |

## **Verify Container Networking**

```
docker network inspect vyomanant-bridge
```

Verify that both containers are connected to the network:

- `wordpress`
- `mysql`

Test DNS resolution from the WordPress container.

```
docker exec wordpress getent hosts mysql
```

**Expected Output Example:**

```
172.18.0.2    mysql
```

The actual IP address may be different in your environment.

## **Verify Database Persistence**

```
docker volume inspect mysql-data
```

Verify that the named volume exists and is used by the MySQL container.

```
docker inspect mysql
```

Check the `Mounts` section for the `mysql-data` volume.

## **Lab Completion Checklist**

| Verification          | Expected Result            |
| --------------------- | -------------------------- |
| Custom Docker image   | `vyomanant-wordpress:v1` exists |
| WordPress container   | Running                    |
| MySQL container       | Running                    |
| Docker bridge network | Both containers connected  |
| Docker volume         | `mysql-data` mounted       |
| Container DNS         | MySQL hostname resolves    |
| Database connection   | Successful                 |
| WordPress Website     | Accessible                 |
| WordPress Dashboard   | Accessible                 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🛠️ Troubleshooting**

| Issue                                            | Possible Cause                    | Solution                                           |
| ------------------------------------------------ | --------------------------------- | -------------------------------------------------- |
| Docker build fails                               | Internet or repository issue      | Verify internet connectivity and retry the build   |
| Error establishing a database connection         | Incorrect hostname or credentials | Use `mysql` as the hostname and verify credentials |
| MySQL container exits                            | Database initialization failure   | Run `docker logs mysql`                            |
| Port already allocated                           | Port 80 is already occupied       | Check `docker ps` and `sudo ss -tulpn`             |
| Website not accessible                           | Security Group blocks HTTP        | Allow port 80 from your public IP                  |
| Permission denied while creating `wp-config.php` | Incorrect Apache file permissions | Verify ownership and permissions                   |

## **Check Container Status**

```
docker ps -a
```

## **Check Application Logs**

```
docker logs wordpress
```

## **Check Database Logs**

```
docker logs mysql
```

## **Verify Network Connectivity**

```
docker exec wordpress getent hosts mysql
```

## **Correct WordPress File Permissions**

Execute this command only if the WordPress installation reports a file permission issue.

```
docker exec wordpress chown -R www-data:www-data /var/www/html
```

## **Rebuild the Image Using Updated Dependencies**

If the existing image contains outdated packages or WordPress files, rebuild it using:

```
docker build --pull --no-cache -t vyomanant-wordpress:v1 .
```

- `--pull` checks for a newer base image.
- `--no-cache` installs packages and downloads WordPress without reusing cached build layers.

Rebuilding the image does not automatically update an already-running container.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **📝 Hands-On Assignments**

## **Assignment 1 — Understand Database Persistence**

Create a sample blog post using the WordPress dashboard.

Stop and restart the MySQL container.

```
docker stop mysql
docker start mysql
```

Wait for MySQL initialization to finish and refresh the WordPress website.

**Expected:** The previously created blog post should still be available.

## **Assignment 2 — Explore the WordPress Container**

Access the WordPress container.

```
docker exec -it wordpress bash
```

Explore the application files.

```
pwd
ls
ls /var/www/html
cat /etc/os-release
php -v
```

Exit the container.

```
exit
```

**Objective:** Understand how the operating system, application runtime, web server, and application files coexist inside a Docker container.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🔐 Production Best Practices**

| Lab Configuration                | Production Recommendation                     |
| -------------------------------- | --------------------------------------------- |
| HTTP                             | HTTPS with TLS certificates                   |
| Demonstration passwords          | Docker secrets or a secrets manager           |
| WordPress files in container     | Persistent storage for application data       |
| Latest WordPress tarball         | Pin a tested release and verify its integrity |
| Base image version tag           | Pin tested image digests                      |
| MySQL container                  | Managed database or properly secured database |
| Manual container deployment      | Docker Compose or Kubernetes                  |
| Manual image build               | Automated CI/CD pipeline                      |
| No vulnerability scanning        | Trivy or Docker Scout                         |
| Broad application file ownership | Least-privilege file permissions              |

**Important:** This lab is designed for learning Docker fundamentals, not for production hosting. The MySQL database uses persistent storage, but WordPress uploads, plugins, themes, and configuration are stored in the WordPress container's writable layer and may be lost when that container is removed.

HTTP is used for simplicity. Use HTTPS and securely managed credentials in a production environment.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🧹 Cleanup**

## **Step 1 — Stop the Containers**

```
docker stop wordpress mysql
```

## **Step 2 — Remove the Containers**

```
docker rm wordpress mysql
```

## **Step 3 — Remove the Docker Network**

```
docker network rm vyomanant-bridge
```

## **Step 4 — Remove the Docker Volume**

**Warning:** Removing the volume permanently deletes the WordPress database, including posts, users, and application settings.

```
docker volume rm mysql-data
```

## **Step 5 — Remove the Custom Docker Image**

```
docker rmi vyomanant-wordpress:v1
```

## **Step 6 — Verify Cleanup**

```
docker ps -a
docker images
docker network ls
docker volume ls
```

Confirm that the lab-created containers, network, volume, and custom image have been removed.

The downloaded Ubuntu and MySQL images can remain available for future labs.

If the EC2 instance was created exclusively for this lab, terminate it after completing the exercise to avoid unnecessary AWS charges.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🧠 Key Takeaways**

- Dockerfiles automate the creation of custom Docker images.
- Ubuntu 26.04 LTS provides a modern operating system foundation.
- Apache and PHP work together to serve WordPress applications.
- Application and database containers can operate independently.
- Docker bridge networks provide internal DNS resolution.
- Docker volumes provide persistent database storage.
- Port mapping enables external application access.
- Database ports do not need to be exposed publicly when containers communicate through an internal network.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **📚 Official Documentation**

- [Ubuntu 26.04 LTS Release Notes](https://github.com/ubuntu/ubuntu-release-notes/tree/main/docs/26.04?utm_source=chatgpt.com)
- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/?utm_source=chatgpt.com)
- [Official Ubuntu Docker Image](https://hub.docker.com/_/ubuntu?utm_source=chatgpt.com)
- [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/?utm_source=chatgpt.com)
- [Docker Build Reference](https://docs.docker.com/reference/cli/docker/buildx/build/?utm_source=chatgpt.com)
- [Docker Bridge Networking](https://docs.docker.com/engine/network/drivers/bridge/?utm_source=chatgpt.com)
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/?utm_source=chatgpt.com)
- [Official MySQL Docker Image](https://hub.docker.com/_/mysql?utm_source=chatgpt.com)
- [MySQL 8.4 Documentation](https://dev.mysql.com/doc/refman/8.4/en/?utm_source=chatgpt.com)
- [WordPress Requirements](https://wordpress.org/about/requirements/?utm_source=chatgpt.com)
- [WordPress and PHP Compatibility](https://make.wordpress.org/core/handbook/references/php-compatibility-and-wordpress-versions/?utm_source=chatgpt.com)
- [PHP Supported Versions](https://www.php.net/supported-versions.php?utm_source=chatgpt.com)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/2.4/?utm_source=chatgpt.com)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# **🎓 Lab Completion Summary**

After successfully completing this lab, you will have:

- ✅ Built a custom Docker image using Ubuntu 26.04 LTS.
- ✅ Installed Apache and PHP 8.5.
- ✅ Deployed the latest stable WordPress application.
- ✅ Deployed MySQL 8.4 LTS.
- ✅ Configured Docker bridge networking.
- ✅ Implemented persistent database storage.
- ✅ Established container-to-container communication.
- ✅ Accessed and configured WordPress from a browser.
- ✅ Performed application verification and troubleshooting.
- ✅ Safely cleaned up the lab resources.

**Technical Validation Note:** Software version compatibility has been checked against official documentation. The Docker build and deployment have not been executed against a live EC2 instance. Commands have intentionally been modernized, and the original architecture has been retained with additional database persistence and security improvements.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**VYOMANANT ACADEMY — Learn | Practice | Implement | Master**
