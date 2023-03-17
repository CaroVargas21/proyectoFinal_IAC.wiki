### Taller Docker
## Taller 1 Objetivo: Contar con las herramientas para iniciar el proceso de creación, subir y correr imágenes de dockers.
#### Crear una nueva cuenta GitHub

Existen tres tipos de cuentas: Free, Team y Enterprise. Se puede consultar aquí: https://github.com/pricing

<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/Git1.png"alt="" width="50%" height="26%">
</p>
<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/Git2.png"alt="" width="50%" height="26%">
</p>

#### Crear una cuenta en DockerHub

Existen cuatro tipos de cuentas: Personal, Pro, Team y Business. Se puede consultar aquí: https://www.docker.com/pricing/

<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/Docker1.png"alt="" width="50%" height="26%">
</p>

#### Creación de repositorio

Dar clic en *New* 

<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/Repositorio0.png"alt="" width="50%" height="26%">
</p>

Poner el titulo del proyecto en este caso se le agrego el IAC correspondiente a (Código basado en infraestructura) y la descripción del proyecto.

<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/Repositorio1.png"alt="" width="50%" height="26%">
</p>
<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/Repositorio2.png"alt="" width="50%" height="26%">
</p>

Para crear la rama en *code* 
<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/Rama1.png"alt="" width="50%" height="26%">
</p>

#### Configuración de llaves SSH

Para poder conectar todo a la máquina local es necesario crear una llave, por tanto, se ejecuta de manera local:

```bash
    Ubuntu:~$ ssh-keygen

    /home/ubuntu/.ssh/id_rsa
    Your identification has been saved in /home/ubuntu/.ssh/id_rsa
    Your public key has been saved in /home/ubuntu/.ssh/id_rsa.pub

    Ubuntu:~$ cat ~/.ssh/id_rsa.pub

AASDAB3NzaC1yc2EAAAADAQABAAABgQDCxtlKq4Lbe+4GM/NyB39h3hIaZay3NJE5d/pkO7xdBpcEmqgj1MItuhExKwjrYJ7UGhLckh3Kdst3u8F1DV47OQZbjAAr7+1Cp1dmBwvnKsjiHO5A9lBm8O3bJX5kNxaxWoqqLBRG4cQHUGSKQLJYWp5cxV14HDKAHTY5546HFDGKtaSdt6zB/KDMfHtKFNu4umVMb/QGeF8B
```
<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/shh01.png"alt="" width="10%" height="26%">
</p>
<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/ssh02.png"alt="" width="50%" height="26%">
</p>

Se realiza un clonamiento en la máquina local del repositorio con la shell *./pushGit.sh "comment" "rama"* puede realizarlo.

```bash
read -p "Desea clonar el repositorio? escriba [<Y>] si es asi : " clone
  if [[ $clone =~ ^[Yy]$ ]]
  then
    git clone git@github.com:CaroVargas21/proyectoFinal_IAC.git
  fi
 ``` 
La ruta la puede obtener en:

<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/SHH.png"alt="" width="30%" height="20%">
</p>

Se realiza un tag en la rama para respaldar todo lo que suba desde este momento al proyecto.
Para hacer el tag puede ejecutar la shell >> *./pushGit.sh "comment" "rama"* 

```bash
  read -p "Desea tagear? si es asi marque [<Y>] : " tag
  
  if [[ $tag =~ ^[Yy]$ ]]; then
    echo "Te encuentras parado sobre la rama"; git status
    read -p "Desea seguir en esta rama? si es as� marque [<Y>] : " ramis
    if [[ $ramis =~ ^[Yy]$ ]]; then
      read -p "Escriba la nomenclatura del tag EJ: (v1.0) : " version
      git tag "$version" #vp min master
      read -p "Press [Enter] key to continue..." readEnterKey
      git pull --tags #Actualizar
	    git tag -l #listar
      read -p "Press [Enter] key to continue..." readEnterKey  
      git push origin "$version"
      git pull
```

## Taller 2 Objetivo: Automatizar instalación de docker y Docker-compose.

En el menú de sistemas operativos se agrego la sección 8, que contiene la instalación de Docker y Docker-compose.

```bash
- --------------------------------- -
-  Server Name: [LAPTOP-HTQF9LSI]       -
- --------------------------------- -
-  1.Cambiar nombre Servidor       -
- --------------------------------- -
-  2.Cambiar Particion Discos       -
- --------------------------------- -
-  3.Cambiar IP Servidor            -
- --------------------------------- -
-  4.Cambiar tabla de Host          -
- --------------------------------- -
-  5.Agregar Permisos de Firewall   -
- --------------------------------- -
-  6.Editar DNS Server              -
- --------------------------------- -
-  7.Configurar proxy               -
- --------------------------------- -
-  8.Instalacion de docker          -
- --------------------------------- -
-  E. Exit                          -
- --------------------------------- -
Enter your choice [1-8] : 8
```

El código interno de esta sección es:

