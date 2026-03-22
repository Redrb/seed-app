# Seed App

Este proyecto es solo un arquetipo base para crear otros proyectos. Sirve como punto de partida para nuevas aplicaciones construidas con Laravel 13 en el backend y Vue en el frontend.

Incluye Laravel Breeze, un starter kit ligero que proporciona la estructura inicial de autenticacion, incluyendo login, registro, recuperacion de contrasena y otras funcionalidades base para comenzar mas rapido.

## Stack

- Laravel 13
- Vue 3
- Laravel Breeze
- Inertia.js
- Vite

## Requerimientos

Para trabajar con este proyecto se recomienda contar con:

- PHP 8.3 o superior
- Composer 2
- Node.js 20 o superior
- npm
- MySQL
- Extensiones comunes de PHP para Laravel:
  - OpenSSL
  - PDO
  - Mbstring
  - Tokenizer
  - XML
  - Ctype
  - JSON
  - BCMath
  - Fileinfo

## Instalacion

1. Instalar las dependencias de PHP:

```bash
composer install
```

2. Instalar las dependencias de frontend:

```bash
npm install
```

3. Crear el archivo de entorno a partir del ejemplo:

```bash
cp .env.example .env
```

En Windows PowerShell tambien puedes usar:

```powershell
Copy-Item .env.example .env
```

4. Configurar las variables del archivo `.env`, especialmente las credenciales de base de datos para MySQL.

5. Generar la clave de la aplicacion:

```bash
php artisan key:generate
```

6. Ejecutar las migraciones:

```bash
php artisan migrate
```

## Ejecucion en local

Con el archivo `.env` ya configurado, levantar el proyecto en dos terminales distintas:

Terminal 1:

```bash
php artisan serve
```

Terminal 2:

```bash
npm run dev
```

## Notas

- El servidor de Laravel normalmente quedara disponible en `http://127.0.0.1:8000`
- `npm run dev` se encarga de compilar y servir los assets con Vite en modo desarrollo
