# Router de Borde utilizando FIT IoT-LAB

Emulación de un router de borde con nodos OpenMote-b de Strasbourg que nos ofrece FIT IOT-LAB.
![image](https://user-images.githubusercontent.com/83800392/203696447-0719d504-dc56-4bad-82a7-403974cc8201.png)

## MATERIALES

- Maquina Virtual Linux: Debian 10 Buster
- Cuenta en FIT IoT-LAB
- Acceso a Internet
## PRESENTACIÓN
Mi nombre es Raúl Díaz estudiante de la carrera de ingeniería en Telecomunicaciones de la Universidad Técnica del Norte de Ibarra - Ecuador, este es del desarrollo de un proyecto sobre el Router de Borde para la materia de IoT.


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
![image](https://user-images.githubusercontent.com/83800392/203707356-a881fd72-ab2e-47fd-8588-a9fce29be425.png)
![image](https://user-images.githubusercontent.com/83800392/203707419-97afb3f8-a83a-4e8d-ba76-d2c46f7b5f2e.png)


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

Después de compilar el ejemplo, se crea un archivo con la extensión .elf, que es el mismo que el firmware que debe cargarse en el nodo de laboratorio. Para hacer esto, necesitamos descargar este archivo a nuestro repositorio local, tal como está en el repositorio remoto. Así que aquí hay dos opciones para descargar el firmware integrado.

#### Uso del comando scp
El comando **scp** copia archivos o directorios entre un sistema local y un sistema remoto, o entre dos sistemas remotos. En este punto, copie la ruta al archivo _.elf_ ubicado al final del ejemplo de hardware. Además, debe especificar la ruta al servidor local copiado donde se guardará el archivo, que tendrá un nombre de archivo. Entonces, la sintaxis para copiar un archivo de un sistema remoto a un sistema local es la siguiente, y recuerde que el comando debe ejecutarse en el servidor local, por lo que se recomienda que abra una nueva terminal.

`scp rdiaz@strasbourg.iot-lab.info:/senslab/users/rdiaz/iot-lab/parts/RIOT/examples/gnrc_networking/bin/openmote-b/gnrc_border_router.elf /home/osboxes/Documents/Firnware/gnrc_border_router.elf`

No anteponer sudo o encontrarse logeado como superusuario. Considere usarlo como usuario normal para evitar problemas de permisos con las llaves SSH.

![image](https://user-images.githubusercontent.com/83800392/203703348-109c9fec-2ce9-4bb9-858b-cdacf5aa6b87.png)

### Creación de experimento en FIT IoT-LAB
Empezamos ejecutando un experimento, para ello seleccionamos "Nuevo experimento" del portal principal, luego buscamos el nombre y el tiempo de ejecución, posteriormente seleccionamos los nodos, nos aseguramos que sean hardware OpenMote-b y estén en el base de datos de la prueba de Strasbourg también, que sugirió Seleccione el nodo, que está libre (activo) y finalmente, en la visualización del experimento, determinamos el número del nodo que se asignará como un enrutador de borde, para un mejor manejo se recomienda poner al primer nodo de la lista como el de borde, para no confundirse . A continuación se muestra una captura de pantalla del proceso descrito.

Primero ingresamos a nuestra cuenta de FIT IoT-LAB, y ponemos nuevo experimento.
![images](https://user-images.githubusercontent.com/83800392/203705995-017bee84-1e21-42e6-9322-7eb9ace00440.png)

Una vez abierta la siguiente pantalla, llenamos los solicitado, el nombre de proyecto, el tiempo para su ejecución y agregamos los nodos.

![image](https://user-images.githubusercontent.com/83800392/203706418-ec3fd9d4-f501-49e7-a8cd-100d06e8556f.png)

Para agregar los nodos escogemos las propiedades, donde destacamos el número de nodos, en este caso 3.

![image](https://user-images.githubusercontent.com/83800392/203706567-5690bfee-c849-4523-a00a-89c971887d1e.png)

Seguimos y escogemos los host name de los nodos, en otras palabras escogemos los nodos que estén libres.

![image](https://user-images.githubusercontent.com/83800392/203706781-23327188-cfc0-4e6f-896e-b1f0bbf765c1.png)

Creamos y verificamos lo que creamos, primero con el tiempo y el estado del experimento, luego en la otra ventana vemos los detalles de los nodos.

![image](https://user-images.githubusercontent.com/83800392/203706975-fc30ea21-5f46-442e-8725-0ba2c49e0c4c.png)
![image](https://user-images.githubusercontent.com/83800392/203707023-ff7e71c1-ea6f-4061-b9fa-abc72077f2b8.png)

## Configuración de red en router de borde
Esta configuración es necesaria para que el enrutador de borde distribuya los prefijos y direcciones IPv6 asignados. Para esto nos ubicamos en el mismo directorio que el ejemplo y usamos el comando _ethos_uhcpd.py_ para propagar este proceso. Después de ejecutar el comando, no se recomienda cerrar la terminal en la que se está ejecutando, ni interrumpir el proceso, por lo que para configuraciones futuras, use una terminal diferente y vuelva a ingresar ssh. En el comando bajo _**openmoteb-3**_ encuentre el número de nodo de simulación. Además, si el comando no funciona, puede cambiar el puerto tap0, puede cambiar tap1, tap2, tap3 en orden.

```
cd iot-lab/parts/RIOT/examples/gnrc_border_router
sudo ethos_uhcpd.py openmoteb-3 tap0 2a07:2e40:fffe:00ff::/64
```

Después de usar el comando de distribución de prefijo ipv6, cargue el archivo de firmware en los nodos que actúan como enrutadores de borde. Consulte "Asignación de firmware a nodos de topología" para guiarlo a través de este proceso.

![image](https://user-images.githubusercontent.com/83800392/203709887-17773b2b-9d32-4460-a089-8357a8c42d63.png)

## Configuración de firmware para nodos clientes
 Dado que hay dos nodos que actuarán como clientes, es necesario compilar el firmware que se cargará en ellos. Así que usemos el ejemplo _**gnrc_networking**_ esta vez. Primero vamos a la biblioteca que contiene este ejemplo, luego procedemos a compilarlo y especificar las propiedades de la transferencia, tales como: el canal de transferencia y el mapa en el que se utilizará. Finalmente, copiamos el archivo .elf al almacenamiento local usando el comando scp.

```
cd iot-lab/parts/RIOT/examples/gnrc_networking
source /opt/riot.source
make DEFAULT_CHANNEL=21 BOARD=openmote-b clean all
scp rdiaz@strasbourg.iot-lab.info:/senslab/users/rdiaz/iot-lab/parts/RIOT/examples/gnrc_networking/bin/openmote-b/gnrc_networking.elf /home/osboxes/Documents/Firnware/nodos.elf

```

![image](https://user-images.githubusercontent.com/83800392/203711602-58fc4406-5363-4e75-ade8-645f21d817ec.png)

## Asignación de firmware en nodos de topología

Una vez que tengamos el firmware para los nodos de topología, debemos cargarlos en la simulación para que podamos cargar el firmware adecuado para cada nodo desde la ventana principal del experimento.

### Router de borde

Seleccionamos el nodo para el cual necesitamos compilar el firmware y procedemos a cargar el archivo **_.elf_**. Es importante realizar este procedimiento después de implementar los prefijos IPv6.

![image](https://user-images.githubusercontent.com/83800392/203712237-5b97bd54-fee3-4402-bcbd-e4846314ec5f.png)
![image](https://user-images.githubusercontent.com/83800392/203712466-00620e85-37df-42d1-83b1-692e5822d4f9.png)

### Nodos 
Para ambos nodos de topología usaremos el mismo firmware, el mismo archivo .elf ejecutado desde el ejemplo _**gnrc_networking**_. Esto muestra el proceso de carga del firmware en el nodo para que lo repita el resto de nodos.
![image](https://user-images.githubusercontent.com/83800392/203712788-b13af0d4-f04d-48d5-a207-c53a91a122de.png)
![image](https://user-images.githubusercontent.com/83800392/203712926-c86afbca-b371-40c8-a8ae-139b9e481711.png)

### Ejecución 
Estamos realizando experimentos para probar su funcionalidad. En el primer paso, hacemos clic en el ícono "reproducir" para cada nodo, luego abrimos la terminal del nodo cliente y lo reiniciamos para poder usarlos.

![image](https://user-images.githubusercontent.com/83800392/203713363-b43f6a94-7eb6-41ab-85dd-17f4cf97c4bc.png)
![image](https://user-images.githubusercontent.com/83800392/203713550-c8d19f2d-4472-4a4b-b011-c6090ff63228.png)

Comprobamos la asignación de direcciones IPv6 en el nodo, para ello usamos el siguiente comando en la terminal del nodo cliente.
`ifconfig 7`
![image](https://user-images.githubusercontent.com/83800392/203714205-f1669ee0-025b-4f98-9b92-8d4feb91e2e1.png)

Finalmente, hicimos ping a los nodos para verificar la conectividad y no se observó pérdida de paquetes, lo que indica que la red funciona correctamente. Para hacer ping, usamos el comando ping6 seguido de la dirección IPV6 que comienza con el prefijo 2a07 y encuentra el %7 al final de la dirección IP, como se muestra a continuación.
`ping6 2a07:2e40:fffe:a3:ac8d:fee1:2006:c244%7`
![image](https://user-images.githubusercontent.com/83800392/203715803-22b89c90-27a3-45c8-b5f4-0a47eb1bf02f.png)




[VIDEO DEMOSTRATIVO DE LA PRACTICA DE ROUTER DE BORDE](https://youtu.be/xgYwQkBd9pQ)




