# WordPress Deployment using EC2

## Introduction

This project demonstrates how to deploy a WordPress website on an Amazon EC2 instance using the LAMP stack (Linux, Apache, MySQL, PHP). The deployment includes database configuration, WordPress installation, admin access, and FTP configuration for theme management.
This project showcases hands-on experience with cloud infrastructure, web server configuration, database management, and application deployment.

![alt text](<Screenshot 2026-03-02 173617.png>)
---

## Project Objective
- Deploy WordPress on an EC2 instance
- Configure LAMP stack
- Create and connect MySQL database
- Configure permissions properly
- Enable FTP for theme installation

---

## Technologies Used
- Amazon EC2
- Linux (Amazon Linux)
- Apache Web Server
- MySQL
- PHP 8.5
- WordPress
- vsFTP (FTP Server)

---

# Step-by-Step Implementation

## Step 1: Install LAMP Stack
Installed Apache, MySQL, and PHP packages on EC2.

Installed MySQL connector:

```bash
sudo yum install php8.5-mysqlnd.x86_64
```

---

## Step 2: Download and Extract WordPress
Navigate to Apache root directory:

```bash
cd /var/www/html
```

Download WordPress:

```bash
sudo wget https://wordpress.org/latest.tar.gz
```

Extract the package:

```bash
tar -xvzf latest.tar.gz
```

---

## Step 3: Verify Application
Access WordPress from browser:

```
http://<public-ip>/wordpress
```

WordPress installation page appears successfully.

---

## Step 4: Create Database
Login to MySQL:

```bash
mysql -u root -p
```

Create database:

```sql
create database wordpressdb;
```

---

## Step 5: Configure WordPress Setup
Provide database details:

- Database Name: wordpressdb
- Username: root
- Password: root
- Database Host: localhost

Click Submit.

---

## Step 6: Grant Permissions to WordPress Directory

```bash
sudo chmod -R 777 wordpress
* go to ec2-user(~)
sudo chown -R apache:apache /var/www/html/wordpress/

```

This allows Apache to access and manage WordPress files.

---

## Step 7: WordPress Site Configuration
Fill in site details:

- Site Title: TechBlog
- Username: root
- Password: root
- Email: t@gmail.com

Click Install WordPress.
![alt text](<Screenshot 2026-03-02 170421.png>)

---

## Step 8: Verify Database Tables
After installation, verify tables:

```bash
mysql -u root -p
```

Show databases and tables to confirm WordPress schema is created.

---

## Step 9: Login to Website
Access:

```
http://<public-ip>/wordpress/wp-admin
```

Login credentials:

- Username: root
- Password: root

Dashboard loads successfully.

---

## Step 10: Create a New Post
Navigate to:

Dashboard → Posts → Add New Post

Published sample blog post successfully.
![alt text](<Screenshot 2026-03-02 171954.png>)

---

## Step 11: Add User to Apache Group

```bash
gpasswd -a apache apache
```



---

# Key Features
- Complete WordPress deployment on EC2
- LAMP stack configuration
- Database creation and integration
- Admin dashboard access
- FTP-based theme installation

---

# Advantages of This Deployment
- Full control over server
- Customizable configuration
- Real-world hosting setup experience
- Demonstrates Linux server management skills


---

# Conclusion
This project successfully demonstrates WordPress deployment using EC2 with full LAMP stack configuration. The implementation includes database setup, application configuration, permission handling, and FTP-based theme management.

The project reflects strong understanding of cloud infrastructure, Linux administration, and web application hosting.

---