```bash
# Ejecución
            echo "-----------------------------------------------------------------------------"
            echo "Inicia instalacion docker CE                                                 "
            echo "-----------------------------------------------------------------------------"
            read -p ">> Paso 1: Desea Instalar Docker (y/n)? " answer

            if [[ $answer =~ ^[Yy]$ ]]
                then
                    cd ~/

                    echo "-----------------------------------------------------------------------------"
                    echo "Instalación Prerequisitios"
                    echo "-----------------------------------------------------------------------------"
                    sudo apt-get update -y
                    sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
                    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add 
                    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable" -y
                    sudo apt update -y
                    apt-cache policy docker-ce -y
                    sudo apt install docker-ce -y

                    echo "-----------------------------------------------------------------------------"
                    echo "Verificar Version"
                    echo "-----------------------------------------------------------------------------"
                    docker --version

                    echo "-----------------------------------------------------------------------------"
                    echo "Iniciar docker con el sistema"
                    echo "-----------------------------------------------------------------------------"
                    sudo systemctl enable docker
                    sudo systemctl start docker
                    
                    echo "-----------------------------------------------------------------------------"
                    echo "Crear usuario de Docker"
                    echo "-----------------------------------------------------------------------------"
                    sudo adduser docker

                    
                    echo "-----------------------------------------------------------------------------"
                    echo "Agregar permisos usuario ubunutu al grupo Docker"
                    echo "-----------------------------------------------------------------------------"
                    user=$(whoami)
                    sudo usermod -G docker $user
                    grep $user /etc/group

                    echo "-----------------------------------------------------------------------------"
                    echo "folder docker"
                    echo "-----------------------------------------------------------------------------"
                    folder=/Images
                    sudo mkdir -p $folder/$user
                    sudo mkdir -p $folder/$user/Data
                    sudo chown -R $user:$user $folder/$user
                    sudo chown -R $user:$user $folder/$user/Data
                    ls -ltr $folder/

                    read -p "Press [Enter] key to continue..." readEnterKey

                    echo "-----------------------------------------------------------------------------"
                    echo "Inicia instalacion Docker Compose                                            "
                    echo "-----------------------------------------------------------------------------"

                    sudo mkdir -p /usr/local/bin
                    sudo curl -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

                    sudo chmod +x /usr/local/bin/docker-compose

                    echo "-----------------------------------------------------------------------------"
                    echo "Verificar docker-compose"
                    echo "-----------------------------------------------------------------------------"
                    sudo docker-compose --version

                    read -p "Press [Enter] key to continue..." readEnterKey


                    echo "-----------------------------------------------------------------------------"
                    echo "Fin instalacion Docker                                                       "
                    echo "-----------------------------------------------------------------------------"

                    read -p "Press [Enter] key to continue..." readEnterKey
            fi
            echo "-----------------------------------------------------------------------------"
            echo "Sin Ajustes!!"
            echo "-----------------------------------------------------------------------------"
                
            echo ---------- Fin del Script ----------------------------
            read -p "Press [Enter] key to continue..." readEnterKey
``` 
Para ver la versión:
```bash 
$ docker --version

Docker version 18.09.6, build 481bc77
```

Se creó el repositorio en DockerHub.
<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/Docker2.png"alt="" width="50%" height="26%">
</p>
Se inicia sesión en docker con *docker login* aquí se ingresa en usuario y la contraseña.

Para subir la aplicación se deben alistar los siguientes archivos (en el caso de que la imagen es de Python):
DockerFile
```bash 
# syntax=docker/dockerfile:1
FROM python:3.7-alpine
WORKDIR /code
ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0
RUN apk add --no-cache gcc musl-dev linux-headers
COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt
EXPOSE 5000
COPY . .
CMD ["flask", "run"]
```
docker-compose.yml

```bash
version: "2.2"
services:
  web:
    build: .
    ports:
      - "8000:5000"
  redis:
    image: "redis:alpine"
```
app.py
```bash
import time

import redis
from flask import Flask

app = Flask(__name__)
cache = redis.Redis(host='redis', port=6379)

def get_hit_count():
    retries = 5
    while True:
        try:
            return cache.incr('hits')
        except redis.exceptions.ConnectionError as exc:
            if retries == 0:
                raise exc
            retries -= 1
            time.sleep(0.5)

@app.route('/')
def hello():
    count = get_hit_count()
    return 'Hello World! I have been seen {} times.\n'.format(count)
```

requirements.txt

```bash
flask 
redis
```
Luego subimos la imagen de Docker: 

```bash
$docker compose up -d

Starting composetest_redis_1...
Starting composetest_web_1...
```
Construimos la imagen con:
```bash 
$docker build .
```
Para ver las aplicaciones en ejecución.

```bash
$docker compose ps

       Name                      Command               State           Ports       
-------------------------------------------------------------------------------------
composetest_redis_1   docker-entrypoint.sh redis ...   Up      6379/tcp            
composetest_web_1     flask run                        Up      0.0.0.0:8000->5000/tcp
```
Para ver las imágenes disponibles:
```bash
$docker image ls

REPOSITORY        TAG           IMAGE ID      CREATED        SIZE
composetest_web   latest        e2c21aa48cc1  1 days ago  93.8MB
redis             alpine        5b8fa9aa0e5b  5 weeks ago    27.5MB
python            3.4-alpine    84e6077c7ab6  2 days ago     82.5MB
```
Se tagea con: 
```bash 
docker tag python:3.7-alpine CaroVargas21/proyectoFinal_IAC:1.0.0
```
<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/tag_docker.png"alt="" width="50%" height="26%">
</p>
Para probar se utiliza una DB de oracle de la cual se extrae los puertos, el SID, la contraseña del archivo *docker-compose.yml*.

```bash
version: "3.4"
services:
  oracle-19c:
    image: doctorkirk/oracle-19c
    container_name: oracle-19c
    ports:
      - 1521:1521
    environment:
      - ORACLE_SID=STERLPRD
      - ORACLE_PWD=Banco123*
      - ORACLE_CHARACTERSET=AL32UTF8
    volumes:
      - ./oracle-data/oracle-19c/oradata:/opt/oracle/oradata
    restart: always

volumes:
  oracle-data:

```
<p align="center">
   <img src="https://github.com/CaroVargas21/proyectoFinal_IAC/blob/feature/RF1546/Imagenes/DB.png"alt="" width="50%" height="26%">
</p> 