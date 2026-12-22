# ESPHome HA Panel — GeekMagic Radar 360

Pannello tondo da 2,1" (360×360) per Home Assistant, basato su ESPHome + LVGL,
ricavato dal **GeekMagic Radar 360** (il "2.1" ADS-B Tracker" venduto su AliExpress).
Al posto del radar aerei mostra consumi e meteo presi da Home Assistant.
Niente blueprint: tutta la logica sta nello YAML.

<p align="center">
  <img src="docs/preview-consumo.png" alt="Pagina Consumo" width="300">
  <img src="docs/preview-meteo.png" alt="Pagina Meteo" width="300">
</p>

<sub>Anteprima renderizzata con la stessa UI su PC (ESPHome host + SDL, dati demo),
non una foto del dispositivo. Sul dispositivo il font è Roboto.</sub>

**Pagina Consumo**
- Arco ad anello con soglie colorate (verde / arancio / rosso), watt al centro
- Consumo secondario (es. un piano) in basso

**Pagina Meteo**
- Condizione e temperatura attuali, umidità e vento (entità `weather`)
- Previsioni dei prossimi 3 giorni: icona, massima e minima

**Tasto** (l'unico comando, non c'è touch)
- Pressione breve: pagina successiva (se lo schermo è spento, lo riaccende)
- Pressione lunga (≥ 1 s): schermo spento / acceso
- Esposto anche in HA come `binary_sensor` **Tasto**, utilizzabile nelle automazioni

**Da Home Assistant** si regolano: luminosità giorno e notte, orari della fascia notturna,
rotazione automatica delle pagine e relativo intervallo, schermo on/off.
Lo stato dello schermo e le impostazioni sopravvivono a uno stacco di corrente. Il sensore
diagnostico **Motivo schermo** dice chi l'ha acceso o spento l'ultima volta.
Nei primi 5 secondi dopo l'avvio il tasto è ignorato.

## Hardware

| | |
|---|---|
| Dispositivo | GeekMagic Radar 360, modello RD03, firmware di serie `radar21en` |
| Display | 2,1" tondo IPS 360×360, controller GC9B72-compatibile, SPI a 4 fili |
| MCU | ESP32-S3R8, 16 MB flash, 8 MB PSRAM octal |
| Ingressi | un tasto (GPIO38) |
| Non presenti | touch, I2C, seriale su USB (la USB-C porta solo alimentazione) |

Pinout e init sequence del pannello vengono dal lavoro di reverse engineering di
[scottbambrick/esphome-geekmagic-radar-360](https://github.com/scottbambrick/esphome-geekmagic-radar-360)
(MIT). Tutto l'hardware è isolato in `packages/hardware/`: il resto del progetto richiede
solo `tft_display`, `display_backlight` e gli script `btn_short` / `btn_long`.

## ⚠️ Prima di flashare: non si torna indietro

- Il firmware di serie **non è scaricabile** e il dispositivo non ha una partizione factory:
  dopo il primo flash l'originale è perso per sempre.
- La USB-C **non ha seriale**: non c'è recupero via cavo. Le reti di sicurezza sono
  - `safe_mode`: dopo 10 avvii falliti di fila parte in modalità minima (Wi-Fi + OTA);
  - l'**AP di fallback** "Radar Panel Fallback" con captive portal, se non trova il Wi-Fi.
- Per questo la prima build va fatta con credenziali Wi-Fi verificate e senza modifiche
  sperimentali al file hardware.

## Installazione

1. Configura il dispositivo con l'app o la web UI originale, così entra nella tua rete,
   e annota il suo IP.
2. Copia `radar-panel.example.yaml` nella cartella ESPHome e imposta le substitutions
   con le tue entità (tabella sotto). Lascia **`device_name: radar21en`**: il firmware di
   serie accetta solo binari con quel nome.
3. Aggiungi le chiavi di `secrets.example.yaml` al tuo `secrets.yaml`.
4. Compila e scarica il binario in **formato OTA** (`firmware.ota.bin`) dal menu
   *Download* della dashboard ESPHome.
5. Caricalo **una sola volta** tramite l'updater del firmware di serie:
   ```bash
   curl -X POST http://<ip-dispositivo>/api/ota \
        -H 'Content-Type: application/octet-stream' \
        --data-binary @firmware.ota.bin
   ```
   Se risponde `Expected radar21en firmware`, il nome nel YAML non è `radar21en`.
6. Da qui in poi gli aggiornamenti passano dal normale OTA di ESPHome. Se vuoi puoi
   rinominare il dispositivo (es. `radar-panel`): fai l'OTA all'IP, perché il vecchio
   nome mDNS sparisce.
7. In Home Assistant aggiungi il dispositivo dall'integrazione ESPHome.

## Previsioni a 3 giorni

Le entità `weather` non espongono più le previsioni come attributo: servono
`weather.get_forecasts`. In [`ha/forecast-template.yaml`](ha/forecast-template.yaml) c'è un
sensore template (trigger ogni ora, all'avvio e al reload) che crea `sensor.radar_forecast`
con gli attributi `d1_day`, `d1_cond`, `d1_hi`, `d1_lo` … `d3_*`, a partire da domani.
Incollalo nella configurazione di HA, cambia `weather.home` nella variabile `src` e
ricarica i template.

## Substitutions

| Chiave | Default | Note |
|---|---|---|
| `device_name` | `radar21en` | obbligatorio per il primo flash, poi libero |
| `ent_power_total` | `sensor.power_total` | W |
| `ent_power_sub` / `label_power_sub` | `sensor.power_sub` / `Primo piano` | consumo secondario |
| `power_warn` / `power_limit` | `4500` / `6000` | soglie colore in W |
| `power_limit_label` | `6 kW` | testo sotto i watt |
| `power_max_scale` | `7000` | fondo scala dell'arco |
| `ent_weather` | `weather.home` | stato = condizione; attributi `temperature`, `humidity`, `wind_speed` |
| `wind_unit` | `km/h` | solo testo, usa l'unità della tua entità |
| `ent_forecast` | `sensor.radar_forecast` | vedi sezione previsioni |
| `display_rotation` | `90` | orientamento corretto con il dispositivo sulla sua base; 0 / 90 / 180 / 270 |
| `brightness_day` / `brightness_night` | `80` / `10` | %, valori iniziali, poi da HA |
| `night_start` / `night_end` | `22` / `7` | ore, valori iniziali, poi da HA (uguali = niente notte) |
| `page_rotate_seconds` | `15` | valore iniziale, poi da HA |
| `log_level` / `lvgl_log_level` | `INFO` / `WARN` | |

## Struttura

```
packages/
  hardware/geekmagic-radar-360.yaml   display, retroilluminazione, tasto
  base.yaml                           wifi + AP fallback, api, ota, safe_mode, orario, luminosità
  ha_data.yaml                        entità HA (segnaposto via substitutions)
  ui.yaml                             interfaccia LVGL
ha/forecast-template.yaml             sensore previsioni per HA
radar-panel.example.yaml              esempio di deploy
secrets.example.yaml
```

## Limiti noti / TODO

- Provato su un Radar 360 reale (primo flash via `/api/ota`, poi OTA ESPHome).
- Nessun touch: tutta l'interazione passa dal tasto o da Home Assistant.

## Licenza

MIT. Progetto non affiliato a GeekMagic.
