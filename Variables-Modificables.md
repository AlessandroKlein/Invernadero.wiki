En este apartado se encuentran todas las variables que se pueden modificar para personalizar el comportamiento del sistema de acuerdo a las necesidades del usuario.

Es importante destacar que si no se cuenta con experiencia en la modificación de variables, se recomienda no realizar cambios sin antes entender su función y el impacto que pueden tener en el sistema.

Los pines 21 y 22 no se utilizan en este proyecto ya que están reservados para la comunicación I2C, siendo éstos los pines SCL y SDA, respectivamente.

A continuación se presenta una lista con las variables modificables y una breve descripción de su función:


## Definición de los pines donde se conecten los sensores y los relés

    #define humedad_pin 15     // Pin del sensor de humedad del suelo

    #define humedad_dos_pin 2  // Pin del sensor de humedad del suelo 2

    #define Lm35pin 0          // Pin del sensor de temperatura LM35DZ

    #define dht_22 4           // Pin del sensor de temperatura y humedad DHT22

    #define sensormq9 16       // Define el pin analógico donde está conectado el sensor MQ-9

    #define buttonPin 13       // Define el pin del boton para cambiar el menu de la pantalla

// Rele pines

    #define bombapin 36        // Pin del relé 1 (Bomba de agua)

    #define bombadospin 39     // Pin del relé 2 (Bomba de agua 2)

    #define luzpin 34          // Pin del relé 3 (Iluminación)

    #define ventilacionpin 35  // Pin del relé 4 (Ventilación)

## Definición de los tiempo de actualización

    #define sensoresactua 500     // Tiempo de actualización de los sensores

    #define acHumedad 500         // Tiempo de actualización de la medición de la humedad del suelo. Para realizar la comparación si esta dentro del parámetro indicado 

    #define acTemperatura 500     // Tiempo de actualización de la nueva medición de la temperatura. Para realizar la comparación si esta dentro del parámetro indicado 

    #define acLuz 500             // Tiempo de actualización del modulo de comparación de la iluminación

    #define acLCD 1000            // Tiempo de actualización de los datos que se muestra en el LCD

    #define button_unlag 100            // Para evitar errores de pulsados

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


# V15 en adelante

## Datos del canal de Adafruit IO

    #define IO_USERNAME "your_username"  // Remplazar por el nombre de usuario que tienes en Adafruit IO
    #define IO_KEY "your_key"            // En Adafruit IO se encuentra con el nombre Active Key