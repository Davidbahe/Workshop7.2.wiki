### Bienvenido al Workshop7.2 wiki!
## David Barragán, Juan Diego Caicedo 
#Comunicación I2C
El protocolo de comunicación I2C con Arduino es ampliamente utilizado en multitud de sensores y actuadores. Esto se debe principalmente a dos factores. 
* Con la llegada de IoT. 
* Se aprovecha el uso de los pines. Con este protocolo (Maestro esclavo, I2C) únicamente se utiliza dos pines que se pueden conectar a múltiples sensores o actuadores. 

Permite que la comunicación sea efectiva, aunque este método es bastante antiguo el surgimiento de esta actualización en Arduino permite que sea mas eficiente.

# Diagrama de Actividades 

![image](https://user-images.githubusercontent.com/62405298/169186628-166a3f76-2ba3-488c-b3e9-8c966d522888.png). 

# TinkerCAD 

Se realiza la simulación en TinkerCAD con el fin de visualizar de gráficamente el circuito implementado y poner a prueba el código de Arduino. 
A la derecha se puede ver el Arduino UNO maestro, al lado izquierdo el Arduino UNO esclavo y las respectivas conexiones hacia el indicador de la señal (LED) y la conexión al sensor de temperatura. 

![image](https://user-images.githubusercontent.com/62405298/169192732-289e1e0e-3d49-4319-b00c-42b390de5ea7.png)

### Link de acceso a TinkerCAD con los respectivos códigos de Arduino 

https://www.tinkercad.com/things/3xCnj5Rb8wU-workshop-7-juan-caicedo-david-barragan/editel?lessonid=EHD2303J3YPUS5Z&projectid=OIYJ88OJ3OPN3EA&sharecode=dyaSVIujGbi_9-iFCJP-qzMoAg2sh3rQ_Pjs7ZCSHto 

# Maestro 
El maestro se encarga de realizar el encendido del sistema y pedir los valores de la temperatura, con esto se puede realizar la acción de prender la señal del LED en caso de que esta sea mayor a 30°. 

![image](https://user-images.githubusercontent.com/62405298/169194908-d4077eb7-14c5-40ab-941e-994ba667b32a.png)

A continuación se encuentra el código implementado en el maestro. 

// Juan Diego Caicedo - David Fernando Barragan//#Maestro

//Maestro

// Se declara libreria para conexión l2c

#include <Wire.h>

// se declara el led y el pin donde se encuentra

#define led 13

float temperatura_final = 0;

void setup()

{

  // Establecer que el pin del led será una salida

  pinMode(led, OUTPUT);

  // Establecer el canal de comunicación 

  Wire.begin();

  // Iniciar comunicacion con Monitor en serie

  Serial.begin(115200);

}

void loop()

{	

  temperatura_final = getDataSlave().toFloat();

  Serial.println(temperatura_final);
  
  // Se establece la condición de que si la temperatura

  // es mayor a 30 el led se enciende, de lo contrario 

  if(temperatura_final > 30){

    digitalWrite(led, HIGH);

  }else{

    digitalWrite(led, LOW);

  }

  delay(1000);

}

// Funcion que recolecta la información del Slave

String getDataSlave(){

  Wire.requestFrom(1,4);

  String concatena = "";

  while(Wire.available()){

  	char letra_char = Wire.read();

    concatena += letra_char;

  }

  return concatena;

}



# Esclavo 

El esclavo se encarga de establecer la conexión con el maestro, además de recibir los valores del sensor tambien debe convertirlos para poder enviar la señal al Maestro. 

![image](https://user-images.githubusercontent.com/62405298/169194958-aeb6be80-4ef8-446e-8209-fae4464eeb89.png)

A continuación se encuentra el código implementado en el esclavo. 


// Juan Diego Caicedo - David Fernando Barragan

//Slave

// Se declara libreria para conexión l2c

#include <Wire.h> 

// se declara el sensor y el pin donde se encuentra

#define sensor A0 

// se declaran las variables necesarias

float temperatura_final = 0;

// Variable para convertir de voltios a valores 1023, debido a la entrada analógica

float conversion = 500.0 / 1023.0;

char valor_sensor_byte[4];

void setup()

{

  // Iniciar comunicacion con Monitor en serie

  Serial.begin(115200);

  // Establecer el canal de comunicación con el maestro

  Wire.begin(1);

  Wire.onRequest(requestEvent);

}

void loop() {

}

// Función que utiliza el maestro para pedir los datos al esclavo

void requestEvent()

{

  // Recopilo los datos del sensor

  int valor_sensor = analogRead(sensor);

  // Convertir voltaje para que se pueda leer como temperatura

  temperatura_final = ((valor_sensor * conversion) - 50.0);

  convertFloatT	oChar();

  Wire.write(valor_sensor_byte);

  // Imprimimos en tiempo real el valor de la temperatura obtenido

  Serial.println(temperatura_final);

}

// Función para convertir el float a char0

void convertFloatToChar(){

  dtostrf(temperatura_final,4,1, valor_sensor_byte);

}

# Montaje físico 

![image](https://user-images.githubusercontent.com/62405298/169195088-f4a61fdb-6ec5-408c-a649-400f9026afb3.png)
![image](https://user-images.githubusercontent.com/62405298/169195103-fca49a2f-7896-4ceb-81a2-8f04c11d2b47.png)


***
Video funcionamiento 

https://drive.google.com/file/d/1CJVBMxnyilZHKDVRTqS9qEMumCPP4_Wl/view