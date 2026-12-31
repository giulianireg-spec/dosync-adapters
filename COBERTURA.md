# Cobertura de marcas

Qué marcas de casa inteligente maneja la app DoSync, cuáles se pueden sumar y cuáles
no, en **Norteamérica (NA)**, **Latinoamérica (LA)** y **Europa (EU)**. Se actualiza cada
vez que se agrega un adaptador.

*Brand coverage of the DoSync app across North America, Latin America and Europe,
updated every time an adapter is added.*

Última revisión: **31 de diciembre de 2026** (DoSync 0.9.0 y hub 0.5.0: Z-Wave directo con un stick USB en el hub, sin Home Assistant ni Z-Wave JS UI; antes, DoSync 0.8.0 y hub 0.4.0: Zigbee directo con un adaptador USB en el hub, sin Home Assistant ni Zigbee2MQTT; portones y persianas con control remoto de radio, con un Broadlink RM Pro o RM4 Pro; los parlantes con Google Cast dicen un texto en voz alta; las lámparas Shelly Duo y Vintage; antes, las cámaras ONVIF pasan a probadas con una cámara real: foto, mover, video en vivo, avisos de movimiento y rutinas; antes, las cámaras ONVIF avisan movimiento, y persona si la cámara la distingue, para disparar rutinas; el hub puede mirar la foto con su detector o con IA, desde la 0.7.0; antes, el consumo de los enchufes de Home Assistant, Zigbee2MQTT, Hubitat y Homey sirve para rutinas, desde la 0.6.9; antes, Smart Life / Tuya pasa a probado con aparatos reales; se aclara que los ventiladores con control remoto se manejan por infrarrojo; antes, MQTT: el estado de los sensores llega en vivo; antes, se separa lo probado con el aparato real de lo probado solo con simuladores; antes, se sumaron las funciones propias de cada aparato: lo que sabe hacer más allá de prender y apagar; antes, MQTT genérico, las alarmas DSC con Envisalink, los sensores, Hubitat, Homey, Tailwind, Awair, Enphase, Drayton Wiser y los avisos de cámaras Nest).

## Cómo leer la tabla

| Marca | Significado |
|---|---|
| ✅ | Funciona hoy, **probado con el aparato real**. Entre paréntesis, cómo (red local, cuenta de la marca, infrarrojo). |
| ✅ 🧪 | Está hecho y pasa las pruebas con un simulador del protocolo de la marca, pero **todavía no se probó con el aparato real**. Puede fallar con un modelo o firmware que el simulador no cubre. |
| 🟢 | Se puede sumar: tiene protocolo público o un emparejamiento legítimo. Pendiente nuestro. |
| 🟡 | Se puede sumar, pero hay que registrar DoSync en el portal de la marca. |
| ↪ | No tiene integración directa, pero funciona a través de Home Assistant, SmartThings, Matter o infrarrojo. |
| ⛔ | No se integra: la marca no ofrece forma pública y DoSync no usa claves sacadas de sus apps. |
| ❓ | Falta confirmar en qué plataforma corre (muchas marcas locales son Tuya con otro nombre). |

**Sobre las cifras.** Las cuotas de mercado por marca y por país no son públicas: están en
informes pagos (GfK/NIQ, Circana, IDC, Counterpoint). Este relevamiento se armó con lo que
sí es verificable: líderes por categoría según IDC y Counterpoint, las marcas que venden las
grandes cadenas y marketplaces (Home Depot, Mercado Libre, Fravega, Amazon) y la plataforma
técnica de cada marca. El orden dentro de cada categoría es por presencia, de mayor a menor.

## Resumen

- **Funcionan hoy:** más de 80 marcas o familias, más cientos de aires, teles y equipos por infrarrojo.
  **Probadas con el aparato real:** Philips WiZ, Smart Life / Tuya, teles Samsung y Philips, teles y aires por infrarrojo
  (un aire Hyundai real) y parlantes Bluetooth. El resto (🧪) pasa las pruebas con simuladores de
  cada protocolo y falta probarlo con el aparato.
- **Sensores:** temperatura, humedad, CO₂, puerta, movimiento y agua desde Home Assistant,
  Zigbee2MQTT, ESPHome, SwitchBot, Netatmo y Bluetooth (BTHome / pvvx). Sirven para rutinas.
  También el consumo (W) de los enchufes que lo miden en Home Assistant, Zigbee2MQTT, Hubitat y
  Homey (desde la 0.6.9). El de los enchufes Shelly y Tapo por WiFi, todavía no.
