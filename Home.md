# DIPLOMATURA EN PROGRAMACIÓN APLICADA AL INTERNET DE LAS COSAS (IOT)
## Proyecto Grupo 3

Para la realización de este proyecto, se propuso enviar el dato de un sensor de temperatura a través de internet a una base de datos, para luego poder visualizarlos a través de grafana; o en vivo a través de una pagina web generada desde el ESP32.

## Conexion

Para la conexión de nuestra ESP32 se utilizo para emular la temperatura el sensor de distancia, que lo conectamos con el pin vcc y pin gnd con los pines vcc y gnd de el sensor, luego el pin TRIG lo conectamos al GPIO12 y el pin ECHO al GPIO13. 
Luego conectamos un LED con una resistencia en el GPIO26 de la placa.

![](https://github.com/FCDevs/proyectofinalIOT/blob/master/Imagenes/Conexion.jpg)
 

## Modo de funcionamiento
Al energizar el ESP32, comienza en modo AccesPoint, generando una red Wifi de SSID “MyESP32AP” con contraseña “123456789” 

![captura1](https://github.com/FCDevs/proyectofinalIOT/blob/master/Imagenes/captura1.jpg)

Se debe conectar a esta red y a través de un navegador, ingresar a la dirección ip: 192.168.1.44 la cual mostrara un formulario para completar los siguientes datos:
•	SSID del wifi a conectar
•	Contraseña del wifi a conectar
•	ID del dispositivo
•	IP del servidor Ubuntu

![captura2](https://github.com/FCDevs/proyectofinalIOT/blob/master/Imagenes/captura2.jpg)

Al enviar estos datos, el ESP32 terminará la conexion del modo AccesPoint e iniciara la conexión Wifi en modo Station. En el caso de que no pueda conectarse a la red wifi o al servidor de Ubuntu, El ESP32 volvera al estado inicial de AccesPoint.
Una vez establecida la conexion se podrá visualizar los datos en vivo del sensor a través de una pagina web ingresando a la ip del ESP32 [imagen captura2]
El ESP enviara los datos del sensor en forma de JSON por MQTT al servidor de Ubuntu, donde serán recepcionados por Node-Red. Desde ahí se mostraran a través de la interface grafica y se reenviaran los datos a una base de datos de MySql
A través de grafana se podran visualizar los datos alamacenados en la base de datos.

## Codigo de programa
Se realizo el código del programa, considerando distintos estados en los que puede estar funcionando el ESP32:
Se configuro el setup para que inicie el puerto Serial, configure los pines del sensor y de los led, y se configuraron tareas de FREERTOS:
```
void setup() {
  Serial.begin(115200);
  pinMode(LED,OUTPUT);  // LED SMD (PIN 02)
  pinMode(26,OUTPUT);   // LED externo
  pinMode(13,INPUT);    // ECHO
  pinMode(12,OUTPUT);   // pulse
  xTaskCreatePinnedToCore(blink, "blink", 1024, NULL, 1, NULL, ARDUINO_RUNING_CORE);
  xTaskCreatePinnedToCore(checkcon, "checkcon", 1024, NULL, 1, NULL, ARDUINO_RUNING_CORE);
}
```

En el loop se encuentran las diferentes funciones que son llamadas según el estado en el que se encuentre la variable global “ESTADOESP”.
```
void loop() {
  if (ESTADOESP==0)     //Configuro el esp en modo accespoint
  {
    Serial.print("...SOFTAP...");
    setupsoftap();
    ESTADOESP=1;
  }
  if (ESTADOESP==1)     //corro el esp en modo accespoint
  {
    softap ();
  }
  if (ESTADOESP==2)     //desconecto el modo accespoint
  {
    Serial.println("-----------------DESCONECTO SOFTAP----------------");
    WiFi.softAPdisconnect (true);
    server.stop();
    server.stopAll();
    server.end();
    ESTADOESP=3;
  }
   if (ESTADOESP==3)    //Configuro el esp en modo station
  {
    Serial.println("-----------------CONECTO EN MODO STATION----------------");
    setupstationmode();   
  }
  if (ESTADOESP==4)     //corro el esp en modo station
  {
    modostation();   
  }
}
```
Al iniciar, El ESP32 comienza con la variable “ESTADOESP” en 0, por lo que desde el “loop” ingresa a la función “setupsoftap();” esta función configura el ESP32 en modo AccesPoint e inicia el servidor para la visualización de la pagina web.
Luego de hacer esto, cambia el valor de “ESTADOESP” a 1 por lo que el loop llama constantemente a la función “softap ();”
Esta función muestra la pagina web y espera a recibir la información cargada a través de la variable “header” para llamar a la función “extraccion();” desde esta función, se extrae la información cargada por formulario: para realizar la conexión en modo station, y se cambia el valor de “ESTADOESP” a 2.
En el estado 2, se desconecta el wifi del modo accesPoint, se detiene el servidor y se pasa al estado ESTADOESP = 3
En este estado, el loop llama constantemente a la función “setupstationmode();” con la cual se configura el ESP en modo Station con los datos extraídos del formulario, se realiza la conexión wifi y al servidor, suscribiéndose al topic led y se inicia el servidor de la pagina embebida; en el caso de que una de estas conexiones falle, se volverá al ESTADOESP=0 a través de la función FREERTOS.
Si la conexión es correcta, se pasa al ESTADOESP=4 (estado final) donde se llama constantemente a la función “modostation();” la cual realiza las siguientes tareas:
1.	Chequea constantemente si se recibió un dato desde el topic led.
2.	Chequea que las conexiones sean correctas (de wifi y al servidor ubuntu).
3.	Publica en el topic temperatura el dato de la medición, el estado y el ID del dispositivo
4.	Maneja los clientes que se conecten a la pagina embebida



### Funciones freertos

```
 xTaskCreatePinnedToCore(blink, "blink", 1024, NULL, 1, NULL, ARDUINO_RUNING_CORE);
 xTaskCreatePinnedToCore(checkcon, "checkcon", 1024, NULL, 1, NULL, ARDUINO_RUNING_CORE);
```
La funcion blink lo que haces es hacer parpadear el led de placa según en el estado que se encuentre la variable “ESTADOESP”, estado 0 y 1 parparpadea 100ms, en estado 2 y 3 se encuentra encendido  y en estado 4 se enciende y se apaga cada 1 seg.
La funcion checkcon se encarga de checkear el tiempo en el que la variable “ESTADOESP” se encuentra en estado 3, si esta variable se encuentra en ese estado por mas de 25seg vuelve al estado 0 para poder cargar los datos nuevamente en modo station.

## Node-red

[Link a dashboard de NodeRed](http://fercisneros.ddns.net:1880/ui)

![](https://github.com/FCDevs/proyectofinalIOT/blob/master/Imagenes/NodeRed.png)
 
El Flow de Node-Red cuenta con un Aedes MQTT bróker el cual gestiona la conexión de dos tópicos:
•	Led
•	Temperatura
El topico led cuenta con un “nodo publicador” conectado a un “nodo switch” que se puede visualizar a través del dashboard y es capaz de encender o apagar un led conectado al puerto 26 del ESP32.
En el caso de tener varias placas funcionando, podríamos utilizar este Led para identificar alguna en particular.
El topico Temperatura es recepcionado por un nodo “MQTT IN” el cual a su salida tiene conectado un convertidor de a objeto Json, desde este punto se utilizaron nodos de funciones para “separar” la información y poder ser mostrada a través del dashboard de Node-Red, y también se preparo la función a través de un nodo “template” para ser ingresada a la base de datos a través de un nodo “MYSQL”. Este nodo fue configurado con la información de la base de datos creada en nuestro servidor.
Además se agregaron nodos “inject” de prueba para verificar el correcto funcionamiento de las distintas partes.


## Base de datos
Una vez ingresados los datos a Node-Red, los envio a mi base de datos llamada IOT para almacenar los datos y asi podes utilizarlos y mostrarlos con grafana.

•	Para crear la base de datos en primer lugar debo ingresar al sevidor de Ubuntu
•	Una vez aquí ejecuto el comando  Sudo mysql
•	 Una vez que estoy en mysql : ‘’’ mysql > CREATE DATA BASE IOT; ‘’’

![](https://github.com/FCDevs/proyectofinalIOT/blob/master/Imagenes/tabla1.png)

•	Una vez creada la base de datos debo ejecutar el comando use IOT; para poder trabajar dentro de esa base de datos nueva.

•	Creo las tablas que necesito con los parametros necesarios.

```
mysql > create table if not exists datos (id INT AUTO_INCREMENT PRIMARY KEY, temperature FLOAT NOT NULL, id_ sensor VARCHAR(32) NOT NULL, state VARCHAR (32) NOT NULL, time TIMESTAMP DEFAULT CURRENT_TIMESTAMP) ENGINE=INNODB;
```



•	Al ejecutar el comando select * from datos, vemos lo siguiente
 
![](https://github.com/FCDevs/proyectofinalIOT/blob/master/Imagenes/tabla2.jpg)

## Grafana

[enlace a grafana](http://fercisneros.ddns.net:3000/)

![](https://github.com/FCDevs/proyectofinalIOT/blob/master/Imagenes/grrafana1.png)

Una vez que empezamos a recibir valores en nuestra base de datos procedemos a mostrarlos y a realizar graficas de tendencias con dichos datos, esto es gracias a la ayuda de grafana.

![](https://github.com/FCDevs/proyectofinalIOT/blob/master/Imagenes/grafana2.jpg)

•	Procedemos a conectar grafana con nuestra base de datos a travez de nuestro servidor local con el puerto 3306 (localhost:3306) 
 

•	Una vez conectada la base de datos me dirijo al dashboard y creo las graficas que necesito para visualizar nuestros datos, en nuestro caso un grafico de tendencia de temperaturas y otro que nos indica la temperatura actual.



•	En cada grafico debo distinguir entre los datos de que placa quiero mostrar, distinguiendo asi gracias al parametro id_sensor muestros unicamente los datos que ingresan con dicho id.
•	Elijo el parametro que quiero mostrar, en nuestro caso la temperatura en funcion del tiempo.



•	Una vez esto finalizado con cada grafico terminamos y queda de la siguiente manera
 	
![](https://github.com/FCDevs/proyectofinalIOT/blob/master/Imagenes/grafana3.jpg)
