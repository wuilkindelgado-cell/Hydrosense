# Hydrosense

Plataforma de monitoreo para un **huerto hidropónico**: sensores y cámara envían datos a un servidor, que los guarda, los muestra en un panel web y avisa por Telegram cuando algo sale de rango. Proyecto hecho en equipo.

## Cómo funciona

```
Sensores ──MQTT──► Raspberry Pi (Mosquitto) ──► Servidor FastAPI ──► Panel web (Chart.js)
Cámara ─────────────────────────────────────────────────┘   │
                                                           └─► Alertas por Telegram
```

- Los nodos con sensores publican lecturas por **MQTT**; un ESP32 con pantalla LCD muestra los valores en el huerto.
- El servidor (**FastAPI**) recibe las lecturas y las imágenes de la cámara, las procesa (**OpenCV**) y las expone al panel.
- El panel es una página web en JavaScript con gráficos en **Chart.js**.
- El servidor se desplegó en **DigitalOcean**.

## Contenido del repo

El código está comprimido en archivos `.rar`:

- `SERVIDOR HUERTO.rar`: servidor del huerto
- `files.rar`
- `señales.rar`

Para revisarlo, descarga el repo y extrae cada `.rar` con WinRAR o 7-Zip.

**Tecnologías:** ESP32, Raspberry Pi, MQTT (Mosquitto), Python, FastAPI, OpenCV, JavaScript, Chart.js, Telegram Bot API, DigitalOcean.
