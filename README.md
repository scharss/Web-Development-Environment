# 🐳 Web Development Environment with Docker

A complete and optimized development environment for PHP applications with MySQL, ready to use with Docker. Perfect for developing applications that require QR codes, Excel handling, databases, and more.

## 🎯 What is this project for?

This project provides a **plug-and-play** development environment that includes:

- **🔧 PHP 8.2** with Apache optimized for development
- **🗄️ MySQL 8.0** with data persistence
- **⚙️ phpMyAdmin** for visual database management
- **📊 Pre-installed extensions** for QR codes, Excel, images, and more
- **🚀 Optimized configuration** for modern PHP applications

### 💼 Ideal use cases:

- ✅ **QR code** applications (registration, attendance, inventory)
- ✅ **School or business management** systems
- ✅ Applications with **Excel handling** (import/export data)
- ✅ **REST APIs** with MySQL database
- ✅ **Authentication and session** systems
- ✅ Applications with **image processing**

## 🛠️ Included Technologies

| Service | Version | Port |
|----------|---------|--------|
| **PHP** | 8.2 with Apache | 8080 |
| **MySQL** | 8.0 | 33061 |
| **phpMyAdmin** | Latest | 8081 |

### 📦 Pre-installed PHP extensions:

- `mysqli`, `pdo_mysql` - Database connections
- `gd` - Image processing and QR codes
- `zip` - Compressed file handling and Excel
- `mbstring` - Multibyte character support
- `intl` - Internationalization (dates, numbers)
- `exif` - Image metadata
- `opcache` - Performance cache
- `bcmath`, `soap`, `xml` - Math and web services

## 🐳 Docker Installation

The application uses Docker to work consistently across all platforms. Follow these instructions to install it on your system.

### Prerequisites

- [Docker](https://www.docker.com/products/docker-desktop/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included in Docker Desktop for Windows and Mac)
- At least 8GB of available RAM
- Approximately 10GB of disk space (varies depending on the models you download)

### 🪟 Windows Installation

1. **Install Docker Desktop**:
   - Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
   - Install WSL 2 if necessary (Windows 10/11):
     ```powershell
     wsl --install
     ```
   - Run the Docker Desktop installer and make sure the "Use WSL 2" option is selected
   - Restart your computer

### 🍎 macOS Installation

1. **Install Docker Desktop**:
   - Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)
   - Run the installer (make sure to select the correct version for your Mac: Intel or Apple Silicon)

### 🐧 Linux Installation

1. **Install Docker and Docker Compose**:
   - Ubuntu/Debian:
     ```bash
     sudo apt update
     sudo apt install docker.io docker-compose
     sudo systemctl enable --now docker
     ```
   - Fedora/RHEL/CentOS:
     ```bash
     sudo dnf install docker docker-compose
     sudo systemctl enable --now docker
     ```
   - Arch Linux:
     ```bash
     sudo pacman -S docker docker-compose
     sudo systemctl enable --now docker
     ```

2. **Add Your User to the Docker Group** (to use Docker without sudo):
   ```bash
   sudo usermod -aG docker $USER
   ```
   Log out and back in for the changes to take effect.

---

## 🚀 Quick Start