- **Matter:** directo con el hub DoSync (computadora o Raspberry Pi), que hace de controlador:
  luces, enchufes, termostatos, persianas, cerraduras y sensores por WiFi o Ethernet. Probado con
  un aparato Matter simulado; falta probarlo con uno real. Los de Thread, todavía no.
- **Zigbee:** directo con el hub DoSync y un adaptador Zigbee USB, sin Home Assistant ni
  Zigbee2MQTT (desde el hub 0.4.0). El hub es el coordinador de la red y reconoce el mismo
  catálogo que Zigbee2MQTT, los Zigbee de Tuya incluidos: luces, enchufes, persianas, cerraduras,
  termostatos, ventiladores y sensores. Probado con un adaptador simulado; falta probarlo con uno real.
- **Z-Wave:** directo con el hub DoSync y un stick Z-Wave USB (Zooz ZST10 o ZST39, Aeotec Z-Stick,
  Home Assistant Connect ZWA-2…), sin Home Assistant ni Z-Wave JS UI (desde el hub 0.5.0). El hub es
  el controlador de la red, con la seguridad S2 (pide el PIN del aparato solo si el aparato lo pide) y
  la base de aparatos de zwave-js: llaves, dimmers, enchufes, persianas, cerraduras, portones,
  termostatos y sensores (puerta, movimiento, agua, temperatura, humedad, CO₂, consumo y batería). Si
  el stick ya tenía una red, sus aparatos aparecen solos. El stick y los aparatos tienen que ser de la
  misma región (la frecuencia cambia entre América y Europa). Probado con un controlador simulado;
  falta probarlo con uno real.
- **Controles remotos de radio (433 o 315 MHz):** portones y persianas, con un Broadlink RM Pro o
  RM4 Pro que aprende el código del control (desde la 0.8.0). Los de código variable (rolling
  code), que cambian el código en cada uso, no se pueden copiar.
- **Proyectos caseros:** cualquier equipo que se anuncie por MQTT (Tasmota, ESPHome, Shelly,
  OpenMQTTGateway, Raspberry Pi o ESP32 propios), sin Home Assistant.
- **Funciones propias (todo lo que el aparato sabe hacer):** ver la sección al final. Las
  plataformas que informan las capacidades de cada aparato las traen solas (Tuya, SmartThings,
  Home Assistant, Homey, Hubitat, MQTT, Zigbee2MQTT, ESPHome, Govee, Home Connect, Electrolux,
  LG ThinQ, Somfy, IKEA); en el resto van las que documenta cada protocolo.
- **Alarmas:** DSC con Envisalink (armar, desarmar con confirmación y zonas). Risco, Paradox y
  Ajax no publican un protocolo: por Home Assistant o SmartThings.
- **Próximos sin trámite (🟢):** SolarEdge (por Modbus local: su API en la nube pone la clave
  en la dirección, y DoSync no manda claves así).
- **Con registro en el portal de la marca (🟡):** Home Connect, TTLock, Honeywell Resideo,
  GE SmartHQ, Danfoss Ally y Google Home APIs. SmartThings sin vencimiento ya se puede: cada usuario
  registra su propia app de SmartThings (OAuth) y la app renueva el acceso sola; con un token
  pegado sigue venciendo a las 24 horas.
- **Huecos que no se pueden cubrir directo:** Ring, Arlo, Blink, Wyze, Eufy, Ecovacs, Shark,
  Whirlpool, Haier/hOn, Midea por la nube, Hive, MyQ y Amazon Alexa.

---

## Luces y enchufes

