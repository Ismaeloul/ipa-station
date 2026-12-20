# IPA Station

Una app para tu Umbrel que instala y **refirma sola** apps de iPhone, usando tu
Apple ID gratuito. Arrastras un IPA al panel web y aparece en el telefono. Sin
cable, sin ordenador encendido y sin los 99 euros al ano de Apple.

---

## Como funciona

```
                      ┌───────────────────────────────────┐
   Tu navegador ─────▶│  IPA Station (Umbrel, 24/7)       │
   (movil o PC)       │                                   │
                      │   jas ──── panel web + firmador   │
                      │    │                              │
                      │    └── anisette ──▶ Apple         │
                      └──────────────┬────────────────────┘
                                     │  red local, puerto 49152
                                     ▼
                              ┌─────────────┐
                              │   iPhone    │  sin apps que instalar,
                              │  iOS 26.6   │  sin VPN, sin cable
                              └─────────────┘
```

**Las dos piezas:**

- **jas** ([jkcoxson/jas](https://github.com/jkcoxson/jas)) — el panel. Pide el
  certificado a Apple con tu Apple ID, firma el IPA y se lo manda al iPhone por
  la red. Un temporizador revisa cada 2 horas qué apps están a punto de caducar
  y las refirma con 3 días de margen.
- **anisette** ([Dadoum/anisette-v3-server](https://github.com/Dadoum/anisette-v3-server))
  — le demuestra a Apple que la petición viene de un dispositivo suyo. Sin esto
  un Apple ID gratuito no puede sacar certificados. Es tuyo, así que no dependes
  de ningún servidor público de terceros.

**Por qué el iPhone no instala nada:** el servidor llama al teléfono, no al
revés. Eso evita el choque de VPNs de iOS (solo puede haber un túnel activo, así
que SideStore y Tailscale no pueden convivir) y además **te deja libre uno de los
tres huecos de apps** que permite Apple.

### Los límites de Apple, que siguen ahí

| Límite | Valor | Cómo se lleva |
|---|---|---|
| Apps simultáneas | 3 | Con LiveContainer se esquiva (ver más abajo) |
| App IDs por semana | 10 | Cada app nueva gasta uno; los refrescos no |
| Vida del certificado | 7 días | El servidor refirma solo, tú no haces nada |

---

## Lo que necesitas

- El Umbrel encendido y con acceso por SSH.
- Este PC con Windows y un cable, **una sola vez**, para emparejar el iPhone.
- **Apple Devices** (Microsoft Store) o iTunes instalado en Windows: aporta el
  driver USB que necesita la herramienta de emparejamiento.
- Un Apple ID. Recomendación: **crea uno aparte solo para esto**. Firmar apps
  gasta App IDs y deja rastro en la cuenta; no mezcles con tu Apple ID personal.

---

## Parte A — Compilar las imágenes

jas no publica imagen de Docker, así que la construimos nosotros. Lo hace
**GitHub Actions** (`.github/workflows/build-images.yml`) y las deja en
`ghcr.io`, que es público:

```
ghcr.io/ismaeloul/ipa-station-jas
ghcr.io/ismaeloul/ipa-station-anisette
```

El Umbrel solo hace `docker pull`. No hace falta SSH ni `sudo`.

El workflow salta solo al subir cualquier cambio en `docker/` y también se
puede lanzar a mano desde la pestaña *Actions*. La etiqueta de cada imagen la
lee del compose de la app (`umbrel/ismaeloul-ipa-station/docker-compose.yml`),
así que **sacar una versión nueva** es:

1. Subir la versión de la imagen en ese compose y hacer el cambio en `docker/`.
2. `git push`. jas tarda unos 20-30 minutos la primera vez; el anisette, unos
   pocos.
3. Copiar el digest que imprime el workflow (`...@sha256:...`) al compose, para
   que la app instale exactamente esa imagen.

**Compilar en el NAS, como plan B.** `scripts/build-on-umbrel.sh` sigue ahí:
compila en el propio Umbrel (40-90 minutos, con `sudo`) y publica en un
registro local, `localhost:5000/ipa-station/...`. Solo sirve si el compose
apunta a ese registro en vez de a `ghcr.io`; úsalo si GitHub no está
disponible o quieres probar una imagen sin publicarla.

> **Sobre las versiones fijadas.** Los dos Dockerfile clavan un commit concreto
> de upstream (`JAS_REF` y `ANISETTE_REF`). jas no tiene releases y su `master`
> puede romper la compilación cualquier día, así que actualizar es cambiar ese
> SHA a conciencia, no arrastrar lo que haya ese día.

---

## Parte B — Instalar la app en Umbrel

Mismo flujo que Ace Player Neo.

```bash
cp -r umbrel/ismaeloul-ipa-station <ruta>/umbrel-app-store/
cd <ruta>/umbrel-app-store
git add ismaeloul-ipa-station
git commit -m "Anade IPA Station"
git push
```

Y en la UI de Umbrel: tu tienda → actualizar → instalar **IPA Station**.

El panel queda en `http://umbrel.local:7795` (o `http://192.168.1.188:7795`),
detrás del login de Umbrel.

> **Puerto:** el 7795 está libre en tu NAS. Ocupados: 7788 nutritrack,
> 7791/7792 Ace Player, 8449 CraftDeck, 8095 AdGuard, 3005 umbrel-share,
> 8621/8622 los motores de AceStream y 11434 Ollama.

Si quieres probarlo antes por SSH sin pasar por la tienda, el
`docker-compose.yml` de la raíz levanta exactamente lo mismo.

Comprobación rápida desde el Umbrel:

```bash
bash scripts/check-umbrel.sh
```

---

## Parte C — Preparar el iPhone

### C.1 — Darle una IP fija (y, si quieres, una segunda)

jas no busca el iPhone: guarda su IP y le conecta ahí. Si el router se la
cambia, deja de encontrarlo.

1. En el iPhone: **Ajustes → Wi-Fi → (i) en tu red → Dirección Wi-Fi privada →
   Fija**. Con "Rotativa" el router lo ve como un aparato distinto cada pocos
   días y la reserva no agarra.
2. En el router: reserva DHCP para el iPhone. Apunta la IP, por ejemplo
   `192.168.1.50`.

Con solo esa IP el panel encuentra el teléfono **en casa y nada más**. Cada
dispositivo admite una segunda IP, y lo normal es que sea la de **Tailscale**:

3. Opcional: con Tailscale instalado en el iPhone y en el Umbrel, apunta la IP
   de Tailscale del teléfono (la `100.x.y.z` que sale en la app). Con ella el
   panel lo alcanza también en cualquier otra Wi-Fi, siempre que Tailscale
   esté encendido en el iPhone.

Hacen falta las dos porque cada una falla donde la otra aguanta: la de casa
no existe fuera de casa, y la de Tailscale deja de contestar en cuanto apagas
Tailscale en el teléfono, aunque estés en el salón.

> **Con datos móviles no hay nada que hacer.** iOS cierra el puerto 49152
> cuando el iPhone no está en una Wi-Fi, con Tailscale o sin él. No es algo
> que se arregle desde el servidor: las instalaciones y los refrescos esperan
> a que vuelva a haber Wi-Fi.

### C.2 — Generar el fichero de emparejamiento

Es la credencial que autoriza al Umbrel a hablar con el teléfono. Se hace una
vez.

1. Descarga **`idevice_pair--windows-x86_64.exe`** de
   [idevice_pair v1.1.0](https://github.com/jkcoxson/idevice_pair/releases).
2. Conecta el iPhone por cable y acepta **Confiar** en el teléfono.
3. Abre el programa y genera el fichero de tipo **Remote Pairing (RPPairing)**.
   No vale el de tipo *lockdown*: en iOS 17.4 en adelante hace falta el remoto,
   y es el único que jas acepta.
4. Guarda el `.plist` que te da. Trátalo como una contraseña.

> Si ya tenías un fichero de emparejamiento de antes de iOS 26.4, **no sirve**.
> Apple los invalidó en esa versión. Genera uno nuevo.

Ya puedes desenchufar el cable. No vuelve a hacer falta.

---

## Parte D — Primer uso del panel

### D.1 — Dar de alta el iPhone

**Devices → añadir dispositivo**: le pones la IP (`192.168.1.50`) y subes el
`.plist`. jas se conecta y rellena solo el nombre y el UDID del teléfono. Esa
IP queda como **principal**, y el alta se hace contra ella: el iPhone tiene que
contestar ahí en ese momento.

Si falla aquí, comprueba la conexión desde el propio Umbrel:

```bash
bash scripts/check-umbrel.sh 192.168.1.50
```

La segunda IP se pone después, en la ficha del dispositivo (**Devices →
Manage**), dentro de *Device Management*:

- **Primary IP** — la que se prueba primero en cada conexión.
- **Secondary IP (fallback)** — la que se prueba si la principal falla o no
  contesta en 3 segundos.

Cada botón abre su campo con **Save** y **Clear**. *Clear* en la secundaria la
quita; en la principal asciende la secundaria a principal, porque un
dispositivo no puede quedarse sin ninguna. Cuál va en cada sitio es cosa tuya:
pon de principal la red donde el teléfono pasa más tiempo, que así casi nunca
se espera el fallback.

Vale para todo lo que habla con el iPhone: la comprobación de estado, instalar,
refrescar, el temporizador de las 2 horas y *Sync from device*. Arriba, junto al
nombre, salen las dos IPs y la etiqueta de estado dice cuál ha contestado:
`Online via primary IP 192.168.1.50 (4ms)` o `Online via secondary IP
100.x.y.z (38ms)`.

### D.2 — Añadir el Apple ID

**Signing → Add Apple ID**. Correo y contraseña; cuando Apple pida el código
de 6 dígitos, sale un campo en la misma página para meterlo.

La contraseña se usa solo en ese momento y **no se guarda en ningún sitio**. Lo
único que queda en la base de datos es el token de sesión, cifrado con AES-256.
La clave de cifrado se genera sola en el primer arranque y vive en
`data/secret.key`, dentro del volumen de la app.

Ese token caduca cuando Apple quiere (`Developer error 1100: Your session has
expired`). Para renovarlo no hay que borrar la cuenta: en la fila de la cuenta,
**Sign In Again** pide solo la contraseña —y el código si Apple lo manda— y
cambia el token. El equipo, los certificados, los App IDs y las apps enlazadas
a la cuenta se quedan como estaban.

### D.3 — Instalar tu primer IPA

Entra en el dispositivo desde **Devices** y sube el IPA. Verás el progreso en
vivo: firma, subida y `installation_proxy`. Cuando termine, el icono ya está en
la pantalla de inicio.

No hay que ir a *Ajustes → General → VPN y gestión de dispositivos* a confiar en
nada: el perfil es de desarrollo y lleva dentro el UDID de tu iPhone.

Deja el interruptor de **refresh** encendido y guarda el IPA en el servidor
(no uses el modo efímero) — el refresco automático necesita el fichero para
volver a firmarlo.

---

## Parte E — Comprobar que el refresco funciona

No hace falta esperar 7 días. En el dashboard, cada app muestra su fecha de
caducidad; el temporizador se despierta cada 2 horas y actúa cuando quedan 3
días o menos. Para verlo en marcha:

```bash
docker logs -f ismaeloul-ipa-station_jas_1
```

Busca las líneas del scheduler. Y en la ficha del dispositivo tienes
**Refresh All** para forzarlo a mano cuando quieras.

Si el NAS pasa un par de días apagado no pasa nada: con 3 días de margen sobre
7, hay varios intentos de colchón.

---

## Saltarse el límite de 3 apps

**LiveContainer** corre varias apps dentro de un único hueco. El panel te da lo
que necesita:

**Signing → Export LC Cert** te descarga el certificado de desarrollo como
fichero `.p` con su contraseña al lado. Renómbralo a `.p12` desde la app
Archivos del iPhone y impórtalo en LiveContainer.

---

## Firmar con un certificado propio

Además del Apple ID gratuito, el panel firma con un certificado que ya tengas:
un `.p12` con su `.mobileprovision` (de una cuenta de desarrollador de pago o
de un servicio que te los venda). Los dos caminos conviven y se elige en cada
instalación.

| | Apple ID gratuito | Certificado propio |
|---|---|---|
| Duración | 7 días, el servidor refirma solo | Hasta que caduque el perfil (suele ser un año) |
| Apps a la vez | 3 | Las que cubra el perfil |
| Habla con Apple al firmar | Sí (anisette, App IDs) | No |
| Qué puede romperlo | Sesión caducada, 429, cambios de Apple | Que Apple revoque el certificado |

**Darlo de alta:** *Signing → Certificates → Add certificate*. Subes el `.p12`,
el `.mobileprovision` y escribes la contraseña del `.p12`. El panel comprueba
que la contraseña abre el fichero y que ese certificado es el del perfil antes
de guardar nada; el `.p12` y la contraseña quedan cifrados con la misma clave
que el token del Apple ID.

**Instalar:** en la ficha del dispositivo sueltas el IPA y en *Sign with*
eliges el certificado. El resto es igual: firma en el servidor y envío al
iPhone por la red (casa o Tailscale), sin cable.

Tres cosas que el panel te enseña y conviene saber de antemano:

- **El perfil lista dispositivos.** Si el UDID de tu iPhone no está dentro, la
  instalación se rechaza antes de empezar, con el UDID en el mensaje.
- **El App ID del perfil puede ser un comodín o uno solo.** Con comodín (`*`)
  cada app conserva su identificador y caben todas. Con un App ID explícito,
  todo lo que firmes se instala bajo ese identificador: cada app sustituye a la
  anterior en el teléfono y pierde sus extensiones. La tarjeta del certificado
  lo avisa.
- **"Para siempre" es hasta la fecha del perfil.** No hay refresco semanal,
  pero el perfil caduca y Apple puede revocar el certificado antes. Cuando
  tengas uno nuevo, súbelo y pulsa *Refresh* en la app: vuelve a firmar el IPA
  guardado.

### Instalar desde Safari (sin que el servidor llegue al teléfono)

Con un certificado elegido, el botón **Sign for Safari install** firma el IPA
y deja un botón **Install on this iPhone**. Es el mismo mecanismo que usan las
webs de firma (un enlace `itms-services://`): lo pulsas en Safari, iOS pregunta
si quieres instalar la app y se la baja él solo. El servidor no abre ninguna
conexión hacia el iPhone, así que no hacen falta ni la IP ni el emparejamiento.
El IPA firmado se queda en **Library** hasta que lo quites.

**Library** es la forma cómoda de usarlo: desde el ordenador subes el IPA,
eliges el certificado y pulsas **Sign and add**. Luego, en el iPhone, abres el
panel en Safari, entras en Library y pulsas **Install**. Así el IPA sube por la
red de casa y el teléfono solo descarga.

iOS solo acepta ese enlace por **HTTPS con un certificado en el que confíe**, y
el del Umbrel es de una CA privada. Por eso la app trae su propio Tailscale,
que sirve el panel en `https://ipa-station.<tu-red>.ts.net` con certificado de
Let's Encrypt, visible solo desde tus dispositivos:

1. En [login.tailscale.com](https://login.tailscale.com) → *DNS*, activa
   **HTTPS Certificates** si no lo estaba.
2. En *Settings → Keys*, **Generate auth key** (de un solo uso vale).
3. En Umbrel, ajustes de IPA Station → variable `TS_AUTHKEY`: pega la clave y
   guarda. La app se reinicia y aparece un equipo `ipa-station` en tu red de
   Tailscale. La clave solo se usa esa vez.
4. En el iPhone, con Tailscale encendido, abre
   `https://ipa-station.<tu-red>.ts.net` en Safari.

Ese panel por Tailscale no pasa por el login de Umbrel: lo protege que solo
tus dispositivos están en tu red de Tailscale.

---

## Estructura del proyecto

```
IPAs/
├── docker/
│   ├── jas/            Dockerfile + entrypoint del panel
│   └── anisette/       Dockerfile del servidor anisette
├── umbrel/
│   └── ismaeloul-ipa-station/    lo que se copia a tu tienda
├── scripts/            utilidades de diagnóstico
└── docker-compose.yml  el stack suelto, para probar por SSH

### Sitio para la Fase 2

Un servicio nuevo (por ejemplo firmar tus propias builds) entra como
`docker/<servicio>/` más su bloque en los dos compose. Nada de lo de arriba
cambia.

Ahora bien, sobre el plan de **zsign + `itms-services://`**, un aviso para que no
inviertas tiempo en un callejón sin salida: **la instalación OTA no funciona con
un Apple ID gratuito**. Necesita un perfil ad-hoc o enterprise, y una cuenta
gratuita no puede emitir ninguno de los dos. zsign solo tiene sentido el día que
tengas un certificado de pago.

Lo que sí encaja a coste cero: **subir tus builds al propio IPA Station**. Ya
firma con tu Apple ID y ya las refresca. Si además quieres una lista bonita de
tus apps, un contenedor con nginx sirviendo un JSON de tipo *AltStore Source* y
los IPAs se monta en un rato, y el panel se los traga igual.

---

## Seguridad

- **El Apple ID no está en ningún fichero** de este repositorio ni en el
  compose. Se introduce en el panel y solo persiste el token, cifrado.
- **El fichero de emparejamiento da acceso al iPhone.** Está en el `.gitignore`;
  que siga así.
- **El panel no tiene contraseña propia** — upstream lo dice claramente. En
  Umbrel va detrás del login gracias a `PROXY_AUTH_ADD: "true"`. No lo publiques
  en internet tal cual.
- **jas es un proyecto personal.** Su autor escribe literalmente que lo use cada
  uno bajo su responsabilidad. Funciona y está muy vivo, pero no es software de
  empresa. Licencia MIT para uso no comercial.

---

## Si algo falla

Está todo en [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

---

## Créditos

- [jkcoxson/jas](https://github.com/jkcoxson/jas) y
  [jkcoxson/idevice_pair](https://github.com/jkcoxson/idevice_pair)
- [nab138/isideload](https://github.com/nab138/isideload), la librería que firma
- [Dadoum/anisette-v3-server](https://github.com/Dadoum/anisette-v3-server)
