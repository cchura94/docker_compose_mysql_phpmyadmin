
1. Create `docker_mysql` folder
2. Enter thiss folder with `docker_mysql`
    ```bash
    cd docker_mysql
    ```
3. create `docker-compose.yml` file
    ```bash
    touch docker-compose.yml
    ```
4. update `docker-compose.yml`
    ```bash
    $ docker run -e --name=mySQL_test001 -d MYSQL_ROOT_PASSWORD=root1 mysql:latest
    ```
    ```yml
    services:
      servicio1_mysql:
        container_name: servicio1_mysql
        image: mysql:latest
        environment:
          MYSQL_ROOT_PASSWORD: root1
    ```
5. Run `docker-compose.yml`
    ```bash
    docker compose up
    ```

6. Add a new service:
    ```yml
    services:
      servicio1_mysql:
        container_name: servicio1_mysql
        image: mysql:latest
        environment:
          MYSQL_ROOT_PASSWORD: root1

      service2_phpmyadmin:  # New service 👈🏽
        container_name: service2_phpmyadmin
        image: phpmyadmin
        environment:
          PMA_HOST: servicio1_mysql # Use the name of the previous service ✅
          MYSQL_ROOT_PASSWORD: root1
        ports:
          - "7777:80"
        depends_on:
          - servicio1_mysql 
    ```

7. Run:
    ```bash
    docker compose up
    ```

8. Go to browser:
    ```
    http://localhost:7777
    ```