# kotsubu-pearl — un minero PearlHash no oficial para GPU NVIDIA (Windows y Linux)

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | **Español** | [Português (Brasil)](README.pt-BR.md) | [Türkçe](README.tr.md) | [한국어](README.ko.md) | [Tiếng Việt](README.vi.md)

> Esta es una traducción de README.md (inglés). Si hay diferencias, vale el texto en inglés.

**No oficial.** Es un proyecto hecho por afición. No está afiliado al proyecto Pearl, a NVIDIA ni a ningún pool
de minería, ni cuenta con su respaldo.

Está basado en *blackwell_pearl_miner* (bpm), de sus colaboradores (licencia ISC), con cambios de kotsubu.
https://github.com/pushsoftnow/blackwell_pearl_miner

Cada share se comprueba con el verificador oficial de Pearl (`zk-pow`) antes de enviarlo al pool.

Para preguntas e informes de errores, use la página de Issues de este proyecto en GitHub: https://github.com/akabone-kotsubu/kotsubu-pearl/issues

## Qué contiene este paquete

| Archivo | Qué es |
|---|---|
| `kotsubu-pearl.exe` | El minero. Es un solo archivo: no necesita ningún otro archivo junto a él. |
| `start-example.bat` | Un archivo de inicio de ejemplo. Cópielo, ponga su pool y su billetera en la copia y haga doble clic en la copia. |
| `README.md` | El original en inglés de esta descripción (`README.<language>.md`: las traducciones). |
| `LICENSE` | Licencia de este programa (ISC). |
| `THIRD_PARTY_NOTICES.md` | Componentes en los que se basa el programa (Pearl, CUTLASS, runtime de CUDA). |
| `THIRD_PARTY_LICENSES.txt` | Textos de las licencias de las bibliotecas de Rust incluidas en el programa. |
| `SHA256SUMS.txt` | SHA-256 de los archivos de este paquete. |

La tabla muestra el paquete para Windows. El paquete para Linux tiene otros tres archivos en lugar de los dos primeros de la tabla: véase "Linux" más abajo.

## Requisitos

* Windows 10 u 11, de 64 bits
* GPU NVIDIA GeForce de la serie RTX 50 (compute capability 12.0) con al menos 2 GiB libres de memoria de GPU
* Un controlador gráfico NVIDIA reciente (uno que sea compatible con CUDA 12.8 o posterior). **No** hace falta el CUDA Toolkit.

Probado en una sola tarjeta de la serie RTX 50. Se espera que funcione en otras tarjetas de la serie, pero no se
han probado.
Probado por última vez con el controlador NVIDIA 621.47.

Esta versión es solo para la serie RTX 50. No incluye código para tarjetas más antiguas (serie RTX 40 y anteriores).

Para Linux, véase "Linux" más abajo.

## Antes de empezar

* **Compruebe la descarga.** En PowerShell, `Get-FileHash .\kotsubu-pearl.exe` debe mostrar el SHA-256 que figura en
  `SHA256SUMS.txt` (en el antiguo símbolo del sistema: `certutil -hashfile kotsubu-pearl.exe SHA256`).
  Descargue solo desde https://github.com/akabone-kotsubu/kotsubu-pearl/releases.
* **Antivirus.** Los antivirus marcan a menudo los programas de minería, sea quien sea su autor. No desactive el
  antivirus. Si protesta, compruebe el hash como se indica arriba y decida usted.
* **Aviso de Windows.** `kotsubu-pearl.exe` no tiene firma de código. La primera vez que inicie una copia descargada, Windows
  puede mostrar "Windows protected your PC". Compruebe el hash como se indica arriba antes de decidir si lo ejecuta.
* **Calor y consumo.** Al minar, la GPU trabaja a plena carga de forma continua. Vigile la temperatura y el
  consumo. Cuando la GPU alcanza los 85 °C, el minero deja de minar y termina por sí solo (`--max-temp`). No
  modifica ni el límite de potencia de la GPU ni sus frecuencias de reloj.

## Inicio rápido

1. Abra PowerShell en la carpeta donde está `kotsubu-pearl.exe`.