| Marca | Región | Estado |
|---|---|---|
| Philips Hue | NA · LA · EU | ✅ 🧪 (red local, con el puente; avisa si una lámpara no responde) |
| Philips WiZ | NA · LA · EU | ✅ (red local) |
| TP-Link Kasa | NA · LA | ✅ 🧪 (red local) |
| TP-Link Tapo | NA · LA · EU | ✅ 🧪 (red local) |
| Smart Life / Tuya y sus marcas: Positivo, Nexxt, Steren, Feit, Nedis, Lidl Livarno, Ledvance WiFi | NA · LA · EU | ✅ (red local o cuenta Tuya; **probado con aparatos reales**) |
| Calex (luces, tiras LED y enchufes) | EU | ✅ (es Tuya: los aparatos se pasan de la app Calex Smart a Smart Life) |
| Govee | NA · EU | ✅ 🧪 (red local o cuenta) |
| Xiaomi / Mi Home y Yeelight | LA · EU | ✅ 🧪 (red local) |
| Shelly | EU · NA | ✅ 🧪 (red local; también con contraseña, 1.ª y 2.ª generación; también las lámparas Duo y Vintage) |
| Sonoff (modo DIY) y Tasmota | LA · EU | ✅ 🧪 (red local; Tasmota también con contraseña) |
| IKEA DIRIGERA | EU · NA | ✅ 🧪 (red local) |
| LIFX, Nanoleaf, Elgato, WLED, Magic Home | NA · EU | ✅ 🧪 (red local) |
| Belkin Wemo | NA | ✅ 🧪 (red local) |
| Lutron Caséta Smart Bridge PRO y RA2 Select | NA | ✅ 🧪 (red local, protocolo de integración oficial de Lutron) |
| Lutron Caséta con el puente común | NA | ↪ (SmartThings o Home Assistant) |
| Leviton, Eve | NA · EU | ↪ (Matter o SmartThings) |
| Innr, Osram/Ledvance Zigbee, Aqara | EU · LA | ✅ 🧪 (con el adaptador Zigbee del hub DoSync) · ↪ (Zigbee2MQTT, deCONZ, Matter) |
| Llaves, dimmers y enchufes Z-Wave (Zooz, Aeotec, Fibaro, Leviton, GE/Jasco…) | NA · EU | ✅ 🧪 (con un stick Z-Wave en el hub DoSync; un enchufe doble, un aparato por toma) |
| Netzhome, Tecnolite Connect | LA (México) | ❓ |
| Intelbras Izy, Ekaza | LA (Brasil) | ❓ |
| Wyze, Meross, GE Cync | NA | ⛔ |

## Teles y video

| Marca | Región | Estado |
|---|---|---|
| Samsung | NA · LA · EU | ✅ (red local) |
| LG | NA · LA · EU | ✅ 🧪 (red local) |
| TCL (Google TV o Roku TV) | NA · LA · EU | ✅ 🧪 (red local) |
| Hisense con Google TV o Roku TV | NA · LA · EU | ✅ 🧪 (red local) |
| Hisense con VIDAA | NA · LA · EU | ↪ (infrarrojo) · ⛔ por red |
| Sony Bravia | NA · LA · EU | ✅ 🧪 (control por IP oficial de Sony; las que tienen Google TV, también como Android TV) |
| Philips | EU · LA | ✅ (red local) |
| Roku | NA · LA | ✅ 🧪 (red local) |
| Amazon Fire TV y aparatos Android | NA · LA · EU | ✅ 🧪 (ADB en la red local) |
| Chromecast / Google TV Streamer | NA · LA · EU | ✅ 🧪 (red local) |
| Vizio | NA | ✅ 🧪 (red local) |
| Panasonic (hasta 2018) | EU · LA | ✅ 🧪 (red local) |
| Xiaomi, Sharp, Noblex, BGH y otras con Android TV | LA · EU | ✅ 🧪 (red local) |
| Cualquier tele con control remoto | todas | ✅ (infrarrojo) |
| Apple TV | NA · EU | ⛔ |

## Audio

| Marca | Región | Estado |
|---|---|---|
| Sonos | NA · EU | ✅ 🧪 (red local) |
| Bose SoundTouch | NA · EU | ✅ 🧪 (red local) |
| Denon / Marantz / HEOS, Yamaha MusicCast, Onkyo / Pioneer | NA · EU | ✅ 🧪 (red local) |
| Google Nest y parlantes con Google Cast (JBL, Sony) | NA · LA · EU | ✅ 🧪 (red local; también dicen un texto en voz alta, ahora o a una hora) |
| Parlantes Bluetooth (LG XBOOM, JBL) | todas | ✅ (Bluetooth) |
| Amazon Echo, Apple HomePod | NA · LA · EU | ⛔ |

## Aires acondicionados y climatización

