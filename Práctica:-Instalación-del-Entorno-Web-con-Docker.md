Servidor Web con Docker

1. Instalar Docker

`sudo apt update`

`sudo apt install -y docker.io`

`sudo systemctl enable --now docker`


2. Arrancar el servidor Nginx

`docker run -d -p 80:80 --name mi-servidor-web nginx`


3. Comprobar que funciona

`docker ps`

Navegador (http://localhost):
<img width="1920" height="1120" alt="image" src="https://github.com/user-attachments/assets/db0c2512-dd61-44aa-9075-9e7b2214d3d0" />