2. Ejecute la autocomprobación integrada. Funciona sin conexión, no necesita pool ni billetera y tarda unos diez
   segundos:

   ```powershell
   .\kotsubu-pearl.exe --self-test
   ```

   Debe terminar con `self-test passed`. Si no es así, no mine con esta versión en este equipo.

3. Empiece a minar. Tome la dirección del pool de la página del propio pool:

   ```powershell
   .\kotsubu-pearl.exe --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
   ```

   `YOUR_ADDRESS` es lo que pide su pool (una dirección de Pearl o un ID de cuenta del pool). `rig1` es cualquier
   nombre para este equipo.

   Algunos pools no leen `--worker`: leen el nombre escrito después de la dirección, como en `YOUR_ADDRESS/rig1`. Si
   la página de su pool muestra un nombre que usted no indicó, escriba `--wallet YOUR_ADDRESS/rig1` (`--worker` puede
   quedarse como está). La página del propio pool indica qué formato espera.

   En lugar de escribir el comando cada vez, puede copiar `start-example.bat`, poner los mismos valores en la
   copia con un editor de texto y hacer doble clic en la copia.

4. Deténgalo con Ctrl+C. El minero termina el paso en curso y espera las últimas respuestas del pool. Un segundo
   Ctrl+C lo cierra de inmediato.

## Opciones

| Opción | Significado |
|---|---|
| `--pool URL` | Dirección del pool: `HOST:PORT`, `stratum+tcp://HOST:PORT` o `stratum+ssl://HOST:PORT` (TLS). Vuelva a indicar la opción para cada pool de respaldo |
| `--wallet`, `--worker` | Lo que el pool pide al iniciar sesión |
| `--password TEXT` | Contraseña del pool, si su pool la pide. Sin esta opción, el minero usa la variable de entorno `POOL_PASSWORD` si está definida, y `x` si no lo está |
| `--seconds N` | Detenerse tras N segundos de minado, o si el pool no ha enviado ningún trabajo en los primeros N segundos (por defecto: sin límite) |
| `--device N` | Número de GPU (por defecto 0) |
| `--list-devices` | Mostrar las GPU con sus números para `--device` y terminar |
| `--max-temp C` | Dejar de minar y terminar a esta temperatura de la GPU (por defecto 85 °C) |
| `--resume-temp C` | Con esta opción, el minero no termina al llegar a `--max-temp`: espera y vuelve a minar cuando la GPU se ha enfriado hasta la temperatura indicada aquí. Una espera dura al menos un minuto, y se alarga cada vez que el límite se vuelve a alcanzar poco después de reanudarse el minado. |
| `--max-rejects N` | Volver a iniciar sesión en el pool tras N shares rechazados seguidos (por defecto 10; 0 = nunca) |
| `--watchdog-seconds N` | Terminar con el código de salida 4 si el minado no avanza durante N segundos, por ejemplo porque la GPU ha dejado de responder (por defecto 300; 0 = desactivado) |
| `--api-port PORT` | Estado en JSON en `http://127.0.0.1:PORT/` (desactivado por defecto; solo desde este equipo, solo lectura) |
| `--background` | Hacer una pausa mientras otro programa realiza cálculos en la GPU. En Windows, mientras se ejecuta con esta opción, el minero da además a su propio trabajo en la GPU la prioridad más baja, para que el trabajo de los demás programas pase primero. Esto no cambia ningún ajuste de Windows, y la prioridad baja deja de aplicarse cuando el minero termina. |
| `--tune` | Cronometrar una vez, en su GPU, las variantes de kernel que vienen con el programa, y usar la más rápida a partir de entonces |
| `--log PATH` | Registro de eventos en líneas JSON (por defecto `logs\kotsubu-pearl-<time>.jsonl`) |
| `--cpu` | Minar con el procesador en lugar de la GPU (experimental, mucho más lento que una GPU; requiere AVX2) |
| `--json` | Mostrar los eventos como líneas JSON en lugar de la vista normal (para herramientas de supervisión) |

`.\kotsubu-pearl.exe --help` muestra más opciones.

