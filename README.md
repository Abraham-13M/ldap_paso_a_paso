# Práctica LDAP - Integración con Apache

En esta práctica he configurado un servidor LDAP utilizando OpenLDAP y lo he conectado con Apache para controlar el acceso a una página web privada.

He trabajado con tres máquinas virtuales (DNS, LDAP y negocio), utilizando Vagrant, VirtualBox y Debian.

También he creado usuarios y grupos mediante archivos LDIF y he comprobado que Apache permite o rechaza el acceso según las credenciales del usuario.

## Estructura del proyecto

- `Vagrantfile`: configuración de las máquinas virtuales.
- `files/ldif/`: archivos para crear los usuarios, grupos y unidades organizativas.
- `imagenes/`: capturas de las pruebas realizadas.
- `DOCUMENTACION_INTEGRACION.md`: explicación del proceso, configuración de Apache y LDAP, problemas encontrados y resultados de las pruebas.

## Documentación de la práctica

He explicado los pasos que he seguido, los comandos que he utilizado y las comprobaciones realizadas en el siguiente archivo:

DOCUMENTACION_INTEGRACION.md

En ese documento también incluyo las capturas que muestran el funcionamiento de los servidores y las pruebas de autenticación.
