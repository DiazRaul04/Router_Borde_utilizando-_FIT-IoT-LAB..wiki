# Router de Borde utilizando FIT IoT-LAB

Emulación de un router de borde con nodos OpenMote-b de Strasbourg que nos ofrece FIT IOT-LAB.
![image](https://user-images.githubusercontent.com/83800392/203696447-0719d504-dc56-4bad-82a7-403974cc8201.png)

## MATERIALES

- Maquina Virtual Linux: Debian 10 Buster
- Cuenta en FIT IoT-LAB
- Acceso a Internet


## DESAROLLO

###  Problemática

El laboratorio FIT IoT-LAB se utiliza para la visualización de la simulación de la red de sensores, que da acceso a configuraciones reales de hardware y visualiza su funcionamiento. Por lo tanto, se propone una simulación de una red de tres nodos usando hardware OpenMote-b, el cual utilizará el sistema operativo RIOT OS. En la topología, uno de los nodos actuará como enrutador de borde, proporcionando DHCP a los nodos cliente y permitiendo la comunicación entre ellos. Por lo tanto, las siguientes secciones desarrollarán paso a paso una configuración que le permita realizar esta tarea.

### Conexión SSH desde máquina virtual
Uno de los requisitos para completar este proyecto es tener una cuenta con FIT IOT-LAB para registrarse usando este [enlace.](https://www.iot-lab.info/)  Entonces, una vez que tenga una cuenta, debe generar claves SSH desde su máquina Linux para acceder a las diversas plataformas de prueba remotas proporcionadas por el laboratorio. Entonces procedemos a generar claves SSH desde una máquina Linux, en este caso una máquina con sistema operativo Debian 10 Buster virtualizada en el hipervisor Virtualbox.
Primero actualizamos la máquina virtual, luego usamos la herramienta de generación de claves y generamos las claves públicas y privadas para la conexión SSH. Una vez que se genera la clave, la clave pública debe copiarse en la sección de claves SSH de nuestra cuenta FIT IOT-LAB para que la conexión SSH de nuestra máquina virtual al sistema de prueba de Estrasburgo se apruebe después de que se complete este proceso. A continuación, encontramos comandos de creación de claves y, además, se agregan trabajos de captura de procesos.

```
sudo apt-get update
ssh-keygen -t rsa
ls ~/.ssh/
cat ~/.ssh/id_rsa.pub
```

![image](https://user-images.githubusercontent.com/83800392/203697878-cbab8d44-f6cf-468d-98a5-9558c07f1410.png)

Terminamos esta sección estableciendo una conexión SSH a nuestro sitio de prueba en Strasbourg. Entre ellos, reemplace **rdiaz**, con su nombre de usuario FIT IOT-LAB en los comandos a continuación.
`ssh rdiaz@strasbourg.iot-lab.info`

![image](https://user-images.githubusercontent.com/83800392/203698144-7d4bad91-4907-44b5-afaf-3f03451f4194.png)

### Configuración del firmware para nodo que será nuestro Router de Borde

Para acceder a nuestros nodos físicos lo haremos de forma remota, en este caso usaremos hardware OpenMote-b compatible con IEEE802.15.4g y programable usando una plataforma de código abierto como RIOT OS.
Por tanto, el nodo que actuará como router de borde es el que asigna direcciones a los nodos de la red, en este caso mediante direccionamiento IPv6, con el sistema operativo RIOT OS compilado en el hardware. Para ello, partimos de un servidor remoto con una configuración de entorno donde clonamos el repositorio iot-lab, que contiene varios ejemplos que se pueden ejecutar en hardware de laboratorio. 
Luego ingresamos al repositorio clonado e inicializamos el entorno.

```
ssh <login>@<site>.iot-lab.info
git clone https://github.com/iot-lab/iot-lab.git
cd iot-lab
make
```
![image](https://user-images.githubusercontent.com/83800392/203700232-3f4fd663-b6aa-455d-b93e-79fe1930eb4f.png)

Seguimos eligiendo el SO que se ejecutará en la placa, para ello elegimos RIOT y seguimos buscando el ejemplo **gnrc_border_router**, el mismo que se utilizará para este nodo, luego seguimos cargando y compilando la placa openmote de ejemplo .b especificar las funciones de compilación; tasa de símbolo y canal en el que operará.

```
make setup-riot 
cd parts/RIOT/examples/gnrc_border_router
source /opt/riot.source
make ETHOS_BAUDRATE=115200 DEFAULT_CHANNEL=21 BOARD=openmote-b clean all
```

![image](https://user-images.githubusercontent.com/83800392/203701115-b543633b-e737-490c-8d7f-0871dd9abbb9.png)