El código de salida de `kotsubu-pearl.exe` indica a un script cómo terminó una ejecución de minado:

| Código de salida | Significado |
|---|---|
| 0 | Usted pulsó Ctrl+C una vez, o se cumplió el tiempo de `--seconds` y el pool había aceptado al menos un share |
| 1 | Un error. El programa también termina con este código ante algunos errores en las opciones de la línea de comandos |
| 2 | Los demás errores en las opciones de la línea de comandos, por ejemplo una opción que no existe; o se cumplió el tiempo de `--seconds` y el pool no había aceptado ningún share |
| 3 | La GPU alcanzó el límite de `--max-temp`, o el límite de potencia de la GPU no era el indicado con `--power-limit` |
| 4 | El minado no avanzó durante el tiempo de `--watchdog-seconds` |
| 130 | Usted pulsó Ctrl+C por segunda vez |

Con `stratum+ssl://`, el certificado del pool se comprueba contra las autoridades de certificación públicas y
contra el nombre de host. No hay ninguna opción para omitir esa comprobación: un pool con un certificado
autofirmado se rechaza.

Por defecto, el minero no abre ningún puerto para conexiones entrantes. Con `--api-port PORT` ofrece su estado
en JSON en `http://127.0.0.1:PORT/` (velocidad, shares, pool, temperatura de la GPU). Solo pueden acceder a él
los programas de este equipo, es de solo lectura (no se puede detener ni cambiar nada a través de él) y la
dirección de la billetera no se muestra (se sustituye por la misma máscara que en el registro de eventos). Una
herramienta de supervisión también puede leer la salida de `--json` o el registro de eventos.

## Más de una GPU

Cada proceso de `kotsubu-pearl.exe` mina en una sola GPU. En un equipo con varias GPU, inicie un proceso por GPU: `--device 0`,
`--device 1`, y así sucesivamente. Con `start-example.bat`, haga una copia del archivo por GPU y escriba la opción
en la línea `EXTRA` de cada copia. Dé a cada proceso su propio nombre de `--worker`, para que el pool los muestre
por separado. Dé también a cada uno su propio archivo de `--log`.
En un pool que lee el nombre escrito después de la dirección (véase "Inicio rápido"), escriba un nombre distinto
después de la dirección para cada proceso.

Esto no se ha probado en un equipo con más de una GPU.

## Linux

El paquete para Linux, `kotsubu-pearl-0.1.4-linux64.tar.gz`, contiene el mismo minero. El resto de esta descripción
también se aplica a este paquete. Esta sección enumera lo que es distinto.

**Comprobado solo en WSL2.** La versión para Linux se ha compilado y probado en WSL2 (Ubuntu 24.04 dentro de Windows,
con el controlador NVIDIA de Windows). Nadie la ha ejecutado en un equipo que arranque directamente en Linux, ni en un
sistema operativo de minería. Por favor, considérela experimental.

### Qué contiene el paquete para Linux

| Archivo | Qué es |
|---|---|
| `kotsubu-pearl` | El minero. Es un solo archivo: no necesita ningún otro archivo junto a él. |
| `start-example.sh` | Un archivo de inicio de ejemplo. Cópielo, ponga su pool y su billetera en la copia y ejecute la copia. |
| `kotsubu-pearl.service.example` | Un ejemplo de unidad de usuario de systemd, para ejecutar el minero como servicio. |

Los demás archivos son los mismos que en el paquete para Windows.

### Requisitos en Linux

* Linux de 64 bits en un procesador x86-64, con glibc 2.34 o posterior (por ejemplo, Ubuntu 22.04 o posterior)
* Una GPU como la indicada más arriba en "Requisitos", con el controlador NVIDIA para Linux (uno que sea compatible con
  CUDA 12.8 o posterior). **No** hace falta el CUDA Toolkit.
* No hace falta root. El minero no lo pide.

### Compruebe la descarga y descomprímala

```bash
sha256sum kotsubu-pearl-0.1.4-linux64.tar.gz
tar -xzf kotsubu-pearl-0.1.4-linux64.tar.gz
cd kotsubu-pearl-0.1.4-linux64
sha256sum -c SHA256SUMS.txt
```

