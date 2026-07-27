# Implementación de Vaultwarden 

Documentación: [Aquí](https://github.com/dani-garcia/vaultwarden/wiki)

Repositorio Github: [Aquí](https://github.com/dani-garcia/vaultwarden)

## Levantar contenedor vaulwarden
1. Crear los certificados y colocarlos en la carpeta [ssl](./ssl/) con los nombres: `cert.pem` y `cert.key`.

    i. Si no usa esos nombres para los certificados. En el archivo [nginx.conf](./nginx/nginx.conf) cambiar los nombres de los archivos:
    ```text
    # chequear nombres de certificados
            ssl_certificate /certs/cert.pem;
            ssl_certificate_key /certs/cert.key;
    ```
2. Verificar que este creada la carpeta [data](./data/) para ser usada como volumen de vaultwarden. 
3. La siguiente es la estructura de directorios antes de levantar los contenedores
    ```
    ├── .env
    ├── data
    ├── docker-compose.yml
    ├── nginx
    │   └── nginx.conf
    └── ssl
        ├── cert.key
        └── cert.pem
    ```
4. En el archivo [docker-compose.yml](./docker-compose.yml) cambiar, si desea puerto bindeado al host, por defecto esta el `443`.
    ```yml
        ports:
        - '443:443'
    ```
5. Verificar varible `DOMAIN` en [docker-compose.yml](./docker-compose.yml). 
    ```yml
        environment:
        TZ: America/Argentina/Buenos_Aires
        DOMAIN: 'https://vault.dominio.com/' 
    ```
6. Agregar en el `/etc/hosts` el dominio utilizado. Ej:
    ```text
    # vault
    127.0.0.1 vault.dominio.com
    ```
7. Configurar SMTP para envio de emails. Agregar en el archivo [.env](.env) el valor obtenido. Para más informacion de envio de mail [aquí](https://github.com/dani-garcia/vaultwarden/wiki/SMTP-configuration).
    ```sh
    # .env
    ORG_CREATION_USERS=test@xxx.at,test2@xxx.at # usuarios qu epuden crear organizaciones
    SMTP_HOST=smtp.gmail.com
    SMTP_PORT=465
    SMTP_SECURITY=force_tls
    SMTP_USERNAME=<mail para autenticarse en el smtp>
    SMTP_PASSWORD=<password de app>
    SMTP_FROM=<main from>
    ```
8. Levantar contenedor. Ejecutar en la ruta que contiene el `docker-compose.yml`
    ```sh
    docker network create vaultwarden_network
    docker-compose up -d
    ```
7. Navegar a [https://vault.dominio.com](https://vault.dominio.com). Tener en cuenta el puerto si fue cambiado en el paso 4.

## Configurar vaulwarden
1. Crear una nueva cuenta de usuario para acceder al vault pulsando en el botón `Create Account`, ingresar los valores correspondientes:
    ```
    Email Address: vaultwarden@mydomain.com 
    Name: Admin
    Master Password: *********
    Re-type Master Password: *********
    Master Password Hint (optional): Pista
    ```
2. Una vez creada la cuenta, loguearse y vera el [vaultwarden](./imgs/home-vaulwardem.png)
3. Crear la contraseña del admin. [Más info](https://github.com/dani-garcia/vaultwarden/wiki/Enabling-admin-page) con el siguiente comando. 
    ```sh
    # ejecutar desde el host
    docker exec -it vaultwarden /vaultwarden hash
    ```
    Actualizar el [.env](.env) con el ADMIN_TOKEN que devuelve.
    Si hace falta actualizar la varaible `ORG_CREATION_USERS`.
    ```sh
    # .env
    ORG_CREATION_USERS=test@xxx.at,test2@xxx.at
    ADMIN_TOKEN='TOKEN'
    SIGNUPS_ALLOWED=false # Inhabilita la creación de cuentas sin ser invitados
    ```
    Ejecutar
    ```sh
    docker-compose down && docker-compose up -d
    ```
4. Navegar a [https://vault.dominio.com/admin](./imgs/login-admin.png). Ingresar la password ingresada en el punto anterior.
5. En la tab `Users` puede invitar a usuarios nuevo


## Cambios en docker-compose o .env
Ejecutar
```sh
docker-compose down && docker-compose up -d
```

### Más info
- https://www.techaddressed.com/tutorials/vaultwarden-docker-compose/