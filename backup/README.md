# Instalación de una pila LAMP en Ubuntu Server  
Vamos a instalar una pila LAMP en una instancia con Ubuntu Server.

## 1. Creación de la instancia EC2 en AWS
Dentro de la página de inicio de la consola de AWS nos iremos a EC2 y pulsaremos en el botón de lanzar instancia  

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/97e69d1d-62de-4a42-9fcf-db3ca5e47d3f" />  

## 2. Seleccionamos la imagen de Ubuntu, tipo de instancia t2.small  
  
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a88825ce-9508-4eb8-a496-000f15a94055" />  
  
## 3. Damos permiso al tráfico mediante ssh, http y https  
  
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/47091681-b4a8-4582-bc1b-c4a4f90f358d" />  
  
## 4. Podemos crear un par de claves o seleccionar la _vockey_ que proporciona AWS. En nuestro caso seleccionaremos vockey.  
  
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/898ee785-dd8c-4074-b760-d8fea53e5163" />  

## 5. Una vez creada la instancia, nos dirigimos a EC2 -> Direcciones IP elásticas y creamos una IP elástica. Una vez creada la asignamos a nuestra máquina.  

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0059c734-2921-4de4-8ab7-8b801d8650ff" />  


Nos tendrá que salir en el apartado IP elástica que está asignada correctamente:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/05f31c07-cc79-4168-8299-8d22be16c60b" />  

## 6. Instalación de la pila LAMP.
Para la instalación de la pila LAMP elaboraremos un script que contendrá todos los comandos necesarios para instalarlo todo:  

```
#!/bin/bash

# Configuramos el script para que se muestren los comandos
# y finalice cuando hay un error en la ejecución
set -ex

# Actualiza la lista de paquetes
apt update

# Actualizamos los paquetes del sistema operativo
apt upgrade -y

# Instalamos el servidor web Apache
apt install apache2 -y

# Copiamos nuestro archivo de configuración de VirtualHost
cp ../conf/000-default.conf /etc/apache2/sites-available

# Instalamos los paquetes necesarios para tener PHP
apt install php libapache2-mod-php php-mysql -y

# Habilitamos el módulo rewrite de Apache
a2enmod rewrite

# Reiniciamos el servicio de Apache
systemctl restart apache2

# Copiar el archivo php/index.php a /var/www/html
cp ../php/index.php /var/www/html

# Modificamos el propietario del diretoro /var/www/html
chown -R www-data:www-data /var/www/html

# Instalamos MySQL Server
apt install mysql-server -y
```

## Estructura de carpetas  
La estructura de carpetas del proyecto se ve de la siguiente manera:  

<img width="366" height="252" alt="image" src="https://github.com/user-attachments/assets/d1cde625-1f95-4d19-84c2-eed2104d8da0" />

### Directorio con los archivos de configuración
Este directorio contiene el archivo de configuración:  
<img width="665" height="372" alt="image" src="https://github.com/user-attachments/assets/0a640077-02d2-432c-946f-e791f4ec5fbd" />

### Directorio php
Contiene el index.php con la línea phpinfo() que muestra la información de PHP al introducir la IP elástica.  

<img width="205" height="140" alt="image" src="https://github.com/user-attachments/assets/4820792f-ba85-47b5-b000-4db5ed374394" />


### Directorio de Scripts
Este directorio incluye el install_lamp.sh que incluye todos los comandos de instalación y configuración mostrados anteriormente en el punto 6  

## 7. Si buscamos la IP elástica en el navegador nos encontrtaremos con la información de PHP como se ha asignado en los anteriores scripts:  

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4dbcc822-128f-4a8c-a9e8-6267f589eabb" />