| Marca | Región | Estado |
|---|---|---|
| Cualquier aire con control remoto: BGH, Philco, Surrey, Carrier, Midea, Hisense, Mirage, Fujitsu, Hitachi | todas | ✅ (infrarrojo, biblioteca de cientos de modelos; escribir BGH muestra los Midea, porque el BGH Silent Air usa sus mismos códigos) |
| Hyundai (aires) | LA | ✅ (infrarrojo; **probado con un aire real** desde el emisor del celular, modelo HY6INV) |
| Ventiladores con control remoto | todas | ✅ 🧪 (infrarrojo: de la biblioteca o aprendiendo los botones del control) |
| LG ThinQ | NA · LA · EU | ✅ 🧪 (cuenta de la marca) |
| Samsung WindFree | NA · LA · EU | ✅ 🧪 (SmartThings) |
| Daikin | EU · NA | ✅ 🧪 (red local) |
| Gree | LA · EU | ✅ 🧪 (red local) |
| Google Nest (termostatos) | NA · EU | ✅ 🧪 (cuenta de la marca) |
| tado° | EU | ✅ 🧪 (cuenta de la marca) |
| Netatmo / Legrand / BTicino | EU | ✅ 🧪 (cuenta de la marca) |
| Bosch Smart Home, Homematic, FRITZ!DECT | EU | ✅ 🧪 (red local) |
| Drayton Wiser | EU (Reino Unido) | ✅ 🧪 (red local, con la clave del modo Setup del hub) |
| Válvulas de radiador Tuya Zigbee (EZAIOT y otras marcas Smart Life, con su gateway) | EU | ✅ (cuenta Tuya, **probado con válvulas reales**: temperatura pedida y medida, de a medio grado; el modo propio de cada válvula como función) |
| Termostatos Tuya Zigbee de caldera o bomba de calor (con su gateway), aunque no sigan el conjunto estándar de Tuya | EU | ✅ (cuenta Tuya, **probado con uno real**: se toman del modelo del aparato; encendido, temperatura y sus programas como funciones) |
| Termostatos Z-Wave | NA · EU | ✅ 🧪 (con un stick Z-Wave en el hub DoSync: temperatura pedida, en °C aunque el aparato use °F; los modos que tenga; prender vuelve al último modo) |
| Honeywell / Resideo (Lyric, T-series) | NA · EU | 🟡 (programa de desarrolladores de Resideo) |
| Danfoss Ally | EU | 🟡 (API oficial con registro) |
| ecobee | NA | ↪ (Home Assistant; no da claves nuevas a desarrolladores) |
| BGH Smart Control (su nube cerró el 31/12/2025; el kit HPA4911 se maneja por la red local), Mitsubishi (MELCloud, Kumo), Midea por la nube, Hisense ConnectLife, Fujitsu FGLair | todas | ↪ (infrarrojo) · ⛔ por la nube |
| Hive | EU (Reino Unido) | ⛔ |

## Electrodomésticos

| Marca | Región | Estado |
|---|---|---|
| Samsung | NA · LA · EU | ✅ 🧪 (SmartThings) |
| LG ThinQ | NA · LA · EU | ✅ 🧪 (cuenta de la marca) |
| Electrolux / AEG / Frigidaire | NA · LA · EU | ✅ 🧪 (cuenta de la marca) |
| Miele | EU · NA | ✅ 🧪 (cuenta de la marca) |
| Bosch / Siemens / Neff / Balay (Home Connect) | EU · NA · LA | 🟡 (registro en Home Connect) |
| GE Appliances (SmartHQ) | NA | 🟡 (programa de desarrolladores SmartHQ) |
| Aparatos sin conexión (microondas, cafetera) | todas | ✅ 🧪 (enchufe inteligente) |
| Whirlpool, Haier / Candy (hOn), Midea | todas | ⛔ (↪ SmartThings si la marca lo permite) |

## Cerraduras y portones

| Marca | Región | Estado |
|---|---|---|
| Nuki | EU | ✅ 🧪 (red local) |
| Tedee | EU | ✅ 🧪 (red local) |
| SwitchBot | NA · EU | ✅ 🧪 (cuenta de la marca) |
| Portones con ratgdo / ESPHome | NA | ✅ 🧪 (red local) |
| Tailwind (portones) | NA | ✅ 🧪 (red local) |
| Portones con control remoto de radio (433 o 315 MHz) | todas | ✅ 🧪 (con un Broadlink RM Pro o RM4 Pro, que aprende el código del control; como un botón suele abrir y cerrar, DoSync pregunta antes; los de código variable no se pueden copiar) |
| TTLock y las cerraduras chinas que lo usan | LA · EU | 🟡 (registro en su plataforma abierta) |
| Yale / August, Schlage, Kwikset, Level | NA · EU | ↪ (Matter o Home Assistant) · ✅ 🧪 las que tienen módulo Z-Wave (ver abajo) |
| Cerraduras y portones Z-Wave | NA · EU | ✅ 🧪 (con un stick Z-Wave en el hub DoSync; destrabar y abrir piden confirmación) |
| Samsung (cerraduras SDS) | LA · NA | ↪ (SmartThings) |
| Intelbras | LA (Brasil) | ❓ |
| Chamberlain MyQ | NA | ⛔ |

