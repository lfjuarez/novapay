# Caso Novapay · Análisis forense de un servidor comprometido

Laboratorio de la Clase 5 del curso de Ciberseguridad: primeros pasos en la terminal de Linux con un objetivo de analista. Los datos son inventados. La IP del atacante, 45.140.192.242, es real: está reportada públicamente por ataques de fuerza bruta contra SSH (AbuseIPDB, GreyNoise, VirusTotal) y la usamos para practicar cómo se investiga una IP. El ataque a Novapay es ficticio. Las demás IP externas pertenecen a rangos reservados para documentación (RFC 5737).

**El caso.** La cuenta `soporte` cambió la página de inicio del sitio de Novapay durante la madrugada y nadie del equipo lo hizo. Con el registro de inicios de sesión del servidor, respondé: ¿alguien accedió sin autorización?, ¿desde qué IP? y ¿con qué cuenta?

## Cómo empezar

Abrí una terminal de Linux (por ejemplo, [Google Cloud Shell](https://shell.cloud.google.com), gratis con una cuenta de Google) y ejecutá:

```
wget https://lfjuarez.github.io/novapay/caso-novapay.zip
sha256sum caso-novapay.zip
```

El hash tiene que ser:

```
ae454dbcae839ef4b7a2e0e2166b8405f401dbfdf837f646b1a7396c32f654cd  caso-novapay.zip
```

Seguí los 11 pasos de la guía: [guia.pdf](guia.pdf). Si nunca usaste una terminal, mirá antes el video [Linux para analistas · Comandos básicos uno por uno](https://youtu.be/AKh9FE14jzs) (7 minutos). Si te trabás, el video [Análisis forense de un servidor comprometido, resuelto](https://youtu.be/JzuwpTv-mPk) muestra los 11 pasos.

## Parte 2 · Contención y hardening de un servidor comprometido (Clase 6)

El atacante accedió con la cuenta `soporte`. ¿Qué dejó en el servidor para volver? Investigá la persistencia, cortá el acceso y endurecé la configuración en tu propio Cloud Shell:

```
wget https://lfjuarez.github.io/novapay/caso-servidor.zip
sha256sum caso-servidor.zip
```

El hash tiene que ser:

```
045ef959a188452f95d648d32928ac48e66d7a865da83a2f1ed483fad2b9e6cb  caso-servidor.zip
```

Seguí los 11 pasos de la guía: [guia-servidor.pdf](guia-servidor.pdf). Leé `preparar.sh` antes de ejecutarlo con `sudo`: solo funciona en Google Cloud Shell, cambia tu máquina de práctica, no se conecta con ninguna IP del caso, no envía nada a internet ni reinicia SSH, y las contraseñas de los usuarios de ejemplo se generan al azar, sin mostrarse. Al final, `sudo bash verificar.sh` comprueba los siete controles y te da un código de verificación único para tu usuario de Cloud Shell: subí el código y el usuario en la actividad «Tarea · Clase 6» de la plataforma del curso.

Video con los 11 pasos resueltos: [Contención y hardening de un servidor comprometido, resuelto](https://youtu.be/7bXlsczDc6w). Después de intentarlo, compará con [respuestas-servidor.pdf](respuestas-servidor.pdf).

## Parte 3 · La tabla de usuarios: medir qué se expuso y protegerla (Clase 7)

Con la contraseña de la base que quedó a la vista, el atacante pudo copiar la tabla de usuarios de Novapay. Medí qué contraseñas se adivinan con una lista de contraseñas comunes, decidí qué cuentas quedan comprometidas y cuáles expuestas, cifrá la copia y firmá el informe, en tu propio Cloud Shell:

```
wget https://lfjuarez.github.io/novapay/caso-usuarios.zip
wget https://lfjuarez.github.io/novapay/caso-usuarios.zip.sig
sha256sum caso-usuarios.zip
```

El hash tiene que ser:

```
aeb53894191a0e2ec1d636404dbdce6f9e04c3bb5b9a3624385d4e265c9d6744  caso-usuarios.zip
```

El paquete está firmado con la llave del curso. La huella de esa llave se publica por otro canal (la plataforma del curso, junto a la guía del laboratorio) y tiene que coincidir con la que muestra el paso 11. Seguí los 11 pasos de la guía: [guia-usuarios.pdf](guia-usuarios.pdf). El código del verificador, con tu usuario de Cloud Shell, se sube en la actividad «Tarea · Clase 7» de la plataforma del curso.

Video con los 11 pasos resueltos: [La tabla de usuarios, resuelto](https://youtu.be/lXLFMWjy--g). Después de intentarlo, compará con [respuestas-usuarios.pdf](respuestas-usuarios.pdf).

## Laboratorio de la Clase 9 · Hacking ético: el programa de recompensas de Novapay

Novapay publicó un programa de recompensas: invita a cualquier persona a buscar fallas de seguridad en su portal y, si encontrás una y la reportás, te recompensan. En este laboratorio vos sos esa persona: participás desde afuera, con las reglas del programa. Novapay, las personas y los datos son ficticios.

Acceder a un sistema sin autorización es delito en la Argentina (artículo 153 bis del Código Penal, incorporado por la Ley 26.388). El programa de recompensas es esa autorización y define qué podés probar y qué no. Probá únicamente este laboratorio, en tu propio Cloud Shell.

Abrí [Google Cloud Shell](https://shell.cloud.google.com) y ejecutá estas líneas juntas. Descargan el laboratorio, comprueban el hash y, si coincide, lo encienden:

```
cd ~ && curl -fsSLO https://lfjuarez.github.io/novapay/prueba-novapay.tar.gz \
&& echo "184720b98a8daad8258dc5a5f8eebb189dce25a9d945a77ecef128a7c36414dd  prueba-novapay.tar.gz" | sha256sum -c \
&& tar xzf prueba-novapay.tar.gz && cd prueba-novapay && bash iniciar.sh
```

Tiene que aparecer `prueba-novapay.tar.gz: OK`: esa es la señal de que el hash coincide. La guía se abre a la derecha en Cloud Shell y también está en [clase9-guia-laboratorio.pdf](clase9-guia-laboratorio.pdf). Leé `preparar.sh`, `iniciar.sh` y `comenzar-de-cero.sh` antes de ejecutarlos: solo funcionan en Google Cloud Shell, no escanean direcciones externas ni envían nada a internet. Las herramientas (httpx, ffuf, katana y nuclei) se descargan en la Fase 0 de la guía.

**Para seguir otro día, o si se corta la conexión,** no pegues de nuevo el bloque de arriba. Ejecutá esto, que vuelve a encender el laboratorio y abre la guía. Si la guía pregunta si querés retomar el instructivo donde lo dejaste, tocá **Sí**. El comando es:

```
bash ~/prueba-novapay/iniciar.sh
```

El bloque de arriba vuelve a poner los archivos originales. Tus reportes y tu código se conservan, pero perderías la corrección que hacés en la fase 11.

**Para comenzar de cero,** ejecutá esto y presioná Enter cuando te lo pida. Borra tu avance, tus reportes y la corrección de la fase 11. Las herramientas quedan instaladas. Si la guía pregunta si querés retomar el instructivo donde lo dejaste, tocá **No**. El comando es:

```
bash ~/prueba-novapay/comenzar-de-cero.sh
```

## Contenido

| Archivo | Qué es |
|---|---|
| `caso-novapay.zip` | La evidencia: `auth.log`, `notas.txt` y `usuarios.txt` |
| `caso-novapay.zip.sha256` | El hash publicado, para verificar la descarga |
| `guia.pdf` | La guía paso a paso |
| `hoja-de-comandos.pdf` | Los comandos de la clase en una página |
| `practica.zip` | Archivos para practicar los comandos básicos (el video de comandos los usa) |
| `caso-servidor.zip` | Parte 2: `preparar.sh`, `verificar.sh` y `notas-servidor.txt` |
| `caso-servidor.zip.sha256` | El hash publicado de la Parte 2 |
| `guia-servidor.pdf` | La guía de la Parte 2 |
| `respuestas-servidor.pdf` | Lo que tenía que aparecer en cada paso y las respuestas sugeridas de la Parte 2 |
| `caso-usuarios.zip` | Parte 3: `usuarios.csv`, `comunes.txt`, `adivinar.sh`, `verificar.sh` y las notas del caso |
| `caso-usuarios.zip.sha256` | El hash publicado de la Parte 3 |
| `caso-usuarios.zip.sig` | La firma del paquete de la Parte 3, hecha con la llave del curso |
| `guia-usuarios.pdf` | La guía de la Parte 3 |
| `respuestas-usuarios.pdf` | Lo que tenía que aparecer en cada paso y las respuestas sugeridas de la Parte 3 |
| `clase7-slides.pdf`, `clase7-resumen.pdf`, `clase7-apunte.pdf` | Las slides, el resumen teórico y el apunte de estudio de la Clase 7 |
| `clase7-hoja-de-comandos.pdf` | Los comandos del lab de la Clase 7, cada uno con qué hace |
| `clase7-guia-practica.pdf` | La guía práctica opcional de la Clase 7 |
| `clase8-slides.pdf`, `clase8-resumen.pdf` | Los slides, con los temas opcionales incluidos, y el resumen teórico de la Clase 8 |
| `clase8-guia-practica.pdf` | La guía práctica opcional de la Clase 8 |
| `prueba-novapay.tar.gz` | El laboratorio de la Clase 9: el portal de Novapay, el panel del programa de recompensas y los scripts para encenderlo |
| `clase9-slides.pdf`, `clase9-resumen.pdf` | Los slides, con los temas opcionales incluidos, y el resumen teórico de la Clase 9 |
| `clase9-guia-laboratorio.pdf` | La guía del laboratorio de hacking ético de la Clase 9 |

Usalo solo para aprender: escaneá y probá únicamente en tus equipos o con permiso escrito.

### Reto de la Clase 7

En [reto-clase7/](reto-clase7/) hay dos mensajes, `mensaje-a.txt` y `mensaje-b.txt`, cada uno con su firma (`.sig`). Las dos firmas son válidas, pero solo una se hizo con la llave del curso. ¿Cuál es el mensaje verdadero? Usá el comando del paso 11 de la guía:

```
ssh-keygen -Y check-novalidate -n file -s mensaje-a.txt.sig < mensaje-a.txt
```
