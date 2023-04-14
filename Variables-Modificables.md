En este apartado se encuentran todas las variables que se pueden modificar para personalizar el comportamiento del sistema de acuerdo a las necesidades del usuario.

Es importante destacar que si no se cuenta con experiencia en la modificación de variables, se recomienda no realizar cambios sin antes entender su función y el impacto que pueden tener en el sistema.

Los pines 21 y 22 no se utilizan en este proyecto ya que están reservados para la comunicación I2C, siendo éstos los pines SCL y SDA, respectivamente.

A continuación se presenta una lista con las variables modificables y una breve descripción de su función:

#define humedad_pin 32    // Pin del sensor de humedad del suelo

Pin del sensor de humedad del suelo:

Este es el pin del sensor de humedad del suelo, el cual se utiliza para medir la humedad en el sustrato del invernadero. Este sensor se conecta a un pin analógico en el ESP32 WROOM, y utiliza una sonda de humedad para medir la cantidad de agua en el suelo. La lectura de este sensor es importante para controlar la cantidad de agua que se aplica a las plantas, y para asegurar que no se produzca un exceso o una falta de riego. Es recomendable calibrar el sensor de humedad del suelo en diferentes condiciones antes de utilizarlo en el invernadero.

#define Lm35pin 33        // Pin del sensor de temperatura LM35DZ

Pin del sensor de temperatura LM35DZ:

El sensor de temperatura LM35DZ cuenta con un pin que permite la conexión con el circuito de lectura de temperatura. Este pin se denomina "pin de salida" y proporciona una señal analógica proporcional a la temperatura medida. El rango de salida de este pin es de 0 a 1 voltio por cada grado Celsius, lo que facilita la lectura precisa de la temperatura ambiente. Además, este sensor es fácil de usar y se puede alimentar con voltajes entre 4 y 30 voltios, lo que lo hace compatible con una amplia gama de dispositivos electrónicos.

#define dht_22 25         // Pin del sensor de temperatura y humedad DHT22

Pin del sensor de temperatura y humedad DHT22:

El DHT22 es un sensor de temperatura y humedad que utiliza un único pin para su conexión. Es capaz de medir la humedad relativa del aire en un rango de 0% a 100% con una precisión de ±2%, y la temperatura en un rango de -40°C a 80°C con una precisión de ±0.5°C. Además, cuenta con una salida digital que proporciona los datos de forma sencilla para su procesamiento en un microcontrolador. Gracias a su precisión y facilidad de uso, el DHT22 es un sensor popular en proyectos de electrónica y automatización del hogar.

#define sensorPin 36      // Define el pin analógico donde está conectado el sensor MQ-9

Define el pin analógico donde está conectado el sensor MQ-9:

En el código se ha definido el pin analógico al que está conectado el sensor MQ-9 para garantizar una lectura precisa de los datos.

#define bombapin 15       // Pin del relé 1 (Bomba de agua)
#define luzpin 2          // Pin del relé 2 (Iluminación)
#define ventilacionpin 0  // Pin del relé 3 (Ventilación)

//________________________Definicion de los tiempo de actualizacion__________________________
#define sensoresactua 500     // Tiempo de actualización de los sensores
#define acHumedad 500         // Tiempo de actualización de la Humedad
#define acTemperatura 500     // Tiempo de actualización de la Temperatura interna
#define acLuz 500             // Tiempo de actualización de la Luz
#define acLCD 1000            // Tiempo de actualización del LCD
#define acThingSpeak 2000     // Tiempo de actualización de ThingSpeak
#define horaamanecer 8        // Establece la hora del amanecer para la iluminación
#define horaanochecer 18      // Establece la hora del anochecer para la iluminación
#define actualizacion_h 2000  // Tiempo de actualización de la hora en el serial
#define actualizacion_web_tiempo 5 // Tiempo que pasa para la actualización de la pagina web
//___________________________________________________________________________________________
const char* ssid = "ssid";                // SSID del router. Nombre de la conexión a internet.
const char* password = "password";        // Contraseña del router. Contraseña del internte.
const char* timeServer = "pool.ntp.org";  // Servidor NTP para el módulo de tiempo real.
const long gmtOffset_sec = -10800;        // Zona horaria (en segundos). Esta zona horaria es de Argentina.
const int daylightOffset_sec = 0;         // Desfase horario de horario de verano (en segundos).
//___________________________________________________________________________________________
unsigned long channelID = 999999;         // ID del canal. Coloca el id del canal que creaste en ThingSpeak
const char* writeAPIKey = "WriteAPIKey";  // Write API Key del canal. Coloca el API del escritura del canal que creaste en ThingSpeak