# MQTT-ProyectoRedes

Servicio de monitoreo de red en Python que combina un **bot de Telegram**, pruebas de conectividad (`ping`) y publicación de resultados mediante **MQTT** (Proyecto de Redes de Comunicación de Datos).

## Arquitectura y Módulos

- [`bot.py`](bot.py): bot de Telegram (`python-telegram-bot`) con los comandos `/start`, `/destino`, `/monitorear` y `/detener` para consultar hosts puntuales o iniciar/detener monitoreo periódico.
- [`monitoring_service.py`](monitoring_service.py): clase `MonitoringService` que coordina el monitoreo continuo y el envío de métricas.
- [`network_monitor.py`](network_monitor.py): utilidades `ping_host()` y `parse_ping_output()` para ejecutar y parsear respuestas de `ping`.
- [`mqtt_client.py`](mqtt_client.py): clase `MQTTClient` sobre `paho-mqtt` para conectarse al broker y publicar mensajes en el tópico configurado.
- [`config.py`](config.py): carga variables de entorno con `python-dotenv`.
- [`docs/contexto-proyecto.md`](docs/contexto-proyecto.md): especificación original y guía detallada de contexto del proyecto.

## Requisitos

- Python 3.8+
- Dependencias en [`requirements.txt`](requirements.txt):
  - `python-telegram-bot>=20.8`
  - `python-dotenv==1.0.0`
  - `paho-mqtt==1.6.1`

## Instalación y Configuración

1. Crea y activa un entorno virtual e instala las dependencias:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

2. Crea un archivo `.env` en la raíz con las variables leídas por `config.py`:
```env
TELEGRAM_TOKEN=tu_token_de_telegram
MQTT_BROKER=direccion_del_broker
MQTT_PORT=1883
MQTT_TOPIC=topico/monitoreo
PING_COUNT=4
MONITOR_INTERVAL=5
```

## Ejecución

```bash
python3 bot.py
```

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).