## Cámaras

| Marca | Región | Estado |
|---|---|---|
| Toda cámara ONVIF (Dahua, Imou, Amcrest, Ezviz y otras) | todas | ✅ (red local: foto, mover y **video en vivo** por RTSP; avisos de movimiento por ONVIF y rutinas con ellos; **probado con una cámara real** Imou IPC-K7CP-3H1WE. El aviso de persona, solo en las que lo mandan por ONVIF, sigue sin probar con una real) |
| Hikvision, Dahua y Reolink (por su propio protocolo) | todas | ✅ 🧪 (red local: foto y video en vivo; si tienen ONVIF, también por la fila de arriba) |
| TP-Link Tapo (cámaras) | NA · LA · EU | ✅ 🧪 (ONVIF en el puerto 2020, foto y video en vivo) |
| Google Nest (cámaras y timbres) | NA · EU | ✅ 🧪 (avisos de movimiento, personas y timbre por Pub/Sub; sin fotos: la API solo da video en vivo) |
| Intelbras Mibo | LA (Brasil) | ❓ (ONVIF según el modelo) |
| Ring, Arlo, Blink, Wyze, Eufy | NA · EU | ⛔ |

## Aspiradoras robot

| Marca | Región | Estado |
|---|---|---|
| iRobot Roomba / Braava | NA · LA · EU | ✅ 🧪 (red local) |
| Xiaomi, Roborock y Dreame vinculados a Mi Home | LA · EU · NA | ✅ 🧪 (red local) |
| Roborock y Dreame con su propia app | todas | ⛔ (↪ Home Assistant) |
| Ecovacs, Shark, Eufy, Narwal | todas | ⛔ |

## Persianas y cortinas

| Marca | Región | Estado |
|---|---|---|
| Somfy TaHoma | EU · LA | ✅ 🧪 (red local) |
| Hunter Douglas PowerView | NA · EU | ✅ 🧪 (red local) |
| IKEA, SwitchBot Curtain | EU · NA | ✅ 🧪 |
| Lutron Serena | NA | ✅ 🧪 (con Smart Bridge PRO o RA2 Select) |
| Persianas y toldos con control remoto de radio (433 o 315 MHz) | todas | ✅ 🧪 (con un Broadlink RM Pro o RM4 Pro, que aprende el código del control; los de código variable no se pueden copiar) |
| Persianas Zigbee | todas | ✅ 🧪 (con el adaptador Zigbee del hub DoSync) |
| Persianas Z-Wave | NA · EU | ✅ 🧪 (con un stick Z-Wave en el hub DoSync: abrir, cerrar, posición y parar) |

## Sensores (temperatura, humedad, CO₂, puerta, movimiento, agua)

