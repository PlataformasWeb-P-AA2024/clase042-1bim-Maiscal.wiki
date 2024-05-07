# UTILIZANDO COUCH COMO PRACTICA EN ESTA CLASE

Instalando por dos metodos couch db.
### PRIMER METODO
[Ubuntu - linux](https://vegastack.com/tutorials/how-to-install-couchdb-on-ubuntu-22-04/ )

Siguiendo los pasos del 1 al 5.
A excepción del paso 1 ya que en ese paso se utilizo el comando:

```sudo apt-get update```


### SEGUNDO METODO

[ubuntu - docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)

Siguiendo los pasos del link.

***


Una vez ya instalado el couch, por los dos medios utilizamos el del sistema instalado y el docker resien instalados.

Los siguientes comandos.



## COMANDOS UTILIZADOS DEL SISTEMA

Para levantar el couchdb del sistema utilizamos el 
```sudo service couchdb start```


Para ver el estado del servicio couch, utilizamos el comando:

```sudo service couchdb status```

Para parar el servicio couch, utilizamos el comando:
* sudo service couchdb stop


## UTILIZANDO DOCKER

Al utilizar docker utilizamos los siguientes codigos

Activarlo

```docker-compose start```

Pararlo

```docker-compose stop```