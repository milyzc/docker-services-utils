# Implementación de Sonarqube 

Documentación: [Aquí](https://hub.docker.com/_/sonarqube)

## Configurar 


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
- https://github.com/SonarSource/docker-sonarqube/blob/master/example-compose-files/sq-with-postgres/docker-compose.yml
- https://github.com/heyValdemar/sonarqube-traefik-letsencrypt-docker-compose/blob/main/sonarqube-restore-database.sh