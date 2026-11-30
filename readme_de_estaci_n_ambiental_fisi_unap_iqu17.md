# Estación Ambiental FISI-UNAP — Nodo `iqu17`

Repositorio y documentación técnica del nodo sensor ambiental desarrollado para el **Proyecto RSU 2026-II: Implementación de una Plataforma Web de Monitoreo de Gases Contaminantes en la Ciudad de Iquitos** (Facultad de Ingeniería de Sistemas e Informática — FISI, Universidad Nacional de la Amazonía Peruana — UNAP).

## Descripción del Proyecto

El nodo **`iqu17`** está basado en un microcontrolador **ESP32 DevKit V1** (30 pines, USB-C) encargado de adquirir señales analógicas de sensores de gases, convertirlas a concentraciones en partes por millón (`ppm`), sincronizar la marca de tiempo mediante NTP y transmitir periódicamente la telemetría en formato JSON vía **HTTP POST** con autenticación *Bearer token* hacia la API de la plataforma web ambiental.

La instalación se realizó en una zona frontal abierta y ventilada de un chalet en **Iquitos, Loreto, Perú**, acondicionando el circuito con resistencias, aislamiento con tubos termocontraíbles y hermetizado con silicona caliente para protegerlo frente a la humedad y lluvias del clima amazónico.

## Hardware y Mapeo de Pines

| Componente / Sensor | Pin / Canal en ESP32 | Acondicionamiento / Observación | Variable / Función |
| :--- | :--- | :--- | :--- |
| **MQ-7** (Monóxido de carbono) | `GPIO34` (`ADC1_CH6` / `D34`) | Divisor de tensión `10k/10k` (compensación `x2.0` en lectura de voltaje), `RL = 10.0 kΩ`, `R0 = 1.68` | `co_ppm` |
| **MQ-135** (Calidad del aire / $\text{CO}_2$ / $\text{NH}_3$) | `GPIO35` (`ADC1_CH7` / `D35`) | Divisor de tensión `10k/10k` (compensación `x2.0` en lectura de voltaje), `RL = 10.0 kΩ`, `R0 = 275` | `co2_ppm`, `nh4_ppm` |
| **MiCS-2714 MEMS** ($\text{NO}_2$) | `GPIO32` (`ADC1_CH4`) | Lectura directa de `0` a `3.3 V` (`leerVoltajeDirecto`) | `no2_ppm` (configurado en payload) |
| **Protección y armado físico** | — | Resistencias, tubos termocontraíbles y sellado con silicona caliente en ubicación ventilada | Protección eléctrica y ambiental |

## Arquitectura y Funcionamiento del Firmware

El firmware (`Estacion Ambiental FISI-UNAP - ESP32 DevKit V1`) se desarrolla y compila en **Arduino IDE** utilizando las librerías `WiFi.h`, `HTTPClient.h`, `time.h`, `math.h` y `WiFiClientSecure.h`:

1. **Inicialización (`setup()`):**
   * Configura el Monitor Serial a `115200` baudios y establece la resolución del ADC en 12 bits (`analogReadResolution(12)`).
   * Conecta el ESP32 a la red Wi-Fi de **2.4 GHz** (`NUÑEZP_2.4g`).
   * Sincroniza la hora local vía NTP (`pool.ntp.org`) con desfase de `-5 * 3600` segundos (`UTC-5`, hora de Perú) y sin horario de verano (`daylightOffset_sec = 0`).
2. **Ciclo de muestreo y envío (`loop()`):**
   * Ejecuta `enviarLecturaAPI()` cada `INTERVALO_ENVIO_MS = 60000` ms (**1 envío por minuto**).
   * Verifica la conexión Wi-Fi (reintentando con `WiFi.reconnect()` si se pierde) y obtiene la marca de tiempo en formato ISO-8601 (`%Y-%m-%dT%H:%M:%S-05:00`).
   * Calcula concentraciones logarítmicas (`calcularCoPpm`, `calcularCo2Ppm`, `calcularNh4Ppm`) a partir de la resistencia instantánea `Rs` y `calcularNo2Ppm` a partir del voltaje directo.
3. **Transmisión hacia la API:**
   * Envía un `POST` JSON al endpoint `https://fisiunap.edu.pe/estacion-ambiental/api/estaciones/iqu17/lecturas` con cabecera `Authorization: Bearer <apiToken>` y `Content-Type: application/json`, utilizando `WiFiClientSecure` (`setInsecure()` y `setHandshakeTimeout(30)`).
   * Estructura del cuerpo JSON transmitido:

```json
{
  "medido_en": "2026-11-29T19:00:00-05:00",
  "co2_ppm": 400.00,
  "co_ppm": 0.00,
  "nh4_ppm": 0.00,
  "no2_ppm": 0.0000
}
```

## Puesta en Marcha y Compilación

1. Instala **Arduino IDE** y el soporte para placas **ESP32** (`ESP32 Dev Module` / `ESP32 DevKit V1`).
2. Verifica que la ruta de usuario de Windows y del proyecto **no contenga espacios** para evitar errores en herramientas de compilación.
3. Abre el archivo `.ino` del nodo, revisa los parámetros de red (**Wi-Fi 2.4 GHz**), `estacionSlug` (`iqu17`), `apiToken` y constantes de calibración (`R0_MQ7`, `R0_MQ135`).
4. Conecta el ESP32 DevKit V1 por USB-C, selecciona el puerto COM correspondiente, compila y sube el firmware.
5. Abre el Monitor Serial a `115200` baudios para verificar la conexión Wi-Fi, la hora NTP y los códigos de respuesta HTTP (`200`/`201` en envíos exitosos).

## Problemas Frecuentes y Soluciones Aplicadas

* **Errores de compilación por rutas de Windows:** Se resolvieron trabajando desde un perfil de usuario sin espacios (`Marcelo`) en la ruta.
* **Fallas al conectar al Wi-Fi:** El ESP32 no opera en bandas de 5 GHz, por lo que se utilizó la red de **2.4 GHz** (`NUÑEZP_2.4g`).
* **Conexión rechazada / fallo TLS:** Se incorporó `WiFiClientSecure` con `client.setInsecure()` y `client.setHandshakeTimeout(30)` antes de `http.begin(client, endpointUrl)`.
* **Respuesta HTTP `401` (`Token invalido`):** Indica problema de autenticación con el *Bearer token* configurado en `apiToken`; debe verificarse que el token corresponda a la estación `iqu17` y esté vigente.

## Seguridad y Buenas Prácticas

* Antes de publicar el código en un repositorio público o compartirlo fuera del equipo, recuerda **ocultar o rotar** credenciales sensibles (`password` del Wi-Fi y `apiToken`) o moverlas a un archivo de configuración local no versionado.