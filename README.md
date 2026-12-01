# Mini-Biorreactor


>>Descripción

El proyecto consiste en el desarrollo de un minibiorreactor educativo con
agitación magnética y monitoreo de tres variables: temperatura, pH y velocidad
de agitación en revoluciones por minuto (RPM).

La temperatura se mide con un sensor impermeable DS18B20. El pH se estima a
partir de la señal analógica de un electrodo conectado a un módulo Gravity pH
V2.0. La velocidad de agitación se calcula a partir de los pulsos de un sensor
Hall KY-024 al pasar un imán. El motor paso a paso 28BYJ-48 de 5 V se acciona
mediante un módulo ULN2003.

El ESP32-S3 procesa las señales y muestra las lecturas en una pantalla OLED.
También crea una red Wi-Fi local y aloja un panel web con las mediciones en
tiempo real y los controles de agitación. El panel se abre en un navegador
conectado a la red del equipo.

## Estado del prototipo

| Función | Estado |
| --- | --- |
| Temperatura | Se observó una lectura en °C que se actualizaba en tiempo real en el panel. |
| pH | Se observó la lectura en tiempo real. El valor se estima con los parámetros iniciales del módulo. Queda pendiente calibrar la sonda con soluciones tampón. |
| Control de agitación | El panel recibió las órdenes y se observaron señales en las cuatro entradas del ULN2003. El giro del motor y la medición de RPM quedaron pendientes de verificar en la última prueba. |

## Arquitectura

>> Compilación y carga del software y App

1. Instalar Arduino IDE y el paquete de placas esp32 de Espressif Systems
2. Instalar las bibliotecas **OneWire**, **DallasTemperature** y **U8g2**.
3. Guardar el código publicado como `Minibiorreactor/Minibiorreactor.ino` y
   abrirlo en Arduino IDE.
4. Seleccionar **ESP32S3 Dev Module** y pulsar **Verificar**. Este paso puede
   hacerse con la PCB desenchufada.
5. Para la comprobación inicial, dejar `HABILITAR_MOTOR = false`. Usar
   `MODELO_OLED = 1 y Configurar la contraseña de la red local en `CLAVE`.
6. Con la alimentación del montaje ya revisada, conectar el puerto **COM/UART**
   del ESP32-S3 mediante un cable USB de datos, seleccionar el puerto en
   Arduino IDE y pulsar **Subir**.

## Puesta en marcha

1. Encender el equipo y conectarse a su red Wi-Fi **Minibiorreactor**.
2. Abrir **http://192.168.4.1** con el navegador. Si el dispositivo avisa
   que la red no tiene internet, mantener la conexión con el minibiorreactor.
3. Confirmar que el panel muestra la temperatura en °C y actualiza las
   lecturas. El panel y la OLED muestran un guion cuando aún no hay un dato
   válido para una variable.
4. Para calibrar el pH, medir los milivoltios estabilizados en tampones de
   pH 7 y pH 4. Guardarlos en `MV_PH7` y `MV_PH4`, respectivamente, y volver
   a cargar el firmware.
5. Una vez comprobada la alimentación y el funcionamiento del circuito del
   motor, habilitar `HABILITAR_MOTOR` y volver a cargar. El motor arranca
   detenido y sus controles se encuentran en el panel. La consigna se
   muestra en semipasos por segundo. Las RPM se calculan con los pulsos
   del Hall y aparecen cuando hay dos pulsos válidos.

## Demostración y validación

| Requerimiento | Procedimiento y referencia | Criterio de aceptación | Resultado |
| --- | --- | --- | --- |
| Mostrar la temperatura en tiempo real | En la demostración, abrir el panel con el DS18B20 conectado, cambiar la condición térmica de la sonda y observar la lectura. | El panel muestra un valor válido en °C y responde al cambio durante la prueba. La prueba es funcional. | Lectura en tiempo real observada previamente. Registrar el resultado del cambio de temperatura durante la demostración. |
| Adquirir la señal de pH y mostrar el valor calculado | Usar la foto o el video de la prueba previa. En una prueba con agua desionizada se registraron 1527 mV. Con los parámetros iniciales del firmware, esa entrada corresponde a un pH estimado de 6,85. | El ESP32 adquiere la señal y el panel muestra un valor de pH calculado. | Se observó el pH en el panel. Queda pendiente comprobar la exactitud con soluciones tampón. |
