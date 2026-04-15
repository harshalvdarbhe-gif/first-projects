# Static Website Deployment using GitHub & AWS EC2
## Project Overview
The project uses GitHub for version control and EC2 server for deployment. The repository is cloned on the server using Git.
---
#Tech Stack

* HTML, CSS (Free Template)
* Git & GitHub
* AWS EC2 (Linux Server)
  
**Project Workflow**
1. Downloaded a free CSS template
2. Created a GitHub repository and uploaded project files
3. Launched an AWS EC2 instance
4. Connected to EC2 using SSH
5. Cloned the repository using Git
6. Deployed the website on EC2
7. 
** Deployment Steps**
#1. Clone Repository on EC2
  git clone https://github.com/harshalvdarbhe-gif/first-projects.git
#2. Navigate to Project Folder
  cd first-projects
  cd first-projects/templatemo_604_christmas_piano
#3. Install nginx Server
  sudo apt-get update &  sudo apt-get upgrade -y
  sudo apt install nginx
#4. Copy Files to Web Server Directory
  sudo cp -r * /var/www/html/
# Restart nginx
  sudo systemctl restart nginx

** Output**
Access the website using:
http://65.2.167.200/       // when try and run project that time use ip add.

** Learning Outcome**
* Hands-on experience with AWS EC2
* GitHub repository management
* Using Git clone for deployment
* Hosting static websites on Linux server
* Basic web server setup (Apache)

---

## 📌 Future Improvements

* Use apache instead of nginx.
* Automate deployment using Jenkins.
* Add Docker containerization.
* Setup domain and HTTPS
  
** Author**
Harshal Darbhe

** Conclusion**
This project shows how to deploy a static website using GitHub and AWS EC2, which is a fundamental DevOps skill.
