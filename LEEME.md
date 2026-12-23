# Camara USB (uso privado)

Usa la camara de tu telefono Android como camara web del PC, por cable USB, para Discord.

    Telefono (app)  --USB / adb forward-->  PC (camara_usb.py)  -->  camara virtual  -->  Discord

- La app solo escucha en 127.0.0.1 del telefono: **no se expone a tu Wi-Fi ni a internet**.
- Solo codifica video cuando el PC esta conectado (ahorra bateria).

## Obtener el APK SIN Android Studio (con GitHub, gratis)
1. Crea un repositorio en GitHub y sube el CONTENIDO de esta carpeta (que `settings.gradle.kts`
   quede en la raiz, junto a las carpetas `app`, `pc` y `.github`).
   Si `.github` no se sube, crea el archivo a mano: *Add file > Create new file*, nombre
   `.github/workflows/build-apk.yml` y pega el contenido del archivo del mismo nombre.
2. Pestana **Actions** > "Compilar APK" (si no corre, *Run workflow*). Tarda unos minutos.
3. Cuando salga en verde, descarga el artefacto **CamaraUSB-apk** (zip con `app-debug.apk`).
4. Pasa el APK al telefono, abrelo y permite "instalar apps de origen desconocido" si lo pide.
   La app queda instalada sin caducidad (a diferencia de iPhone).
Si la compilacion falla, copia el error del paso que fallo para corregirlo.

## 1) Telefono (una sola vez)
1. Instala **Android Studio** (gratis).
2. Abre esta carpeta (`CamaraUSB`) con *File > Open*. Deja que Gradle sincronice.
   - Si pide actualizar plugins ("Upgrade Assistant"), acepta.
3. En el telefono: *Ajustes > Acerca del telefono* > toca 7 veces "Numero de compilacion".
   Luego *Opciones de desarrollador > Depuracion USB* = activada.
4. Conecta el cable, acepta "Permitir depuracion USB" en el telefono.
5. En Android Studio elige tu telefono arriba y pulsa **Run (triangulo verde)**.
   Se instala la app "Camara USB". Dale permiso de camara.

## 2) PC (Windows)
1. Instala **OBS Studio** (solo para su "OBS Virtual Camera", no hace falta abrirlo).
2. Instala **Python 3.10+** y luego, en la carpeta `pc`:
       pip install -r requirements.txt
3. Descarga **platform-tools** de Android (trae `adb.exe`) y descomprimelo en la carpeta `pc`
   (queda `pc\platform-tools\adb.exe`), o ponlo en el PATH.

## 3) Uso diario
1. Conecta el telefono por USB y abre la app "Camara USB".
2. En la carpeta `pc` ejecuta:
       python camara_usb.py
3. En Discord: *Ajustes de usuario > Voz y video > Camara* > **OBS Virtual Camera**.

Opciones utiles:
    python camara_usb.py --preview            # ventana de prueba, sin camara virtual
    python camara_usb.py --mirror             # efecto espejo
    python camara_usb.py --rotate 180         # giro extra
    python camara_usb.py --width 1920 --height 1080 --fps 30

## Probar el lado PC sin telefono
    python telefono_simulado.py               # en una terminal
    python camara_usb.py --no-adb --preview   # en otra

## Interfaz grafica (recomendado)
Doble clic en `pc\iniciar.bat` (o `python camara_usb_gui.py` dentro de `pc`). Trae:
- **Conexion:** IP, puerto y clave (iPhone) o "Android por USB".
- **Posicion inicial:** zoom y desplazamiento horizontal/vertical, con vista previa en vivo.
  Con el seguimiento activo, es el encuadre al que vuelve cuando no te ve.
  El boton "Fijar vista actual como inicial" guarda el encuadre que esta usando el seguimiento.
- **Seguimiento de cara:** activar, encuadre, zoom maximo y suavidad, todo en vivo.
- **Video y salida:** resolucion, FPS, giro, espejo y envio a la camara virtual (Discord).
Tus ajustes se guardan solos en `config_camara.json`.
Por linea de comandos tambien puedes usar `--zoom 1.5 --pan-x -30 --pan-y 10`.

## Seguimiento de cara (encuadre automatico)
Agrega `--track` al comando y el PC detecta tu cara y hace zoom/recorte suave para seguirte:

    python camara_usb.py --host IP --key CLAVE --track

Ajustes: `--tight 3.2` (menor = mas zoom sobre la cara), `--max-zoom 3` (zoom maximo),
`--smooth 0.12` (menor = movimiento mas lento y suave).
Si sales del cuadro, a los 1.5 s vuelve al plano completo.
- La primera vez intenta descargar un modelo de deteccion mejor (YuNet, ~230 KB). Si no puede,
  usa el detector basico de OpenCV, que funciona bien con la cara de frente y buena luz.
- Requiere `opencv-python` version 4 (ya fijada en requirements.txt): `pip install -r requirements.txt`

## Problemas frecuentes
- "No encuentro adb": pon platform-tools en `pc\` o usa `--adb RUTA`.
- "adb forward fallo": revisa cable, depuracion USB y la autorizacion en el telefono.
- Imagen girada: usa `--rotate 90/180/270`.
- Discord no ve la camara: abre Discord *despues* de iniciar `camara_usb.py`, y cierra
  otros programas que usen la camara. Si OBS esta abierto con su camara virtual iniciada,
  detenla.
- Se corta al apagarse la pantalla: la app debe estar abierta en primer plano
  (mantiene la pantalla encendida a proposito).
