# Práctica: MySQL y phpMyAdmin con Docker

---

## 1. Título

Implementación de contenedores Docker para MySQL y phpMyAdmin con red personalizada utilizando Docker Desktop en Windows.

---

## 2. Tiempo de duración

50 minutos.

---

## 3. Fundamentos

Docker es una plataforma que permite crear y ejecutar aplicaciones dentro de contenedores. Estos contenedores son entornos aislados y ligeros que incluyen todo lo necesario para ejecutar una aplicación.

MySQL es un sistema de gestión de bases de datos relacional que permite almacenar información estructurada en tablas.

phpMyAdmin es una herramienta web que permite administrar bases de datos MySQL desde un navegador mediante una interfaz gráfica.

En esta práctica se utilizó una red personalizada llamada red-mysql, la cual permite la comunicación entre contenedores utilizando sus nombres como host.

---

## 4. Conocimientos previos

- Uso básico de terminal  
- Comandos básicos de Docker  
- Conceptos básicos de bases de datos  

---

## 5. Objetivos

- Crear contenedores con Docker  
- Configurar MySQL  
- Configurar phpMyAdmin  
- Crear una red personalizada  
- Conectar contenedores  
- Crear y administrar bases de datos  

---

## 6. Equipo necesario

- Computador con Windows  
- Docker Desktop instalado  
- Terminal (CMD o PowerShell)  
- Navegador web  

---

## 7. Material de apoyo

- https://docs.docker.com  
- https://dev.mysql.com/doc/  
- https://www.phpmyadmin.net/docs/  

---

## 8. Procedimiento

### Verificación del entorno

Se verificó que Docker no tenía imágenes ni contenedores previos.

```bash
docker image ls
```

---

### Paso 1: Crear red personalizada

Se crea una red en Docker llamada red-mysql.

```bash
docker network create red-mysql
```

Evidencia:

![Evidencia 1](image-1.png)

---

### Paso 2: Crear contenedor MySQL

Se crea el contenedor de MySQL con configuración inicial.

```bash
docker run -d --name mysql-container --network red-mysql -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=prueba_db -e MYSQL_USER=usuario -e MYSQL_PASSWORD=123456 mysql:8.0
```

Evidencia:

![Evidencia 2](image.png)

---

### Paso 3: Crear contenedor phpMyAdmin

Se crea el contenedor de phpMyAdmin conectado a MySQL.

```bash
docker run -d --name phpmyadmin-container --network red-mysql -e PMA_HOST=mysql-container -e MYSQL_ROOT_PASSWORD=root123 -p 8080:80 phpmyadmin/phpmyadmin
```

Evidencia:

![Evidencia 3](image-2.png)

---

### Paso 4: Verificar contenedores

Se verifica que los contenedores estén activos.

```bash
docker ps
```

Evidencia:

![Evidencia 4](image-3.png)

---

### Paso 5: Acceder a phpMyAdmin

Se accede desde el navegador:

http://localhost:8080  

Credenciales:  
Usuario: root  
Contraseña: root123  

Evidencia:

![Evidencia 5](image-4.png)

---

### Paso 6: Crear base de datos

Se crea la base de datos test_db desde phpMyAdmin.

Evidencia:

![Evidencia 6](image-5.png)

---

## 9. Resultados

- Se crearon contenedores correctamente  
- Se configuró la red personalizada  
- Se logró la comunicación entre servicios  
- phpMyAdmin funcionó correctamente  
- Se creó una base de datos  

---

## 10. Conclusiones

Docker permite crear entornos de desarrollo aislados y reproducibles de manera rápida.  
Las redes personalizadas facilitan la comunicación entre contenedores.  
phpMyAdmin simplifica la administración de bases de datos MySQL mediante una interfaz gráfica.

---

## Referencias (APA 7)

Docker Inc. (2024). Docker documentation. https://docs.docker.com  

Oracle Corporation. (2024). MySQL 8.0 reference manual. https://dev.mysql.com/doc/  

phpMyAdmin Team. (2024). phpMyAdmin documentation. https://www.phpmyadmin.net/docs/  