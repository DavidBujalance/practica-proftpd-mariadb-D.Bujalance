# Práctica ProFTPD + MariaDB en AWS

## Objetivo

En esta práctica se han creado dos instancias EC2 en AWS, una para el servidor FTP y otra para MariaDB. El objetivo es realizar la autenticación de los usuarios FTP mediante una base de datos.

## Direccionamiento

| Instancia | IP privada | IP pública |
|---|---|---|
| FTP | 172.31.41.111 | 54.85.67.153 |
| MariaDB | 172.31.44.105 | 32.202.110.203 |

## Grupos de seguridad

Se han creado dos grupos de seguridad, SG-FTP y SG-BD.

- SSH: puerto 22.
- FTP: puerto 21.
- FTP pasivo: puertos 49152-65534.
- MariaDB: puerto 3306, únicamente accesible desde el servidor FTP (por su ip privada).
- ICMP: para comprobar la conectividad entre las máquinas.

## MariaDB

Se ha instalado MariaDB y se ha modificado el archivo 50-server.cnf para permitir conexiones remotas.

Se ha creado la base de datos ftpdb, la tabla ftpusers y el usuario proftpd, al cual se le han asignado los permisos SELECT y UPDATE.

## ProFTPD

Se ha instalado ProFTPD junto al módulo MySQL. Se han modificado los archivos modules.conf, proftpd.conf y sql.conf para permitir la autenticación mediante MariaDB.

Se ha creado el usuario ftpuser y el grupo ftpgroup, ambos con el identificador 2001.

Posteriormente se han creado dos usuarios virtuales, kevin y asier, almacenando sus contraseñas mediante hashes.

## Pruebas de funcionamiento

| Prueba | Resultado |
|---|---|
| Conectividad entre servidores | Correcto |
| Conexión remota a MariaDB | Correcto |
| Inicio de sesión con Kevin | Correcto |
| Inicio de sesión con contraseña incorrecta | Acceso denegado por contraseña erronea|
| Enjaulamiento del usuario | Correcto |
| Creación automática del directorio | Correcto |
| Subida de prueba.txt | Correcto |
| Propietario del archivo ftpuser:ftpgroup | Correcto |
| Contador de accesos | Correcto |
| Deshabilitación de Asier | Correcto |
| Captura del tráfico mediante tcpdump | Correcto |

Se ha realizado la captura del tráfico entre ambos servidores mediante tcpdump y se ha descargado al host mediante SCP. No se ha realizado el análisis mediante Wireshark.

## Seguridad

Se han configurado los cortafuegos UFW de ambas máquinas, además de los grupos de seguridad de AWS.

Por seguridad, no se incluyen las claves privadas, las contraseñas ni los hashes de los usuarios en el repositorio.