El primer comando debe mostrar el SHA-256 que figura en la página del lanzamiento. El último debe mostrar `OK` para
cada archivo.
Descargue solo desde https://github.com/akabone-kotsubu/kotsubu-pearl/releases.

### Inicio

```bash
./kotsubu-pearl --self-test
./kotsubu-pearl --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
```

La autocomprobación debe terminar con `self-test passed`. Si no es así, no mine con esta versión en este equipo.
Detenga el minero con Ctrl+C, igual que en Windows.

En lugar de escribir el comando cada vez, puede copiar `start-example.sh` (por ejemplo, a `start.sh`), poner los mismos
valores en la copia con un editor de texto y ejecutarla con `sh start.sh`. Para ejecutar el minero como servicio,
véanse las primeras líneas de `kotsubu-pearl.service.example`.

### Qué más es distinto

* Donde esta descripción dice `kotsubu-pearl.exe`, el archivo de Linux es `kotsubu-pearl`. Inícielo como `./kotsubu-pearl`.
* La biblioteca de kernels para la GPU se carga desde la memoria: el minero no escribe ningún archivo de biblioteca en
  una carpeta temporal.
* El resultado de `--tune` se guarda en `~/.cache/kotsubu-pearl/tune.json`. Si `XDG_CACHE_HOME` está definida, se guarda
  en `$XDG_CACHE_HOME/kotsubu-pearl/tune.json` en su lugar.
* El registro de eventos es `logs/kotsubu-pearl-<time>.jsonl` en la carpeta actual.
* Las notas sobre los antivirus y sobre el aviso de Windows no se aplican.
* `--background` no está disponible en WSL (Linux dentro de Windows). Allí, el controlador NVIDIA no distingue entre el
  trabajo del propio minero y el de otro programa, así que con esta opción el minero se pondría en pausa una y otra vez
  a causa de su propio trabajo. El minero se niega a iniciarse con `--background` en WSL. Si quiere `--background` en un
  equipo con Windows, use el paquete para Windows.
* En un equipo que arranque directamente en Linux, nadie ha ejecutado esta versión con `--background`.
* La versión para Linux tiene una opción más, `--priority PATH`: el minero hace una pausa mientras el programa indicado
  calcula en la GPU. En WSL no funciona: allí el controlador NVIDIA no dice qué programa calcula en la GPU, así que el
  minero no hace una pausa por el programa indicado, o hace una pausa por un momento y reanuda el minado mientras ese
  programa sigue calculando. Cuando se inicia con `--priority` en WSL, el minero muestra una nota que indica que
  `--priority` no funciona allí. En un equipo que arranque directamente en Linux, nadie ha ejecutado esta versión con
  `--priority`.
* Al informar de un problema, indique su distribución de Linux y la versión de esta en lugar de la versión de Windows.

## Qué significan las líneas de shares

| En pantalla | Significado |
|---|---|
| `SHARE ACCEPTED` | El pool aceptó el share. |
| `SHARE STALE` | El pool ya había pasado al siguiente trabajo cuando llegó el share. No hay ningún problema: ocurre de vez en cuando en todos los pools. |
| `SHARE REJECTED` | El pool rechazó el share por otro motivo. Esto no debería ocurrir. Si sigue ocurriendo, pare e informe de ello. Tras 10 seguidos, el minero vuelve a iniciar sesión en el pool por sí mismo (`--max-rejects`). |

Si se pierde la conexión con el pool, el minero lo intenta de nuevo cada pocos segundos hasta que se restablece.

## Si algo sale mal

