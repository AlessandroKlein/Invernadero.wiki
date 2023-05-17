Se recomienda utilizar 000webhostapp o cualquier servidor que no devuelva codigo con JavaScript

Update MySQL

## Name: insert_data.php
    
    <?php
    // Datos de la base de datos
    $servername = "localhost";
    $username = "tu-usuario";
    $password = "tu-contraseña";
    $dbname = "nombre-de-la-base-de-datos";

    // Obtener los datos enviados por el ESP32
    $sensor1Value = $_POST["sensor1Value"];
    $sensor2Value = $_POST["sensor2Value"];
    $sensor3Value = $_POST["sensor3Value"];
    $sensor4Value = $_POST["sensor4Value"];
    $tempValuelm35 = $_POST["tempValuelm35"];
    $tempValue = $_POST["tempValue"];
    $humidityValue = $_POST["humidityValue"];
    $co2 = $_POST["co2"];
    $ch4 = $_POST["ch4"];
    $lpg = $_POST["lpg"];
    $bmp_temp = $_POST["bmp_temp"];
    $bmp_presion = $_POST["bmp_presion"];
    $bmp_altitud = $_POST["bmp_altitud"];

    // Obtener la fecha y hora actual
    $fechaHora = date("Y-m-d H:i:s");

    // Crear la conexión a la base de datos
    $conn = new mysqli($servername, $username, $password, $dbname);

    // Verificar la conexión
    if ($conn->connect_error) {
        die("Error al conectar a la base de datos: " . $conn->connect_error);
    }

    // Crear la consulta SQL para insertar los datos
    $sql = "INSERT INTO invernadero (sensor1, sensor2, sensor3, sensor4, temp_lm35, temp, humidity, co2, ch4, lpg, bmp_temp, bmp_presion, bmp_altitud,         fecha_hora) 
            VALUES ('$sensor1Value', '$sensor2Value', '$sensor3Value', '$sensor4Value', '$tempValuelm35', '$tempValue', '$humidityValue', '$co2', '$ch4',     '$lpg', '$bmp_temp', '$bmp_presion', '$bmp_altitud', '$fechaHora')";

    // Ejecutar la consulta SQL
    if ($conn->query($sql) === TRUE) {
        // Datos insertados correctamente
    
        // Enviar código de confirmación al ESP32
        $response = "Datos insertados correctamente";
        echo $response;
    
        // También podrías enviar otros datos o realizar acciones adicionales aquí
        // ...

    } else {
        echo "Error al insertar datos: " . $conn->error;
    }

    // Cerrar la conexión a la base de datos
    $conn->close();
    ?>


## Configuración del SQL

    CREATE TABLE invernadero (
      id INT(11) AUTO_INCREMENT PRIMARY KEY,
      sensor1 FLOAT,
      sensor2 FLOAT,
      sensor3 FLOAT,
      sensor4 FLOAT,
      temp_lm35 FLOAT,
      temp FLOAT,
      humidity FLOAT,
      co2 FLOAT,
      ch4 FLOAT,
      lpg FLOAT,
      bmp_temp FLOAT,
      bmp_presion FLOAT,
      bmp_altitud FLOAT,
      fecha_hora DATETIME
    );