### Prerequisites:
- [Docker Desktop](https://www.docker.com/products/docker-desktop) installed

### 1. Clone the repository:
```bash
git clone https://github.com/tu-usuario/php-docker-dev.git
cd php-docker-dev
```

### 2. Start the environment:
```bash
docker-compose up -d --build
```

### 3. Done! Access:
- 🌐 **Your application**: http://localhost:8080
- 💾 **phpMyAdmin**: http://localhost:8081
- 🗄️ **MySQL**: localhost:33061

## 🏗️ Project Structure

```
project/
├── docker-compose.yml    # Docker services configuration
├── php/
│   ├── Dockerfile        # Custom PHP image
│   └── php.ini           # Optimized PHP configuration
├── src/                  # 📁 Your PHP code goes here
│   └── index.php         # Example file
└── README.md
```

## 🔧 Database Configuration

### Default credentials:

```bash
# MySQL Configuration
Host: db                    # (inside Docker)
Host: localhost:33061       # (from your PC)
User: mi_usuario_db
Password: root
Database: mi_base_de_datos
Root user: root
Root password: miPassword1#
```

### Connection from PHP:
```php
<?php
// Example PDO connection
try {
    $pdo = new PDO('mysql:host=db;dbname=mi_base_de_datos', 'mi_usuario_db', 'root');
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    echo "✅ Successful connection to MySQL";
} catch(PDOException $e) {
    echo "❌ Error: " . $e->getMessage();
}
?>
```

## 📝 Development

### 1. Place your code:
Place all your PHP files in the `src/` folder:
```
src/
├── index.php
├── config/
├── includes/
└── your-application/
```

### 2. Install dependencies with Composer:
```bash
# Enter the container
docker-compose exec web bash

# Inside the container
composer install
composer require phpoffice/phpspreadsheet  # For Excel
composer require chillerlan/php-qr-code    # For QR codes
```

### 3. View real-time logs:
```bash
docker-compose logs -f web    # PHP/Apache logs
docker-compose logs -f db     # MySQL logs
```

## 🎛️ Useful Commands

### Container management:
```bash
# Check container status
docker-compose ps

# Stop everything
docker-compose down

# Rebuild after changes
docker-compose up -d --build

# Clean everything (DELETES DATA!)
docker-compose down -v
```

### Container access:
```bash
# Enter the web container (PHP)
docker-compose exec web bash

# Enter the MySQL container
docker-compose exec db mysql -u root -p
```

### Database backup:
```bash
# Export database
docker-compose exec db mysqldump -u root -p mi_base_de_datos > backup.sql

# Import database
docker-compose exec -T db mysql -u root -p mi_base_de_datos < backup.sql
```

## ⚡ Optimized Configuration

### Increased limits for development:
- **Memory limit**: 512MB
- **Upload max**: 128MB
- **Post max**: 128MB
- **Execution time**: 120 seconds
- **Timezone**: America/Bogota

### To change settings:
Edit `php/php.ini` and rebuild:
```bash
docker-compose up -d --build
```

## 🌍 For Production

For production use, modify in `php/php.ini`:
```ini
error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT
display_errors = Off
display_startup_errors = Off
opcache.validate_timestamps = 0
```

## 🤝 Contribute

1. Fork the project
2. Create your branch: `git checkout -b feature/new-feature`
3. Commit: `git commit -m 'Add new feature'`
4. Push: `git push origin feature/new-feature`
5. Open a Pull Request

## 📜 License

This project is under the MIT License. See `LICENSE` for more details.

⭐ **If you like this project, give it a star!** ⭐

---

---

# Versión en Español

# 🐳 Entorno de Desarrollo Web con Docker

Un entorno de desarrollo completo y optimizado para aplicaciones PHP con MySQL, listo para usar con Docker. Perfecto para desarrollar aplicaciones que requieren códigos QR, manejo de Excel, bases de datos y más.

## 🎯 ¿Para qué sirve este proyecto?

Este proyecto proporciona un entorno de desarrollo **plug-and-play** que incluye:

- **🔧 PHP 8.2** con Apache optimizado para desarrollo
- **🗄️ MySQL 8.0** con persistencia de datos
- **⚙️ phpMyAdmin** para gestión visual de bases de datos
- **📊 Extensiones pre-instaladas** para QR codes, Excel, imágenes y más
- **🚀 Configuración optimizada** para aplicaciones modernas PHP

### 💼 Casos de uso ideales:

- ✅ Aplicaciones de **códigos QR** (registro, asistencia, inventario)
- ✅ Sistemas de **gestión escolar** o empresarial
- ✅ Aplicaciones con **manejo de Excel** (importar/exportar datos)
- ✅ **APIs REST** con base de datos MySQL
- ✅ Sistemas de **autenticación y sesiones**
- ✅ Aplicaciones con **procesamiento de imágenes**

## 🛠️ Tecnologías Incluidas

| Servicio | Versión | Puerto |
|----------|---------|--------|
| **PHP** | 8.2 con Apache | 8080 |
| **MySQL** | 8.0 | 33061 |
| **phpMyAdmin** | Latest | 8081 |

### 📦 Extensiones PHP pre-instaladas:

- `mysqli`, `pdo_mysql` - Conexión a bases de datos
- `gd` - Procesamiento de imágenes y códigos QR
- `zip` - Manejo de archivos comprimidos y Excel
- `mbstring` - Soporte para caracteres multibyte
- `intl` - Internacionalización (fechas, números)
- `exif` - Metadatos de imágenes
- `opcache` - Cache de rendimiento
- `bcmath`, `soap`, `xml` - Matemáticas y servicios web

## 🐳 Docker Installation

The application uses Docker to work consistently across all platforms. Follow these instructions to install it on your system.

### Prerequisites

- [Docker](https://www.docker.com/products/docker-desktop/)
- [Docker Compose](https://docs.docker.com/compose/install/) (included in Docker Desktop for Windows and Mac)
- At least 8GB of available RAM
- Approximately 10GB of disk space (varies depending on the models you download)

### 🪟 Windows Installation

1. **Install Docker Desktop**:
   - Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
   - Install WSL 2 if necessary (Windows 10/11):
     ```powershell
     wsl --install
     ```
   - Run the Docker Desktop installer and make sure the "Use WSL 2" option is selected
   - Restart your computer

### 🍎 macOS Installation

1. **Install Docker Desktop**:
   - Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)
   - Run the installer (make sure to select the correct version for your Mac: Intel or Apple Silicon)

### 🐧 Linux Installation

1. **Install Docker and Docker Compose**:
   - Ubuntu/Debian:
     ```bash
     sudo apt update
     sudo apt install docker.io docker-compose
     sudo systemctl enable --now docker
     ```
   - Fedora/RHEL/CentOS:
     ```bash
     sudo dnf install docker docker-compose
     sudo systemctl enable --now docker
     ```
   - Arch Linux:
     ```bash
     sudo pacman -S docker docker-compose
     sudo systemctl enable --now docker
     ```

2. **Add Your User to the Docker Group** (to use Docker without sudo):
   ```bash
   sudo usermod -aG docker $USER
   ```
   Log out and back in for the changes to take effect.

---

## 🚀 Instalación Rápida

### Requisitos previos:
- [Docker Desktop](https://www.docker.com/products/docker-desktop) instalado

### 1. Clonar el repositorio:
```bash
git clone https://github.com/tu-usuario/php-docker-dev.git
cd php-docker-dev
```

### 2. Iniciar el entorno:
```bash
docker-compose up -d --build
```

### 3. ¡Listo! Accede a:
- 🌐 **Tu aplicación**: http://localhost:8080
- 💾 **phpMyAdmin**: http://localhost:8081
- 🗄️ **MySQL**: localhost:33061

## 🏗️ Estructura del Proyecto

```
proyecto/
├── docker-compose.yml    # Configuración de servicios Docker
├── php/
│   ├── Dockerfile       # Imagen PHP personalizada
│   └── php.ini          # Configuración PHP optimizada
├── src/                 # 📁 Aquí va tu código PHP
│   └── index.php        # Archivo de ejemplo
└── README.md
```

## 🔧 Configuración de Base de Datos

### Credenciales por defecto:

```bash
# Configuración de MySQL
Host: db                    # (dentro de Docker)
Host: localhost:33061       # (desde tu PC)
Usuario: mi_usuario_db
Contraseña: root
Base de datos: mi_base_de_datos
Usuario root: root
Contraseña root: miPassword1#
```

### Conexión desde PHP:
```php
<?php
// Ejemplo de conexión PDO
try {
    $pdo = new PDO('mysql:host=db;dbname=mi_base_de_datos', 'mi_usuario_db', 'root');
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    echo "✅ Conexión exitosa a MySQL";
} catch(PDOException $e) {
    echo "❌ Error: " . $e->getMessage();
}
?>
```

## 📝 Desarrollo

### 1. Colocar tu código:
Coloca todos tus archivos PHP en la carpeta `src/`:
```
src/
├── index.php
├── config/
├── includes/
└── tu-aplicacion/
```

### 2. Instalar dependencias con Composer:
```bash
# Entrar al contenedor
docker-compose exec web bash

# Dentro del contenedor
composer install
composer require phpoffice/phpspreadsheet  # Para Excel
composer require chillerlan/php-qr-code    # Para códigos QR
```

### 3. Ver logs en tiempo real:
```bash
docker-compose logs -f web    # Logs de PHP/Apache
docker-compose logs -f db     # Logs de MySQL
```

## 🎛️ Comandos Útiles

### Administración de contenedores:
```bash
# Ver estado de contenedores
docker-compose ps

# Detener todo
docker-compose down

# Reconstruir después de cambios
docker-compose up -d --build

# Limpiar todo (¡ELIMINA DATOS!)
docker-compose down -v
```

### Acceso a contenedores:
```bash
# Entrar al contenedor web (PHP)
docker-compose exec web bash

# Entrar al contenedor de MySQL
docker-compose exec db mysql -u root -p
```

### Backup de base de datos:
```bash
# Exportar base de datos
docker-compose exec db mysqldump -u root -p mi_base_de_datos > backup.sql

# Importar base de datos
docker-compose exec -T db mysql -u root -p mi_base_de_datos < backup.sql
```

## ⚡ Configuración Optimizada

### Límites aumentados para desarrollo:
- **Memory limit**: 512MB
- **Upload max**: 128MB
- **Post max**: 128MB
- **Execution time**: 120 segundos
- **Timezone**: America/Bogota

### Para cambiar configuraciones:
Edita `php/php.ini` y reconstruye:
```bash
docker-compose up -d --build
```

## 🌍 Para Producción

Para usar en producción, modifica en `php/php.ini`:
```ini
error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT
display_errors = Off
display_startup_errors = Off
opcache.validate_timestamps = 0
```

## 🤝 Contribuir

1. Fork del proyecto
2. Crea tu rama: `git checkout -b feature/nueva-funcionalidad`
3. Commit: `git commit -m 'Agregar nueva funcionalidad'`
4. Push: `git push origin feature/nueva-funcionalidad`
5. Abre un Pull Request

## 📜 Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para más detalles.


⭐ **¡Si te gusta este proyecto, dale una estrella!** ⭐


; Para producción cambiar a:
error_reporting = E_ALL & ~E_DEPRECATED & ~E_STRICT
display_errors = Off
display_startup_errors = Off
opcache.validate_timestamps = 0