Un sensor no se maneja: mide, y sus lecturas disparan rutinas ("si el baño pasa de 70 % de
humedad, prendé el extractor") o se consultan sin IA ("¿qué humedad hay en el baño?").

| Marca o fuente | Región | Estado |
|---|---|---|
| Cualquier sensor en Home Assistant (Zigbee, Z-Wave, Matter, Aqara, Sonoff…) | todas | ✅ 🧪 (red local) |
| Cualquier sensor en Zigbee2MQTT (Aqara, Sonoff, Tuya Zigbee, IKEA…) | todas | ✅ 🧪 (red local; al instante si el broker retiene los mensajes) |
| Sensores Zigbee con el adaptador Zigbee del hub DoSync (Aqara, Sonoff, Tuya Zigbee, IKEA…) | todas | ✅ 🧪 (sin Home Assistant ni Zigbee2MQTT; avisan al instante, y un sensor de puerta conserva su estado después de un corte de luz) |
| Sensores Z-Wave con un stick en el hub DoSync (Aeotec, Zooz, Fibaro…) | NA · EU | ✅ 🧪 (puerta, movimiento, agua, temperatura, humedad, CO₂, consumo y batería; avisan al instante) |
| Placas ESPHome con sensores (DHT, BME280, SCD40, PIR, contacto) | todas | ✅ 🧪 (red local) |
| SwitchBot Meter, Meter Plus, Meter Pro (CO₂), Outdoor, Hub 2, puerta, movimiento, agua | todas | ✅ 🧪 (cuenta de la marca) |
| Netatmo estación meteorológica y Healthy Home Coach | EU · NA | ✅ 🧪 (cuenta de la marca; si se conectó antes, volver a conectar) |
| Shelly BLU (puerta, movimiento, H&T) | todas | ✅ 🧪 (Bluetooth, BTHome) |
| Termómetros Xiaomi LYWSD03MMC y similares con firmware pvvx o ATC | todas | ✅ 🧪 (Bluetooth) |
| Termómetros Xiaomi con el firmware original | todas | ↪ (cifran con una clave de la nube de Xiaomi: por Home Assistant) |
| Shelly H&T y Door/Window por WiFi | todas | ↪ (duermen para ahorrar pila: por Home Assistant o MQTT) |
| Sensores Tuya / Smart Life | todas | ✅ 🧪 los Zigbee, con el adaptador Zigbee del hub DoSync · ↪ (por Home Assistant o Zigbee2MQTT) |
| Awair (Element, Omni, Mint) | NA | ✅ 🧪 (red local) |
| Hubitat y Homey: cualquier sensor que tengan | NA · EU | ✅ 🧪 (red local) |
| Enphase: producción solar y consumo (W) | NA · EU | ✅ 🧪 (red local) |
| Google Nest: movimiento en cámaras y timbres | NA · EU | ✅ 🧪 (avisos por Pub/Sub) |
| Cámaras ONVIF: movimiento y persona | todas | ✅ movimiento, probado con una cámara real; 🧪 persona (red local, avisos ONVIF; con un hub, "solo si la cámara ve una persona, un animal o un vehículo" mirando la foto con el detector del hub o con IA) |

## Alarmas

Desarmar siempre espera la confirmación de una persona, venga la orden de donde venga.

| Marca | Región | Estado |
|---|---|---|
| DSC PowerSeries y Neo con Envisalink (EVL-3, EVL-4, UNO) | NA · LA | ✅ 🧪 (red local, TPI publicado por Eyez-On) |
| Honeywell / Ademco Vista con Envisalink | NA | 🟢 (mismo módulo, otro dialecto del TPI) |
| Cualquier alarma en Home Assistant o SmartThings | todas | ↪ |
| Risco (LightSYS, Agility) | EU · LA | ↪ (sin protocolo publicado: por Home Assistant) |
| Paradox (IP150) | EU · LA | ↪ (sin protocolo publicado: por Home Assistant) |
| Ajax | EU · LA | ⛔ (sin API abierta) |
| Garnet, X-28 y otras centrales locales | LA (Argentina) | ❓ (falta confirmar si tienen interfaz documentada) |

## Proyectos caseros (Raspberry Pi, ESP32, MQTT)

| Fuente | Región | Estado |
|---|---|---|
| Cualquier equipo con descubrimiento MQTT (Tasmota, ESPHome, Shelly, OpenMQTTGateway, Frigate, scripts propios) | todas | ✅ 🧪 (broker de la casa; luces, enchufes, persianas, cerraduras y sensores; el estado llega en vivo, al instante, con una sola conexión al broker. El descubrimiento se probó con un sensor de movimiento real en una Raspberry Pi; el estado en vivo, con un broker Mosquitto local) |
| Placas ESPHome por su API nativa | todas | ✅ 🧪 (red local) |
| Tasmota, WLED, Sonoff DIY por HTTP | todas | ✅ 🧪 (red local) |
| Impresoras 3D con OctoPrint o Klipper | todas | ✅ 🧪 (red local) |
| Raspberry Pi sin MQTT ni Home Assistant | todas | ↪ (publicar por MQTT con [descubrimiento](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery)) |

## Energía y calidad del aire

| Marca | Región | Estado |
|---|---|---|
| Shelly EM, enchufes con medición | todas | ↪ (el consumo, por Home Assistant, Zigbee2MQTT, Hubitat o Homey; leído directo por WiFi, todavía no) |
| Enphase (solar) | NA · EU | ✅ 🧪 (red local, con el token de Enlighten) |
| SolarEdge (solar) | NA · EU | 🟢 (Modbus TCP local, SunSpec; la API en la nube lleva la clave en la dirección) |
| Awair (calidad del aire) | NA | ✅ 🧪 (red local) |
| Rachio (riego) | NA | ✅ 🧪 (cuenta de la marca) |
| Emporia, Sense | NA | ⛔ |

## Centrales y ecosistemas

| Marca | Región | Estado |
|---|---|---|
| Home Assistant | todas | ✅ 🧪 (red local) |
| Samsung SmartThings | todas | ✅ 🧪 (cuenta) · 🟡 para que el acceso no venza |
| Zigbee2MQTT, deCONZ, ESPHome, Homematic CCU | todas | ✅ 🧪 (red local) |
| Zigbee directo (un adaptador Zigbee USB en el hub DoSync) | todas | ✅ 🧪 (el hub es el coordinador de la red y reconoce el catálogo de Zigbee2MQTT; probado con un adaptador simulado, falta con uno real) |
| Z-Wave directo (un stick Z-Wave USB en el hub DoSync) | todas (el stick y los aparatos, de la misma región) | ✅ 🧪 (el hub es el controlador de la red, con seguridad S2 y la base de aparatos de zwave-js; si el stick ya tenía aparatos, aparecen solos; probado con un controlador simulado, falta con uno real) |
| Matter (por WiFi o Ethernet: luces, enchufes, termostatos, persianas, cerraduras y sensores) | todas | ✅ 🧪 directo con el hub DoSync en una computadora o Raspberry Pi: el hub es el controlador y se suma cada aparato con su código. Thread todavía no (hace falta un border router). También por Home Assistant |
| Hubitat | NA | ✅ 🧪 (red local, Maker API) |
| Homey Pro | EU | ✅ 🧪 (red local, clave API) |
| Klipper / OctoPrint (impresoras 3D) | todas | ✅ 🧪 (red local) |
| Apple Home, Amazon Alexa | todas | ⛔ (no tienen API para Android) |

---

## Fuentes consultadas

- Counterpoint Research, participación global de televisores (T1 2026): https://counterpointresearch.com/insights/global-tv-market-share
- Omdia, envíos de televisores T4 y crecimiento en Latinoamérica: https://www.pulse.bot/hardware/news/omdia-global-q4-tv-shipments-flat-despite-chinese-market-decline-b77d3d6d-41e4-4e5a-9740-caee6b919741
- Aspiradoras robot, concentración del mercado y datos de IDC: https://www.marketresearch.com/Prof-Research-v4036/Global-Robot-Vacuum-Cleaner-Consolidation-44817065/ · https://global.chinadaily.com.cn/a/202603/16/WS69b7361fa310d6866eb3deb7.html
- Europa, líderes de casa inteligente (Signify, Bosch, Legrand, Somfy): https://www.gminsights.com/industry-analysis/europe-smart-home-market
- Aires en Argentina (BGH, Philco, Surrey, TCL, Hisense): https://www.cronista.com/negocios/exploto-la-venta-de-aires-acondicionados-a-que-precios-se-consiguen-los-mas-demandados · https://mejorescompras.com.ar/mas-vendidos/mejores-aires-acondicionados-hot-sale-2026
- BGH: el control del Silent Air es del protocolo de Midea: https://alexisbalbachan.github.io/blog/2026/02/21/Decoding-Midea-BGH-Silent-Air-IR-Protocol.html · el cierre de la nube de BGH Smart Control y el manejo local del kit: https://community.home-assistant.io/t/bgh-smart-control-is-dead-long-live-to-local-bgh-smart-control/974020 · https://github.com/arpena/hpa4911
- México, oferta de casa inteligente en Home Depot y tendencias de Tecnolite: https://www.homedepot.com.mx/s/inteligentE · https://cdn.uc.assets.prezly.com/305eb170-5672-404c-b394-a9c0e84644da/-/inline/no/Tecnolite_PR_Mayo2023_Hogares%20inteligentes%20TENDENCIA_V1%20(1).pdf
- Brasil, Positivo e Intelbras: https://www.tecmundo.com.br/produto/284446-tudo-voce-precisa-saber-comprar-artigos-inteligentes.htm · https://academia.nubimetrics.com/br/smart-home-produtos-em-alta-e-commerce
- Climatización en el Reino Unido (Hive, Resideo, Drayton Wiser): https://community.openhab.org/t/resideo-api-binding-for-honeywell-thermostats-and-sensors/159903 · https://community.home-assistant.io/t/recommended-a-heating-control-in-the-uk-for-ha/125725
- Aqara Hub M3 como puente Matter local: https://home-assistant.io/blog/2024/09/03/aqara-joins-works-with-home-assistant/

---

## Funciones propias por marca

Además de las acciones comunes (prender, brillo, color, temperatura, abrir, volumen…), cada
aparato muestra en sus controles lo que sabe hacer, y la IA también puede usarlo. Lo delicado
(sirenas, cerraduras, temperaturas de impresoras 3D) espera la confirmación de una persona.

| Marca o plataforma | Qué se suma | De dónde sale |
|---|---|---|
| Tuya / Smart Life (y sus marcas) | Todas las funciones del aparato: modos, niveles, temporizadores, traba para chicos… | Especificación de cada aparato (o su modelo, si no sigue el estándar) |
| SmartThings | Los comandos de cada capacidad con sus valores | Definiciones de capacidades |
| Home Assistant | Listas, números, botones, sirenas y textos | Entidades del usuario |
| Homey · Hubitat | Capacidades que se pueden cambiar · comandos sin parámetros | Lo que informa el hub |
| MQTT · Zigbee2MQTT · ESPHome | Listas, números, botones, sirenas y textos · todo lo que expone cada aparato | Anuncios de cada equipo |
| Govee (nube) | Escenas, modos, música, blanco en kelvin, oscilación | API de capacidades |
| SwitchBot | Por modelo: modos de purificadores y humidificadores, viento de ventiladores, potencia de robots, efectos de luces, canal y botones aprendidos de controles IR | Tablas de comandos oficiales |
| Home Connect · Electrolux · LG ThinQ | Programas y ajustes · lo escribible que declara · lo escribible del perfil | Lo que informa cada aparato |
| Miele | Elegir programa, superfrío, supercongelado, luz, campana, modo sabático | Acciones permitidas en el momento |
| Cámaras ONVIF (Imou, Dahua, Hikvision, Reolink, Tapo…) | Mover, zoom, posiciones guardadas, salidas (sirena) y, desde la 0.9.0, una sirena por el parlante de la cámara si lo ofrece por la red (🧪, probada con una cámara simulada) | Perfil ONVIF de la cámara |
| Teles Samsung · LG · Sony · Android (ADB) | Escribir en el buscador y Enter; en Android, más teclas | Protocolo local de cada tele |
| Philips TV · Android TV · Vizio · Panasonic · Roku · Kodi | Botones del control, volumen exacto, Ambilight · más teclas · volumen · buscar · escribir | Protocolo local |
| Chromecast · Onkyo/Pioneer · Denon HEOS · Sonos · Bose · Denon AVR · Yamaha | Volumen exacto, entradas, modo de sonido, presets, repetir/aleatorio, graves/agudos | Protocolo local |
| WiZ · LIFX · Yeelight · Magic Home · Govee (red) · TP-Link · WLED · Hue · Nanoleaf · Tasmota · Shelly | Escenas, blanco en kelvin, efectos, velocidad, presets, apagado programado, luz piloto, "prender por un rato" | Protocolo local |
| Gree · Daikin | Luz del panel, X-Fan, ionizador, aletas · aletas, niveles, Streamer | Protocolo local |
| Roborock · Roomba | Potencia, volumen, "¿dónde estás?", limpieza puntual · vaciar en la base, potencia, pasadas | Protocolo local |
| Nuki · Rachio · Nest · tado° · Netatmo · FRITZ!Box · Somfy · IKEA DIRIGERA | Lock 'n' Go y Opener · regar N minutos y postergar por lluvia · ventilar · prender por un rato y modo de la casa · calefacción al máximo y modo · Boost y ventana abierta · posición favorita y lamas · blanco, traba y luz de estado | API oficial de cada marca |
| OctoPrint · Klipper | Temperaturas de cama y extrusor, llevar al origen, parada de emergencia | API local |

**Todavía sin funciones propias** (solo lo común, porque su protocolo no ofrece más o no está
documentado): Broadlink (enchufes), Tedee, Hunter Douglas PowerView, Lutron, Bosch Smart Home,
Homematic, Drayton Wiser, Tailwind, Awair, Enphase, Envisalink, Elgato, myStrom, Wemo, Shelly
persianas y dimmers, Tasmota relés, y los purificadores y lámparas Xiaomi que no son Roborock.