| Qué ve | Qué hacer |
|---|---|
| La ventana se cierra de inmediato al hacer doble clic en `kotsubu-pearl.exe` | El minero necesita opciones. Inícielo desde PowerShell o desde una copia de `start-example.bat`. |
| Windows muestra "Windows protected your PC" | El archivo no tiene firma de código y es nuevo para Windows. Compruebe primero el SHA-256 y después decida usted. |
| `kotsubu-pearl.exe` o `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` ha desaparecido | Su antivirus lo ha eliminado. Véase "Antes de empezar". |
| `this build has no kernels for ...` | La GPU no es una tarjeta de la serie RTX 50. Esta versión no puede usarla. |
| `invalid device ordinal` | No hay ninguna GPU con el número indicado en `--device`. La primera GPU es la 0. |
| Otro `CUDA ... failed` | Actualice el controlador de NVIDIA, reinicie el equipo y vuelva a ejecutar `--self-test`. |
| `TLS handshake ... invalid peer certificate` | El certificado del pool no superó la comprobación. Compruebe el nombre de host y que el puerto sea el puerto TLS (SSL) del pool. |
| `pool did not authorize` | El pool no aceptó el inicio de sesión. Compare `--wallet` y `--worker` con la página del propio pool. |
| `mining stopped: GPU temperature ...` | La GPU alcanzó el límite de `--max-temp`. Mejore la refrigeración antes de volver a empezar. En este caso kotsubu-pearl termina con el código de salida 3, de modo que un script de usted que lo reinicie puede distinguir esta parada de un error y dejarlo detenido. Con `--resume-temp C` el minero no termina aquí: espera y vuelve a minar cuando la GPU se ha enfriado hasta esa temperatura. Omita la opción si quiere que el minero permanezca detenido tras un problema de refrigeración. |
| `WATCHDOG: mining made no progress ...` | La GPU dejó de responder y el minero terminó con el código de salida 4. `start-example.bat` lo vuelve a iniciar por sí mismo (hasta 5 veces). Si ocurre repetidamente, actualice el controlador de NVIDIA, devuelva cualquier overclock o undervolt de la GPU a los valores por defecto, y revise la fuente de alimentación del equipo y la refrigeración. |
| La mayoría de los shares son `SHARE STALE` | Compruebe su conexión a internet o elija un servidor del pool más cercano a usted. |
| La ventana no muestra líneas nuevas | La ventana está reteniendo la salida: ocurre cuando hace clic dentro de ella y queda texto seleccionado. Pulse Esc o Enter. El minado ha continuado mientras tanto, y el registro de eventos tiene todas las líneas. |

