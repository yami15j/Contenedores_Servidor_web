# Práctica: Crear y personalizar dos servidores web con Nginx usando Docker

## Estudiante:

- **Nombre:** Zaida Jumbo  
- **Carrera:** Desarrollo de Software  
- **Asignatura:** Tendencias Tecnológicas  
- **Ciudad:** Cuenca - Ecuador  
- **Fecha:** Abril 2026  

---

# Introducción

Docker es una plataforma que permite crear, ejecutar y administrar aplicaciones dentro de contenedores. Esto facilita el despliegue de servicios de forma rápida y eficiente sin necesidad de configuraciones complejas en el sistema operativo.

En esta práctica se implementaron dos servidores web utilizando la imagen oficial de Nginx dentro de contenedores Docker. Luego se personalizó el archivo `index.html` de cada servidor para mostrar información institucional y personal.

---

# Objetivo General

Implementar y personalizar dos servidores web utilizando Docker y la imagen oficial de Nginx.

---

# Objetivos Específicos

- Instalar y verificar Docker en el sistema.
- Crear dos contenedores con Nginx.
- Asignar puertos diferentes a cada servidor.
- Editar el archivo `index.html` dentro de los contenedores.
- Mostrar información institucional en el primer servidor.
- Mostrar información personal en el segundo servidor.
- Verificar el funcionamiento desde el navegador web.

---

# Desarrollo de la Práctica

## 1. Verificación de Docker

```bash
docker ps
2. Creación del servidor 1 (nginx1)
docker run -d --name nginx1 -p 8089:80 nginx
3. Creación del servidor 2 (nginx2)
docker run -d --name nginx2 -p 8090:80 nginx
4. Verificación de contenedores activos
docker ps
5. Copiar archivo del servidor 1
docker cp nginx1:/usr/share/nginx/html/index.html ./index1.html
6. Edición del servidor institucional
nano index1.html
Contenido agregado:

<h1>INSTITUTO SUPERIOR TECNOLÓGICO</h1>
<h2>Carrera de Desarrollo de Software</h2>
<p>Asignatura: Tendencias Tecnológicas</p>
<p>Práctica No. 1</p>
<p>Implementación de servidores web con Docker y Nginx</p>
<p>Cuenca - Ecuador</p>
7. Subir cambios al contenedor nginx1
docker cp index1.html nginx1:/usr/share/nginx/html/index.html
8. Copiar archivo del servidor 2
docker cp nginx2:/usr/share/nginx/html/index.html ./index2.html
9. Edición del servidor personal
nano index2.html
Contenido agregado:

<h1>Zaida Jumbo</h1>
<h2>Estudiante de Desarrollo de Software</h2>
<p>Servidor web personal creado con Docker y Nginx</p>
<p>Actualmente fortaleciendo conocimientos en desarrollo web</p>
<p>Meta profesional: Convertirme en desarrolladora Full Stack</p>
<p>Cuenca - Ecuador</p>
10. Subir cambios al contenedor nginx2
docker cp index2.html nginx2:/usr/share/nginx/html/index.html

#Resultados
Los dos servidores web quedaron accesibles en:

http://localhost:8089 (servidor institucional)

http://localhost:8090 (servidor personal)

Cada uno muestra información personalizada correctamente.


-Contenedores activos (docker ps)

-Servidor institucional funcionando (8089)

-Servidor personal funcionando (8090)

-Edición de archivos HTML


#Conclusiones

Docker permite desplegar servidores web de forma rápida.

Nginx facilita la publicación de páginas web estáticas.

Se logró personalizar contenido dentro de contenedores.

WSL permitió ejecutar Docker en Windows sin problemas.

Se comprendió el manejo de contenedores, puertos y archivos.

Referencias
https://docs.docker.com/

https://hub.docker.com/_/nginx

https://nginx.org/
