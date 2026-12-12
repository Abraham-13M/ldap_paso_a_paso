Práctica LDAP - Autenticación con Apache

1. Introducción

En esta práctica he configurado un servidor LDAP y lo he conectado con Apache para controlar el acceso a una página web privada.

He trabajado con tres máquinas virtuales utilizando Vagrant, VirtualBox y Debian. Mi objetivo era conseguir que Apache comprobara los usuarios de LDAP y permitiera entrar solamente a los que pertenecieran al grupo autorizado.

2. Preparación de las máquinas

Primero configuré el Vagrantfile con las siguientes máquinas:

Máquina

IP

Función

dns

192.168.57.5

Servidor DNS

negocio

192.168.57.7

Servidor Apache

ldap

192.168.57.8

Servidor LDAP

Después ejecuté vagrant validate para comprobar el archivo y vagrant up para iniciar las máquinas.

Por último, utilicé vagrant status y comprobé que las tres estaban funcionando.



3. Instalación de OpenLDAP

Entré en la máquina LDAP e instalé los paquetes necesarios:

sudo apt update
sudo apt install -y slapd ldap-utils

Después ejecuté sudo dpkg-reconfigure slapd para configurar el dominio abraham.test y la organización Empresa S.A..

Para comprobar que el directorio se había creado correctamente, utilicé ldapsearch. La consulta me mostró la entrada principal dc=abraham,dc=test.



4. Usuarios y grupos

Para organizar el directorio creé varios archivos LDIF dentro de files/ldif/.

Primero preparé las unidades organizativas Usuarios y Grupos. Después añadí el grupo webusers y el usuario de prueba jdoe.

También utilicé slappasswd para generar un hash de la contraseña del usuario.

Al principio tuve problemas con los nombres de dominio y algunas entradas no se añadían correctamente. Revisé los DN y corregí las referencias hasta conseguir que coincidieran con abraham.test.

Finalmente comprobé la autenticación con:

ldapwhoami -x -D "uid=jdoe,ou=Usuarios,dc=abraham,dc=test" -W

El comando me devolvió el DN del usuario, confirmando que las credenciales funcionaban.



5. Integración de Apache con LDAP

Después entré en la máquina negocio y preparé una página dentro de /var/www/html/privado.

También creé una cuenta llamada ldap-reader, que Apache utiliza para buscar usuarios en el directorio sin tener que emplear la cuenta administradora.

Para configurar la autenticación trabajé con ldap-auth.conf.

Las directivas más importantes fueron:

AuthBasicProvider ldap: utilizo LDAP para comprobar las credenciales.

AuthLDAPURL: indico la dirección 192.168.57.8, el puerto 389, la base de búsqueda y el filtro de usuarios.

AuthLDAPBindDN: identifico la cuenta de consulta ldap-reader.

Require ldap-group: permito acceder solamente a los miembros de webusers.

Después habilité los módulos necesarios con a2enmod, activé la configuración con a2enconf y comprobé la sintaxis mediante apache2ctl configtest.

Cuando obtuve Syntax OK, apliqué los cambios en Apache.

6. Pruebas de funcionamiento

Para comprobar el acceso utilicé este comando:

curl -i -u jdoe http://192.168.57.7/privado/

Prueba con credenciales correctas

Al introducir la contraseña correcta, Apache respondió con HTTP/1.1 200 OK y mostró el mensaje de acceso validado mediante LDAP.



Prueba con contraseña incorrecta

Después repetí la prueba con una contraseña equivocada. Esta vez obtuve HTTP/1.1 401 Unauthorized.



Con estas dos pruebas comprobé que Apache permitía el acceso con credenciales válidas y rechazaba las incorrectas.

7. Conclusión

Esta práctica me ha ayudado a comprender cómo funciona LDAP y cómo puedo utilizarlo para centralizar la autenticación de una aplicación web.

Lo que más me costó fue configurar correctamente los DN y solucionar algunos errores al añadir usuarios y grupos. También tuve que revisar la configuración de Apache hasta conseguir que funcionara.

Al final pude conectar los servicios y comprobar las respuestas de acceso permitido y rechazado. Ahora entiendo mejor para qué sirven los archivos LDIF, las cuentas de consulta y los permisos por grupo.

Esta configuración es de laboratorio. Para utilizarla en producción tendría que cifrar las comunicaciones y proteger mejor las credenciales.