Cuando informe de un problema, incluya por favor: la línea que empieza por `diag:` (el minero la muestra después
de un error), el nombre de su GPU, su versión de Windows, el comando que ejecutó (quitando la dirección de su
billetera), y el registro de eventos de `logs\`.
La guía para informar de problemas indica dónde encontrar cada uno de estos datos y qué no se debe publicar:
https://github.com/akabone-kotsubu/kotsubu-pearl/blob/main/SUPPORT.md

## Comisión del desarrollador

Esta versión mina para el desarrollador el 1 % del tiempo: aproximadamente después de cada hora de minado para usted, mina para el desarrollador durante 36 segundos. Al minar en un pool, el
minero abre a intervalos regulares, durante un breve periodo, una segunda sesión en el mismo pool (nombre de worker
`devfee`) y después vuelve a la sesión de usted; mientras tanto, la conexión de usted sigue abierta. Cada periodo
se muestra en pantalla y en el registro de eventos (`fee_slice`).
El primer periodo llega unos 30 minutos después del inicio.
La cuenta empieza de nuevo desde cero cada vez que se inicia el programa. Una ejecución que termina antes del primer periodo no tiene ningún periodo. Una ejecución que termina poco después del primer periodo ha minado para el desarrollador hasta aproximadamente un 2 % del tiempo de esa ejecución.
El tiempo durante el cual el minero no mina no se cuenta; por ejemplo, el tiempo en que el PC está suspendido, o el tiempo de una pausa provocada por la opción `--resume-temp` o `--background`. Si una de estas dos opciones pone en pausa al minero mientras está minando para el desarrollador, el minado para el desarrollador termina en ese momento, y el resto de los 36 segundos no se recupera más tarde.
El porcentaje es fijo en esta versión: no hay ninguna opción para cambiarlo ni para desactivarlo. `.\kotsubu-pearl.exe --fee-info` muestra la comisión de esta versión.
La dirección del desarrollador no se muestra en pantalla. En el registro de eventos se sustituye por la misma máscara que se aplica a la dirección de usted.

## Qué escribe el minero en su equipo

* `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` — la biblioteca de kernels para la GPU. Se escribe a partir de `kotsubu-pearl.exe` en el
  primer inicio, y de nuevo siempre que el archivo falte o sea distinto de la copia que hay dentro del programa.
  Una versión nueva del programa con una biblioteca modificada escribe un archivo nuevo con otro nombre, y el archivo antiguo permanece. Puede borrar los archivos antiguos mientras el minero no esté en ejecución.
* `%LOCALAPPDATA%\kotsubu-pearl\tune.json` — el resultado de `--tune`.
* `logs\kotsubu-pearl-<time>.jsonl` en la carpeta actual — el registro de eventos. La dirección de su billetera no se escribe
  en él: en su lugar, el registro solo tiene el prefijo con el que empieza toda dirección de Pearl, y la longitud
  de la dirección, como en `prl1...(63 characters)`. Un nombre de inicio de sesión de menos de 8 caracteres (por ejemplo, un nombre corto de cuenta del pool) se escribe tal cual. Aun así, el registro contiene su nombre de worker y la
  dirección del pool, así que lea un registro antes de compartirlo. Con `--background` o `--priority`, el registro contiene además los nombres de los programas por los que el minero hizo una pausa (en Linux, con sus carpetas).
* `accepted-pool-proof.json` en la carpeta del registro de eventos — el último share que aceptó el pool. Mientras el minero escribe este archivo, hay por un momento un archivo temporal junto a él (`accepted-pool-proof.json.<number>.tmp`).

Solo se conecta al pool o a los pools que usted indique. No tiene comprobación de actualizaciones y no envía datos de uso.

## Estado

Qué se ha comprobado y qué no:

* Comprobado: la autocomprobación y la minería en tres pools, en una tarjeta de la serie RTX 50: en el primer pool
  por TCP sin cifrar y por TLS (ejecución más larga: 2 horas), en el segundo y en el tercero por TCP sin cifrar durante 15 minutos en cada uno.
* Comprobado solo en un pool de prueba integrado en el minero, no en un pool real: la reconexión tras una pérdida
  de conexión.
* `--background` solo se ha comprobado en un único equipo con Windows 11. En un pool de prueba integrado en el minero, otro
  programa empezó 13 veces a realizar cálculos en la GPU, y el minero hizo una pausa cada vez. En el primer pool, esto
  ocurrió 6 veces: el minero hizo una pausa cada vez y, después de cada pausa, volvieron a aceptarse shares.
* La propia versión para Windows se ha ejecutado en el primer pool durante 35 minutos por TLS, con `--background`. En esos 35 minutos, esta
  versión hizo una vez el cambio de ida y vuelta a la sesión de la comisión. En la sesión del usuario se aceptaron todos los shares menos uno; ese share llegó cuando el pool ya había pasado al siguiente trabajo (`SHARE STALE`). Durante los 36 segundos en la sesión de la comisión no se encontró ningún share. Las demás ejecuciones
  se hicieron con varias versiones anteriores.
* La versión para Linux: comprobada solo en WSL2 (la autocomprobación, un pool de prueba integrado en el minero y una
  ejecución en el primer pool durante 35 minutos por TLS). En esos 35 minutos, esta versión hizo una vez el cambio de
  ida y vuelta a la sesión de la comisión. En la sesión del usuario se aceptaron todos los shares. En la sesión de la comisión se encontró un share, y fue aceptado. Nadie ha ejecutado esta versión en un equipo que
  arranque directamente en Linux.
* Aún sin comprobar: ejecuciones de más de 2 horas, otros pools, otras GPU, más de una GPU,
  un equipo en el que nunca se hayan instalado ni el CUDA Toolkit ni Visual Studio.

Por favor, considere esta versión como una versión temprana.

## Licencia

ISC, véase `LICENSE`. Los componentes de terceros conservan sus propias licencias: véanse
`THIRD_PARTY_NOTICES.md` y `THIRD_PARTY_LICENSES.txt`.

Este software se ofrece tal cual, sin garantía alguna. Úselo bajo su propia responsabilidad.
