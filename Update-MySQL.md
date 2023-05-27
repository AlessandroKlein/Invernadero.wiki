Se recomienda utilizar 000webhostapp o cualquier servidor que no devuelva codigo con JavaScript

Update MySQL

## Name: insert_data.php

(Si estas entrando desde el navegador a esta pagina va a andar errores de que no están declarada las variables)
    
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


## Mostrar los datos del servidor MySQL:

    <?php
    // Datos de la base de datos
    $servername = "localhost";
    $username = "tu-usuario";
    $password = "tu-contraseña";
    $dbname = "nombre-de-la-base-de-datos";

    // Función para recargar la página después de 5 segundos
    echo '<script>
    setTimeout(function() {
        location.reload();
    }, 5000); // 5000 milisegundos = 5 segundos
    </script>';

    // Crear la conexión a la base de datos
    $conn = new mysqli($servername, $username, $password, $dbname);

    // Verificar la conexión
    if ($conn->connect_error) {
        die("Error al conectar a la base de datos: " . $conn->connect_error);
    }

    // Consulta SQL para obtener los datos
    $sql = "SELECT * FROM invernadero";
    $result = $conn->query($sql);

    // Comprobar si se encontraron registros
    if ($result->num_rows > 0) {
        // Generar el HTML para mostrar los datos
        echo "<table>";
        echo "<tr><th>ID</th><th>Sensor de Humedad del suelo zona 1</th><th>Sensor de Humedad del suelo zona  2</th><th>Sensor de Humedad del suelo zona 3</th><th>Sensor de Humedad del suelo zona 4</th><th>Temp LM35</th><th>Temp</th><th>Humidity</th><th>CO2</th>    <th>CH4</th><th>LPG</th><th>BMP Temp</th><th>BMP Presion</th><th>BMP Altitud</th><th>Fecha y Hora</th></tr>";

        // Recorrer los registros y mostrarlos en filas de la tabla
        while ($row = $result->fetch_assoc()) {
            echo "<tr>";
            echo "<td>" . $row["id"] . "</td>";
            echo "<td>" . $row["sensor1"] . "</td>";
            echo "<td>" . $row["sensor2"] . "</td>";
            echo "<td>" . $row["sensor3"] . "</td>";
            echo "<td>" . $row["sensor4"] . "</td>";
            echo "<td>" . $row["temp_lm35"] . "</td>";
            echo "<td>" . $row["temp"] . "</td>";
            echo "<td>" . $row["humidity"] . "</td>";
            echo "<td>" . $row["co2"] . "</td>";
            echo "<td>" . $row["ch4"] . "</td>";
            echo "<td>" . $row["lpg"] . "</td>";
            echo "<td>" . $row["bmp_temp"] . "</td>";
            echo "<td>" . $row["bmp_presion"] . "</td>";
            echo "<td>" . $row["bmp_altitud"] . "</td>";
            echo "<td>" . $row["fecha_hora"] . "</td>";
            echo "</tr>";
        }

        echo "</table>";
    } else {
        echo "No se encontraron registros";
    }

    // Cerrar la conexión a la base de datos
    $conn->close();
    ?>


# V2

## PHP y MySQL

    <?php
    // Configuración de la conexión a MySQL
    $host = 'localhost';
    $username = 'tu_usuario';
    $password = 'tu_contraseña';
    $database = 'mi_base_de_datos';

    // Conexión a MySQL
    $conn = mysqli_connect($host, $username, $password, $database);
    if (!$conn) {
      die('Error al conectar a MySQL: ' . mysqli_connect_error());
    }

    // Obtener datos desde la solicitud POST
    $sensor1Value = $_POST['sensor1Value'];
    $sensor2Value = $_POST['sensor2Value'];
    $sensor3Value = $_POST['sensor3Value'];
    $sensor4Value = $_POST['sensor4Value'];
    $tempValuelm35 = $_POST['tempValuelm35'];
    $tempValue = $_POST['tempValue'];
    $humidityValue = $_POST['humidityValue'];
    $co2 = $_POST['co2'];
    $ch4 = $_POST['ch4'];
    $lpg = $_POST['lpg'];
    $bmp_temp = $_POST['bmp_temp'];
    $bmp_presion = $_POST['bmp_presion'];
    $bmp_altitud = $_POST['bmp_altitud'];

    // Insertar los datos en la base de datos
    $sql = "INSERT INTO datos (sensor1Value, sensor2Value, sensor3Value, sensor4Value, tempValuelm35, tempValue, humidityValue, co2, ch4, lpg, bmp_temp,         bmp_presion, bmp_altitud) 
            VALUES ('$sensor1Value', '$sensor2Value', '$sensor3Value', '$sensor4Value', '$tempValuelm35', '$tempValue', '$humidityValue', '$co2', '$ch4', '$lpg', '$bmp_temp', '$bmp_presion', '$bmp_altitud')";

    if (mysqli_query($conn, $sql)) {
      echo "Datos insertados correctamente en la base de datos.";
    } else {
      echo "Error al insertar los datos: " . mysqli_error($conn);
    }

    // Cerrar la conexión a MySQL
    mysqli_close($conn);
    ?>

    CREATE TABLE datos (
      id INT AUTO_INCREMENT PRIMARY KEY,
      sensor1Value FLOAT,
      sensor2Value FLOAT,
      sensor3Value FLOAT,
      sensor4Value FLOAT,
      tempValuelm35 FLOAT,
      tempValue FLOAT,
      humidityValue FLOAT,
      co2 FLOAT,
      ch4 FLOAT,
      lpg FLOAT,
      bmp_temp FLOAT,
      bmp_presion FLOAT,
      bmp_altitud FLOAT
    );

