# API
API RESTFULL
# La Buena Mesa API

API RESTful desarrollada con Laravel 12 y Eloquent ORM para la gestión digital del menú del restaurante "La Buena Mesa".

## Descripción

La aplicación funciona como un backend centralizado para administrar los elementos del menú del restaurante.

La API permite:

- Consultar los elementos del menú.
- Crear nuevos platillos.
- Consultar platillos individuales.
- Actualizar información de los platillos.
- Eliminar platillos.
- Filtrar platillos por categoría.
- Validar los datos recibidos.

La solución está diseñada para permitir futuras integraciones con aplicaciones móviles, sistemas de cocina, sistemas de punto de venta y plataformas web.

## Tecnologías utilizadas

- PHP 8.2
- Laravel 12
- Eloquent ORM
- MySQL
- Composer
- Postman
- Git / GitHub

## Requisitos

Antes de instalar el proyecto se necesita:

- PHP 8.2 o superior
- Composer
- MySQL
- Git

## Instalación

Clonar el repositorio:

```bash

git clone https://github.com/3smer4ld4/API
```

## Entrar al proyecto:

```
cd La_Wena_Mesa_API
```

## Instalar las dependencias:

```
composer install
```

## Copiar el archivo de configuración:

```
cp .env.example .env
```

En Windows también se puede copiar manualmente .env.example y renombrarlo como .env.

## Generar la clave de la aplicación:

```
php artisan key:generate
```

## Configuración de la base de datos

Crear una base de datos MySQL llamada:

```
la_buena_mesa
```

## Configurar el archivo .env:

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=la_buena_mesa
DB_USERNAME=root
DB_PASSWORD=tu_contraseña

## Ejecutar las migraciones:

```
php artisan migrate
```

## Ejecutar el proyecto

## Iniciar el servidor de Laravel:

```
php artisan serve
```

Por defecto estará disponible en:

http://127.0.0.1:8000

## Seeders

El proyecto incluye un seeder con datos de ejemplo para facilitar las pruebas.

Para ejecutar los seeders:

```bash
php artisan db:seed
