En este apartado se encuentran todas las variables que se pueden modificar para personalizar el comportamiento del sistema de acuerdo a las necesidades del usuario.

Es importante destacar que si no se cuenta con experiencia en la modificación de variables, se recomienda no realizar cambios sin antes entender su función y el impacto que pueden tener en el sistema.

Los pines 21 y 22 no se utilizan en este proyecto ya que están reservados para la comunicación I2C, siendo éstos los pines SCL y SDA, respectivamente.

A continuación se presenta una lista con las variables modificables y una breve descripción de su función:


## Definición de los pines donde se conecten los sensores y los relés

    #define humedad_pin 32    // Pin del sensor de humedad del suelo

    #define Lm35pin 33        // Pin del sensor de temperatura LM35DZ

    #define dht_22 25         // Pin del sensor de temperatura y humedad DHT22

    #define sensorPin 36      // Define el pin analógico donde está conectado el sensor MQ-9

    #define bombapin 15       // Pin del relé 1 (Bomba de agua)

    #define luzpin 2          // Pin del relé 2 (Iluminación)

    #define ventilacionpin 0  // Pin del relé 3 (Ventilación)

## Definición de los tiempo de actualización

    #define sensoresactua 500     // Tiempo de actualización de los sensores

    #define acHumedad 500         // Tiempo de actualización de la medición de la humedad del suelo. Para realizar la comparación si esta dentro del parámetro indicado 

    #define acTemperatura 500     // Tiempo de actualización de la nueva medición de la temperatura. Para realizar la comparación si esta dentro del parámetro indicado 

    #define acLuz 500             // Tiempo de actualización del modulo de comparación de la iluminación

    #define acLCD 1000            // Tiempo de actualización de los datos que se muestra en el LCD

    #define acThingSpeak 2000     // Tiempo de actualización de los datos de ThingSpeak

    #define horaamanecer 8        // Establece la hora del amanecer para la iluminación

    #define horaanochecer 18      // Establece la hora del anochecer para la iluminación

    #define actualizacion_h 2000  // Tiempo de actualización de la hora en el serial

    #define actualizacion_web_tiempo 5 // Tiempo que pasa para la actualización de la pagina web

## Datos de WiFi y de zona horaria

    const char* ssid = "ssid";                // SSID del router. Nombre de la conexión a internet.

    const char* password = "password";        // Contraseña del router. Contraseña del internte.

    const char* timeServer = "pool.ntp.org";  // Servidor NTP para el módulo de tiempo real.

    const long gmtOffset_sec = -10800;        // Zona horaria (en segundos). Esta zona horaria es de Argentina.

    const int daylightOffset_sec = 0;         // Desfase horario de horario de verano (en segundos).

## Datos del canal de ThingSpeak

    unsigned long channelID = 999999;         // ID del canal. Coloca el id del canal que creaste en ThingSpeak

    const char* writeAPIKey = "WriteAPIKey";  // Write API Key del canal. Coloca el API del escritura del canal que creaste en ThingSpeak
