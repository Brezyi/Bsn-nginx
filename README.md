# Bsn-nginx
sudo docker pull wordpress:latest

sudo docker run -d -p 8080:80 --name wordpress wordpress:latest

sudo docker pull itzg/minecraft-server

sudo docker run -d -p 25565:25565 -e EULA=TRUE --name mc-server itzg/minecraft-server

sudo docker ps

------------------------------------------------------------------------------------
docker pull nginx
docker run -d --name mynginx -p 80:80 nginx
http://IP_der_Debian_VM/
mkdir ~/site-content
nano ~/site-content/index.html
h1Hallo von meinem eigenen Webserver!/h1

sudo docker run -d -p 80:80 --name nginx-server -v ~/site-content:/usr/share/nginx/html nginx:latest
