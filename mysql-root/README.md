# MySQL con acceso root
Ver [docker-compose-mysql-root](./docker-compose-mysql-root.yml)
>>> Si se desea usar otra ruta como volumen u otro volumen reemplaza `vol-mysql-root` por lo correpondiente.

Ejecutar borrando volumen previo: 
```sh
(docker volume rm vol-mysql-root || true) && docker volume create vol-mysql-root && docker-compose -f docker-compose-mysql-root.yml up -d
```
Detener: 
```sh
docker-compose -f docker-compose-mysql-root.yml down
```