## JS y MongoDB 

    // Importar los módulos requeridos
    const express = require('express');
    const bodyParser = require('body-parser');
    const mongoose = require('mongoose');

    // Configurar la aplicación Express
    const app = express();

    // Configurar el middleware de body-parser
    app.use(bodyParser.urlencoded({ extended: true }));
    app.use(bodyParser.json());

    // Conectar a MongoDB
    mongoose.connect('mongodb://localhost/mi_basededatos', { useNewUrlParser: true, useUnifiedTopology: true })
      .then(() => {
        console.log('Conectado a MongoDB');
      })
      .catch((err) => {
        console.error('Error al conectar a MongoDB', err);
        process.exit(1);
      });

    // Definir un esquema para los datos
    const dataSchema = new mongoose.Schema({
      sensor1Value: Number,
      sensor2Value: Number,
      sensor3Value: Number,
      sensor4Value: Number,
      tempValuelm35: Number,
      tempValue: Number,
      humidityValue: Number,
      co2: Number,
      ch4: Number,
      lpg: Number,
      bmp_temp: Number,
      bmp_presion: Number,
      bmp_altitud: Number
    });

    // Crear un modelo basado en el esquema
    const Data = mongoose.model('Data', dataSchema);

    // Definir rutas de la API
    app.get('/api/data', (req, res) => {
      // Obtener los datos de la base de datos
      Data.find()
        .then((data) => {
          res.json(data);
        })
        .catch((err) => {
          console.error('Error al obtener los datos', err);
          res.status(500).json({ error: 'Error al obtener los datos' });
        });
    });

    app.post('/api/data', (req, res) => {
      // Crear un nuevo objeto de datos
      const newData = new Data({
        sensor1Value: req.body.sensor1Value,
        sensor2Value: req.body.sensor2Value,
        sensor3Value: req.body.sensor3Value,
        sensor4Value: req.body.sensor4Value,
        tempValuelm35: req.body.tempValuelm35,
        tempValue: req.body.tempValue,
        humidityValue: req.body.humidityValue,
        co2: req.body.co2,
        ch4: req.body.ch4,
        lpg: req.body.lpg,
        bmp_temp: req.body.bmp_temp,
        bmp_presion: req.body.bmp_presion,
        bmp_altitud: req.body.bmp_altitud
      });

      // Guardar el nuevo objeto de datos en la base de datos
      newData.save()
        .then(() => {
          res.sendStatus(201);
        })
        .catch((err) => {
          console.error('Error al guardar los datos', err);
          res.status(500).json({ error: 'Error al guardar los datos' });
        });
    });

    // Iniciar el servidor
    const puerto = 3000;
    app.listen(puerto, () => {
      console.log(`Servidor escuchando en el puerto ${puerto}`);
    });

## MongoDB 

    // Importar el módulo mongoose
    const mongoose = require('mongoose');

    // Conectar a la base de datos MongoDB
    mongoose.connect('mongodb://localhost/nombre_basedatos', {
      useNewUrlParser: true,
      useUnifiedTopology: true
    })
      .then(() => {
        console.log('Conectado a MongoDB');
      })
      .catch((err) => {
        console.error('Error al conectar a MongoDB', err);
        process.exit(1);
      });

# JS y MySQL

    // Importar los módulos necesarios
    const express = require('express');
    const bodyParser = require('body-parser');
    const mysql = require('mysql');

    // Configurar la conexión a MySQL
    const connection = mysql.createConnection({
      host: 'localhost',
      user: 'tu_usuario',
      password: 'tu_contraseña',
      database: 'mi_base_de_datos'
    });

    // Conectar a MySQL
    connection.connect((err) => {
      if (err) {
        console.error('Error al conectar a MySQL:', err);
        process.exit(1);
      }
      console.log('Conectado a MySQL');
    });

    // Crear la aplicación Express
    const app = express();

    // Configurar el middleware body-parser
    app.use(bodyParser.urlencoded({ extended: true }));
    app.use(bodyParser.json());

    // Definir las rutas de la API
    app.get('/api/data', (req, res) => {
      // Consultar los datos en la base de datos
      connection.query('SELECT * FROM data', (err, results) => {
        if (err) {
          console.error('Error al consultar los datos:', err);
          res.status(500).json({ error: 'Error al consultar los datos' });
          return;
        }

        res.json(results);
      });
    });

    app.post('/api/data', (req, res) => {
      // Obtener los datos enviados desde el ESP32
      const { sensor1Value, sensor2Value, sensor3Value, sensor4Value, tempValuelm35, tempValue, humidityValue, co2, ch4, lpg, bmp_temp, bmp_presion, bmp_altitud } = req.body;

      // Insertar los datos en la base de datos
      const data = {
        sensor1Value,
        sensor2Value,
        sensor3Value,
        sensor4Value,
        tempValuelm35,
        tempValue,
        humidityValue,
        co2,
        ch4,
        lpg,
        bmp_temp,
        bmp_presion,
        bmp_altitud
      };

      connection.query('INSERT INTO data SET ?', data, (err, result) => {
        if (err) {
          console.error('Error al insertar los datos:', err);
          res.status(500).json({ error: 'Error al insertar los datos' });
          return;
        }

        res.sendStatus(201);
      });
    });

    // Iniciar el servidor
    const port = 3000;
    app.listen(port, () => {
      console.log(`Servidor escuchando en el puerto ${port}`);
    });
