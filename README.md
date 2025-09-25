# Proyecto WordPress con Docker

Este proyecto utiliza Docker Compose para levantar un entorno de desarrollo con WordPress, MySQL y phpMyAdmin.

## Estructura del proyecto

- **docker-compose.yml**: Define los servicios de WordPress, MySQL y phpMyAdmin, así como los volúmenes y la red interna.

## Servicios

- **db**: Contenedor MySQL 8.0, puerto local 3307.
- **wordpress**: Contenedor WordPress, puerto local 8000.
- **phpmyadmin**: Herramienta de administración de MySQL, puerto local 8080.

## Cómo iniciar

```sh
docker-compose up -d
```

Accede a:
- WordPress: [http://localhost:8000](http://localhost:8000)
- phpMyAdmin: [http://localhost:8080](http://localhost:8080)

## Volúmenes

- **db_data**: Persistencia de datos de MySQL.
- **wp_data**: Persistencia de archivos de WordPress.

## Red

- **wordpress_network**: Red interna para comunicación entre servicios.