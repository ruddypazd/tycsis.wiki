Detalle navegacion 

# Resumen Gerencial

Se requiere realizar el Upgrade de versión de Softtware de PCRF, con la finalidad de cumplir con los controles SOX y tener implementada la última versión vigente.

![image](https://user-images.githubusercontent.com/7370358/205217549-21f7b5a3-f28c-4f6c-a27e-745cdf703764.png)

![image](https://user-images.githubusercontent.com/7370358/205217565-167ad337-3250-4209-96a4-6e73b2ab94c3.png)



Con este upgrade de la versión del PCRF, se van a generar nuevos formatos de archivos Logs que contienen información de la navegación de los clientes.


# Restricciones y metas de arquitectura

![image](https://user-images.githubusercontent.com/7370358/205217772-926d2441-b908-4b30-8326-3ae817b37d4e.png)

# Requisitos Funcionales








![image](https://user-images.githubusercontent.com/7370358/205217339-1dee9efc-6766-4cae-9490-73cd5e87711d.png)



![image](https://user-images.githubusercontent.com/7370358/205217370-0b93e174-fed8-430f-b1b9-c1c38fb4850c.png)

Requeriminetos
- Java 8



Descargamos detnav-1.0.tar.gz dentro de /opt/

```bash

cd  /opt/
tar -xvf detnav-1.0.tar.gz

```

Registramos la variable de entorno en el archivo ~/.bashrc or ~/.zshrc 

```bash

detnavuser@detnavnode:~$ vim ~/.bashrc

export DETNAV_HOME=/opt/detnav-1.0
export PATH=$PATH:$DETNAV_HOME

```
Ahora cargue las variables de entorno en la sesión abierta ejecutando el siguiente comando

```bash
detnavuser@detnavnode:~$ source ~/.bashrc

```

Provamos que funcione 

```bash
detnavuser@detnavnode:~$ detnav -h
# Deberia tener esta respuesta
Usage: detnav 0 [OPTIONS] COMMAND

Options:
  -h --help
  -v --version

Commands:
  compile           cmd/compile/index
  spark             cmd/spark/index

Run 'detnav COMMAND --help' for more information on a command.

To get more help with detnav, check out our guides at

```

Ajustamos las configuraciones de nuestro spark (/opt/detnav-1.0/detnav.conf)

```bash
    
detnavuser@detnavnode:~$ vim /opt/detnav-1.0/detnav.conf
# Add below lines at the end of the .bashrc file.
SPARK_DIR="/opt/detnav-1.0/resources/spark/spark-2.2.1-bin-hadoop2.7"
SPARK_MASTER="spark://10.85.18.48:7077"
SPARK_MASTER_IP="10.85.18.48"
SPARK_WORKER_INSTANCES=1
IMPORTADOR_JAR_DIR="/opt/detnav-1.0/resources/importdetnavtigo_2.11-1.0.jar"

```


Aplicamos los cambios al spark con el siguiente comando

```bash
detnav spark setup
```

Esta seria la respuesta correcta
```bash
SPARK_DIR=/opt/detnav-1.0/resources/spark/spark-2.2.1-bin-hadoop2.7
SPARK_MASTER=spark://10.85.18.48:7077
SPARK_MASTER_IP=10.85.18.48
SPARK_WORKER_INSTANCES=1
Starting setup config on spark
Permisiion to file:
Create config/spark-env.sh:
SPARK_MASTER_IP=10.85.18.48
SPARK_WORKER_INSTANCES=1
SPARK_MASTER_HOST=10.85.18.48
chmod 777 to config/spark-env.sh
Create config/slaves:
10.85.18.48
chmod 777 to config/slaves

```

stop master and slave
```bash
detnav spark stop
```


start master and slave
```bash
detnav spark start
```


Para encender el 
```bash
detnav spark sumbit importador
```



# EXTRAS

start only master 
```bash
detnav spark start -m
```

start only slave 
```bash
detnav spark start -s
```

stop only master 
```bash
detnav spark stop -m
```

stop only slave 
```bash
detnav spark stop -s
```


# MAC
para cambiar el java en la mac
```bash

rickypazd@Ricardos-MacBook-Pro ricky-sh % /usr/libexec/java_home -V
Matching Java Virtual Machines (4):
    11.0.10 (x86_64) "AdoptOpenJDK" - "AdoptOpenJDK 11" /Library/Java/JavaVirtualMachines/adoptopenjdk-11.jdk/Contents/Home
    1.8.111.14 (x86_64) "Oracle Corporation" - "Java" /Library/Internet Plug-Ins/JavaAppletPlugin.plugin/Contents/Home
    1.8.0_292 (x86_64) "AdoptOpenJDK" - "AdoptOpenJDK 8" /Library/Java/JavaVirtualMachines/adoptopenjdk-8.jdk/Contents/Home
    1.8.0_111 (x86_64) "Oracle Corporation" - "Java SE 8" /Library/Java/JavaVirtualMachines/jdk1.8.0_111.jdk/Contents/Home
    /usr/libexec/java_home -V

rickypazd@Ricardos-MacBook-Pro ricky-sh % export JAVA_HOME=`/usr/libexec/java_home -v 1.8.0`
rickypazd@Ricardos-MacBook-Pro ricky-sh % export JAVA_HOME=`/usr/libexec/java_home -v 11`

```