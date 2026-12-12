# Práctica LDAP - Autenticación con Apache

## 1. Introducción

En esta práctica he configurado un servidor LDAP y lo he conectado con Apache para controlar el acceso a una página web privada.

He trabajado con tres máquinas virtuales utilizando Vagrant, VirtualBox y Debian. Mi objetivo era conseguir que Apache comprobara los usuarios de LDAP y permitiera entrar solamente a los que pertenecieran al grupo autorizado.

## 2. Preparación de las máquinas

Primero configuré el `Vagrantfile` con las siguientes máquinas:

| Máquina | IP | Función |
|---|---|---|
| dns | 192.168.57.5 | Servidor DNS |
| negocio | 192.168.57.7 | Servidor Apache |
| ldap | 192.168.57.8 | Servidor LDAP |

Después ejecuté `vagrant validate` para comprobar el archivo y `vagrant up` para iniciar las máquinas.

Por último, utilicé `vagrant status` y comprobé que las tres estaban funcionando.

<img width="529" height="241" alt="image" src="https://github.com/user-attachments/assets/b1a9cc97-984d-4ef9-bdfc-403a3008a9dd" />



## 3. Instalación de OpenLDAP

Entré en la máquina LDAP e instalé los paquetes necesarios:

```bash
sudo apt update
sudo apt install -y slapd ldap-utils
```

Después ejecuté `sudo dpkg-reconfigure slapd` para configurar el dominio `abraham.test` y la organización `Empresa S.A.`.

Para comprobar que el directorio se había creado correctamente, utilicé `ldapsearch`. La consulta me mostró la entrada principal `dc=abraham,dc=test`.

<img width="592" height="509" alt="image" src="https://github.com/user-attachments/assets/aa25c8b9-0f20-49b2-b658-690973b6e665" />


## 4. Usuarios y grupos

Para organizar el directorio creé varios archivos LDIF dentro de `files/ldif/`.

Primero preparé las unidades organizativas `Usuarios` y `Grupos`. Después añadí el grupo `webusers` y el usuario de prueba `jdoe`.

También utilicé `slappasswd` para generar un hash de la contraseña del usuario.

Al principio tuve problemas con los nombres de dominio y algunas entradas no se añadían correctamente. Revisé los DN y corregí las referencias hasta conseguir que coincidieran con `abraham.test`.

Finalmente comprobé la autenticación con:

```bash
ldapwhoami -x -D "uid=jdoe,ou=Usuarios,dc=abraham,dc=test" -W
```

El comando me devolvió el DN del usuario, confirmando que las credenciales funcionaban.

<img width="595" height="488" alt="image" src="https://github.com/user-attachments/assets/bc7a86d3-c310-421f-94de-248f2e117988" />


## 5. Integración de Apache con LDAP

Después entré en la máquina `negocio` y preparé una página dentro de `/var/www/html/privado`.

También creé una cuenta llamada `ldap-reader`, que Apache utiliza para buscar usuarios en el directorio sin tener que emplear la cuenta administradora.

Para configurar la autenticación trabajé con `ldap-auth.conf`.

Las directivas más importantes fueron:

- **AuthBasicProvider ldap:** utilizo LDAP para comprobar las credenciales.
- **AuthLDAPURL:** indico la dirección `192.168.57.8`, el puerto `389`, la base de búsqueda `ou=Usuarios,dc=abraham,dc=test`, el atributo `uid` y el filtro `objectClass=inetOrgPerson`.
  Para conectar Apache con LDAP he utilizado esta dirección:

`ldap://192.168.57.8:389/ou=Usuarios,dc=abraham,dc=test?uid?sub?(objectClass=inetOrgPerson)`

  La IP `192.168.57.8` corresponde a mi servidor LDAP y el puerto `389` es el que utilizo para las consultas.

  Con `ou=Usuarios,dc=abraham,dc=test` indico dónde debe buscar Apache. El atributo `uid` identifica al usuario, mientras que `sub` permite buscar dentro de esa unidad organizativa y sus niveles inferiores.

Por último, utilizo el filtro `(objectClass=inetOrgPerson)` para limitar la búsqueda a las entradas de usuarios de esa clase.
- **AuthLDAPBindDN:** identifico la cuenta de consulta `ldap-reader`.
- **AuthLDAPGroupAttribute memberUid:** compruebo la pertenencia al grupo mediante el nombre del usuario.
- **Require ldap-group:** permito acceder solamente a los miembros de `webusers`.

Después habilité los módulos necesarios con `a2enmod`, activé la configuración con `a2enconf` y comprobé la sintaxis mediante:

```bash
sudo apache2ctl configtest
```

Cuando obtuve `Syntax OK`, apliqué los cambios en Apache.

## 6. Pruebas de funcionamiento

Para comprobar el acceso utilicé este comando:

```bash
curl -i -u jdoe http://192.168.57.7/privado/
```

### Acceso con credenciales correctas

Al introducir la contraseña correcta, Apache respondió con `HTTP/1.1 200 OK` y mostró el mensaje de acceso validado mediante LDAP.

<img width="595" height="492" alt="image" src="https://github.com/user-attachments/assets/033c9c85-66eb-4b25-946a-aef99a6fbc54" />


### Acceso con contraseña incorrecta

Después repetí la prueba con una contraseña equivocada. Esta vez obtuve `HTTP/1.1 401 Unauthorized`.

<img width="596" height="484" alt="image" src="https://github.com/user-attachments/assets/541d6563-e6c1-4372-ace1-c51475a9cd25" />


Con estas dos pruebas comprobé que Apache permitía el acceso con credenciales válidas y rechazaba las incorrectas.

## 7. Conclusión

Esta práctica me ha ayudado a comprender cómo funciona LDAP y cómo puedo utilizarlo para centralizar la autenticación de una aplicación web.

Lo que más me costó fue configurar correctamente los DN y solucionar algunos errores al añadir usuarios y grupos. También tuve que revisar la configuración de Apache hasta conseguir que funcionara.

Al final pude conectar los servicios y comprobar las respuestas de acceso permitido y rechazado. Ahora entiendo mejor para qué sirven los archivos LDIF, las cuentas de consulta y los permisos por grupo.

Esta configuración es de laboratorio. Para utilizarla en producción tendría que cifrar las comunicaciones y proteger mejor las credenciales.

Al final pude conectar los servicios y comprobar las respuestas de acceso permitido y rechazado. Ahora entiendo mejor para qué sirven los archivos LDIF, las cuentas de consulta y los permisos por grupo.

Esta configuración es de laboratorio. Para utilizarla en producción tendría que cifrar las comunicaciones y proteger mejor las credenciales.
