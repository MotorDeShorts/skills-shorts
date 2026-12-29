# Elige tu Short

Pulsa uno y copia sus prompts en orden. Lo que va entre [corchetes], cámbialo por lo tuyo.

¿Aún no lo tienes instalado? [Empieza aquí](#es-tu-primera-vez).

<details>
<summary><h2>Estilo 1: personaje plano en un mundo 3D</h2></summary>

Antes, guarda en la carpeta una captura de un Short que te guste. Basta con pausar y capturar.

**1. Medir** · P1A

```text
En esta carpeta hay una captura de pantalla de un Short cuyo aspecto
quiero aprender. Si no se llama reference.png, cópiala con ese nombre.
Escálala a 1080x1920 y mídela con un script de Python que lea los
píxeles, no a ojo. Traza el contorno de la cabeza del personaje como una
lista de puntos. Dame, en píxeles: el ancho y el alto de la cabeza, del
cuerpo y de las piernas, el grosor del contorno y el de los brazos y las
piernas, cuánto mide el personaje entero, y dónde quedan el horizonte y
el centro del subtítulo. Después, los colores principales en código
hexadecimal: línea, piel, cielo, hierba lejana, hierba cercana y sombra.
Guárdalo todo en measurements.md y marca lo que no hayas podido medir.
Todavía no dibujes nada.
```

**2. Dibujar tu personaje** · P1B

```text
Dibuja mi propio personaje como una imagen 2D plana con los números de
measurements.md: el mismo contorno de cabeza, las mismas proporciones y
el mismo grosor de línea. Lo demás es mío: [CAMBIA ESTO POR LO TUYO: un
gorro de pescador azul cielo, un chaleco acolchado rojo y unas botas
amarillas]. Pon mi dibujo encima de reference.png, al mismo tamaño y al
50 % de opacidad, guárdalo como overlay.png, ábrelo tú mismo y hazme una
lista de todo lo que no encaje, con la diferencia en píxeles.
```

**3. Corregir** · PC

```text
Corrige la lista que me acabas de dar, de uno en uno, usando siempre el
número medido en measurements.md. Después de cada cambio, vuelve a
superponer mi imagen sobre reference.png al 50 % y enséñamela. No pases
al siguiente punto hasta que ese encaje.
```

**4. Hacer un plano** · P1E

```text
Plano 6, del segundo 17,5 al 19,4: vista general, con una pequeña
sacudida de cámara en el golpe. Tres ciclistas llegan en curva desde
tres lados y chocan con la vaca a la vez. Tres sándwiches salen volando
por el mismo lado, y un casco aterriza encima de la vaca. Ella sigue
masticando. Todo son recortables planos: sin huesos ni articulaciones.
Subtítulo: tres. Renderízalo primero en pequeño, como prueba.
```

El último es nuestro ejemplo: cambia lo que pasa y los segundos por los tuyos. Repítelo con cada plano. Al final, pide a Claude que los una con tu voz y los subtítulos.

<details>
<summary>Ver nuestra corrección del vídeo (P1C)</summary>

Es solo un ejemplo: la tuya tendrá otros números.

> Corrige solo esto, de uno en uno, y enséñame otra vez la superposición después de cada cambio. 1. La cabeza: usa los puntos del contorno trazado, no la vuelvas a dibujar a partir de una descripción. 2. El cuerpo mide 124 px de ancho arriba y 144 abajo: ponlo en 133 y 134, y termínalo en y 1006, no en 1025. 3. Las piernas están separadas 65 px: ponlas a 42. 4. El horizonte está en y 710, con colinas: ponlo en 650, plano. 5. Las sombras son cortas y se alejan de la cámara: hazlas largas, hacia la cámara y hacia la izquierda. 6. El cielo es demasiado oscuro y está demasiado saturado: luminosidad 200 y saturación 0,04, no 103 y 0,73.

**Un fotograma (extra, no sale en el vídeo)** · P1D

```text
Cuadro vertical, 1080x1920, montado en Blender. Usa measurements.md para
el tamaño del personaje, el grosor de línea, el horizonte, los colores y
el subtítulo. [CAMBIA ESTO POR TU ESCENA: Un prado verde enorme, vacío y
llano, bajo un sol bajo, con sombras largas hacia la cámara y una valla
de madera muy al fondo. Justo en el centro, una vaca adormilada, marrón
y blanca: una imagen plana, como un recortable, que siempre mira a la
cámara. Un ciclista, también un recortable plano, acaba de rebotar
contra su costado y está sentado en la hierba. Subtítulo blanco con
borde negro: una vaca.] Renderiza una imagen fija, ponla al lado de
reference.png al mismo tamaño y hazme una lista de lo que es distinto.
```

</details>

</details>

<details>
<summary><h2>Estilo 2: figuras de bloques de juguete</h2></summary>

Antes, guarda en la carpeta una captura de un Short que te guste. Basta con pausar y capturar.

**1. Medir** · P2A

```text
En esta carpeta hay una captura de pantalla de un Short de bloques de
juguete. Si no se llama reference.png, cópiala con ese nombre. Escálala
a 1080x1920 y mídela con un script de Python, no a ojo. Necesito
proporciones: el ancho de la cabeza dividido entre el ancho del torso,
el alto de la cabeza dividido entre su ancho, cómo de redondeadas están
las esquinas de la cabeza, si hay cuello, el ancho del brazo y el de la
mano divididos entre el ancho del torso, y el alto del torso y el de las
piernas divididos entre el ancho del torso. Después: qué parte del ancho
del cuadro ocupa la cabeza, qué parte del alto del cuadro ocupa la
figura, dónde queda el horizonte, la altura de una letra mayúscula del
subtítulo y dónde van sus líneas, y los colores del cielo, del suelo y
de la palabra en rojo en código hexadecimal. Guárdalo en
measurements.md.
```

**2. Montar tu muñeco** · P2B

```text
Monta en Blender mi propio muñeco de bloques de juguete con formas
sencillas, usando las proporciones de measurements.md. Lleva [CAMBIA
ESTO POR LO TUYO: una gorra naranja, una camiseta de rayas verdes y un
pantalón azul oscuro]. Sin logotipos, y nada que salga de ningún juguete
ni juego real. Dibuja la cara como una imagen plana en la parte
delantera de la cabeza. Renderiza una imagen fija de frente, ponla
encima de reference.png al 50 % de opacidad y al mismo tamaño, y hazme
una lista de todo lo que no encaje.
```

**3. Corregir** · PC

```text
Corrige la lista que me acabas de dar, de uno en uno, usando siempre el
número medido en measurements.md. Después de cada cambio, vuelve a
superponer mi imagen sobre reference.png al 50 % y enséñamela. No pases
al siguiente punto hasta que ese encaje.
```

**4. Hacer las caras** · P2D

```text
Hazle seis caras como imágenes planas: neutra, desconcertada, sonrisa de
pillo, pánico con los ojos hacia arriba y la boca en zigzag, de
listillo, y empapada. Enséñame las seis en una sola imagen.
```

**5. Hacer un plano** · P2E

```text
Plano 5, del segundo 9,8 al 11,6: mira hacia arriba. Un número 3 rojo
flota justo encima de su gorra. Cámbiale la cara a la de pánico. Detrás
de él, más pequeño, su jefe, con traje gris, un bloque blanco en la
cabeza y un 0 rojo encima. Subtítulo en mayúsculas, en dos líneas: EL
TUYO: TRES, con TRES en rojo. Renderízalo primero en pequeño, como
prueba.
```

El último es nuestro ejemplo: cambia lo que pasa y los segundos por los tuyos. Repítelo con cada plano. Al final, pide a Claude que los una con tu voz y los subtítulos.

<details>
<summary>Ver nuestra corrección del vídeo (P2C)</summary>

Es solo un ejemplo: la tuya tendrá otros números.

> 1. La cabeza mide 0,92 del ancho del torso: ponla en 0,61, e igual de alta que de ancha. 2. Quita el cuello: la barbilla se apoya en el torso. 3. Los brazos miden 0,32 del ancho del torso: ponlos en 0,46, y cambia los dedos por una mano que sea un bloque liso. 4. El cielo es demasiado oscuro, #2395E2 arriba: ponlo en #84DAFB. 5. El subtítulo es demasiado grande: mayúsculas de 30 px de alto, no de 52, en dos líneas como mucho, en blanco y con una palabra en rojo.

</details>

</details>

<details>
<summary><h2>Estilo 3: mapa en relieve 3D</h2></summary>

Antes, guarda en la carpeta una captura de un Short que te guste. Basta con pausar y capturar.

**1. Medir** · P3A

```text
En esta carpeta hay una captura de pantalla de un Short de mapas en 3D.
Si no se llama reference.png, cópiala con ese nombre. Escálala a
1080x1920 y mídela con un script de Python, no a ojo: qué parte del
cuadro ocupa cada territorio teñido, si los territorios se salen por los
bordes, la inclinación de la cámara (dime si es una estimación), cómo de
claro es el fondo marino vaciado, la altura, la inclinación y el borde
de los rótulos de los países, el ancho y el color de la línea de medida,
y el tamaño y la altura del subtítulo. Guárdalo en measurements.md.
```

**2. Hacer el mapa** · P3B

```text
Descarga datos abiertos y gratuitos de la línea de costa de [CAMBIA ESTO
POR TU SITIO: el estrecho de Bering, desde Alaska hasta la Rusia
continental] (Natural Earth, escala 1:50.000.000, la que llaman 50m; es
de dominio público). Monta en Blender los dos territorios como placas
elevadas y, entre ellos, un fondo marino sencillo como malla 3D. El
fondo marino es una ilustración, no datos de profundidad: dilo en el
archivo. Guarda cada fuente y su licencia en un archivo llamado
LICENSES.md, y dime cuáles piden que se las cite.
```

**3. Darle el aspecto** · P3C

```text
Usa measurements.md. Vista casi cenital. Los dos territorios se salen
del cuadro: [CAMBIA ESTO POR LO TUYO: Rusia a la izquierda, teñida de
azul con rayas diagonales claras; Alaska a la derecha, teñida de rosa].
Un mar verde azulado, plano y liso. Rótulos gruesos, blancos y en
cursiva, sin contorno, girados 6 grados: [RUSIA, EE. UU.]. Una línea
amarilla continua de costa a costa, con borde oscuro y la etiqueta [~80
km]. Renderiza una imagen fija, ponla encima de reference.png al 50 % de
opacidad y al mismo tamaño, y hazme una lista de todo lo que no encaje.
```

**4. Corregir** · PC

```text
Corrige la lista que me acabas de dar, de uno en uno, usando siempre el
número medido en measurements.md. Después de cada cambio, vuelve a
superponer mi imagen sobre reference.png al 50 % y enséñamela. No pases
al siguiente punto hasta que ese encaje.
```

**5. Hacer un plano** · P3E

```text
Plano 4, del segundo 6,4 al 9,4: la cámara se inclina hasta unos 45
grados y el mar se vacía, dejando ver un fondo marino marrón con curvas
de nivel finas. Un ancla blanca sobre la línea amarilla, con la etiqueta
~55 m. La forma del fondo marino es una ilustración, no una profundidad
medida; solo la cifra es real. Renderízalo primero en pequeño, como
prueba.
```

El último es nuestro ejemplo: cambia lo que pasa y los segundos por los tuyos. Repítelo con cada plano. Al final, pide a Claude que los una con tu voz y los subtítulos.

Comprueba tú la distancia antes de publicar. Y si algún dato pide que lo cites, cítalo en la descripción.

<details>
<summary>Ver nuestra corrección del vídeo (P3D)</summary>

Es solo un ejemplo: la tuya tendrá otros números.

> 1. Los territorios son dos islas pequeñas, el 6 % y el 1,5 % del cuadro: acerca la cámara hasta que los dos se salgan por los bordes y cada uno ocupe entre el 12 y el 16 %. 2. La cámara está inclinada 45 grados: para el plano teñido, ponla casi en vertical, mirando hacia abajo. 3. El fondo marino es demasiado claro: baja su luminosidad media de 135 a 93. 4. La tierra proyecta sombras largas y duras sobre el fondo marino: desactiva esas sombras proyectadas. 5. Los rótulos llevan un contorno negro: quítaselo y ponles una sombra corta y suave.

</details>

</details>

<details>
<summary><h2>Estilo 4: historias en una calle de noche</h2></summary>

Antes, guarda en la carpeta una captura de un Short que te guste. Basta con pausar y capturar.

**1. Medir** · P4A

```text
En esta carpeta hay una captura de pantalla de un Short de calle de
noche. Si no se llama reference.png, cópiala con ese nombre. Escálala a
1080x1920 y mídela con un script de Python, no a ojo: el ángulo de la
calle en pantalla y el de las líneas que la cruzan, la altura de la
persona en píxeles, el trazo de la X roja, el tamaño del disco de color
bajo los pies, dónde van las dos líneas de texto, el grosor del
contorno, el tamaño de la trama de las paredes y del asfalto, y los
colores en hexadecimal del asfalto, la acera, el paso de cebra, las
ventanas encendidas y cada color del texto. Guárdalo en measurements.md.
```

**2. Hacer la calle** · P4B

```text
Usa measurements.md. Una esquina de noche, en cuadro vertical, vista
desde muy arriba, con la calle subiendo por el cuadro en diagonal. Azul
marino apagado y morado oscuro. [CAMBIA ESTO POR TU CALLE: Ventanas
encendidas de color crema amarillento, una lavandería abierta las 24
horas con las luces encendidas, una panadería cerrada, un banco, dos
farolas altas con su charco de luz y sin resplandor, y un paso de
cebra.] Contorno fino de cómic y una trama de puntos en las sombras.
Tejados oscuros a lo largo de la parte baja del cuadro. Renderiza una
imagen fija, ponla encima de reference.png al 50 % de opacidad y al
mismo tamaño, y hazme una lista de todo lo que no encaje.
```

**3. Poner el personaje y las señales** · P4C

```text
Un personaje pequeño, de más o menos una décima parte de la altura del
cuadro, a mitad del paso de cebra: [CAMBIA ESTO POR TU PERSONAJE:
impermeable azul cielo, moño morado berenjena, botas rojas, dos barras
de pan] y un disco verde lima a sus pies. Un rastro de huellas lima que
cruza la calle y dobla de vuelta por la acera de enfrente. En la acera
de este lado, una copia de ella roja y transparente que sale corriendo
todo recto, con una X roja encima, y detrás [CAMBIA ESTO POR TU PELIGRO:
el morro de una furgoneta gris]. Texto arriba, centrado, en dos líneas,
en minúsculas y negrita: [CAMBIA ESTO POR TU CONSEJO: cruza (en lima) /
y da media vuelta (en blanco)].
```

**4. Corregir** · PC

```text
Corrige la lista que me acabas de dar, de uno en uno, usando siempre el
número medido en measurements.md. Después de cada cambio, vuelve a
superponer mi imagen sobre reference.png al 50 % y enséñamela. No pases
al siguiente punto hasta que ese encaje.
```

**5. Hacer un plano** · P4E

```text
Plano 4, del segundo 6,0 al 8,0: el rastro lima se dibuja solo por el
paso de cebra y de vuelta por la acera de enfrente, y ella lo sigue. El
texto entra palabra a palabra, subiendo, y pasa de gris a color. Anima
primero las señales; a ella le basta con un ciclo de andar. Renderízalo
primero en pequeño, como prueba.
```

El último es nuestro ejemplo: cambia lo que pasa y los segundos por los tuyos. Repítelo con cada plano. Al final, pide a Claude que los una con tu voz y los subtítulos.

Son dibujos animados, no un consejo profesional de seguridad. Si te sientes en peligro, llama al número de emergencias de tu país.

<details>
<summary>Ver nuestra corrección del vídeo (P4D)</summary>

Es solo un ejemplo: la tuya tendrá otros números.

> 1. La calle va a 17 grados en pantalla y debería subir a 34: gira la cámara de 30 a 55 grados y baja su ángulo de 33 a 28. 2. La X pesa demasiado: un trazo de 14 px, no de 21. 3. Quita los conos de luz de los faros sobre el asfalto y el resplandor de las farolas. 4. Las farolas son demasiado bajas: 2,6 veces la persona, no 1,4. 5. El rastro de la persona a la que siguen es lima, no amarillo.

</details>

</details>

---

## ¿Es tu primera vez?

Abre [Claude Code](https://claude.com/claude-code) en una carpeta vacía y pega estos dos, solo una vez. Claude Code necesita un plan de pago; lo demás es gratis.

**Instalar las skills** · PI

```text
Instala las cuatro skills gratis de
https://github.com/MotorDeShorts/skills-shorts: clónalo en
./skills-shorts (si no hay git, descarga el ZIP y descomprímelo ahí),
ejecuta python3 skills-shorts/install.py (en Windows, python
skills-shorts/install.py), ayúdame a arreglar lo que marque como MISSING
y avísame cuando las cuatro skills estén listas.
```

**Probar Blender** · P0

```text
Busca Blender en este ordenador y dime qué versión es. Escribe un script
de Python que monte un suelo gris, un cubo y un sol. Ejecuta Blender en
segundo plano, sin ventana, renderiza una imagen vertical de 1080x1920
en esta carpeta, ábrela tú mismo y dime qué ves. Si no encuentras
Blender, dímelo, explícame cómo instalarlo y para ahí.
```

## Tu historia y tu voz

**Escribir una historia nueva** · H1

```text
Debajo te pego lo que se dice en un Short que funcionó; lo he apuntado
yo viéndolo. Hazme una lista de sus momentos, en orden, una línea por
momento, con tus propias palabras y sin copiar sus frases. Después
ayúdame a escribir una historia nueva sobre esos momentos, con mis
propios personajes, objetos y chistes: tres versiones. [PEGA AQUÍ LO QUE
HAS APUNTADO]
```

**Comprobar que no has copiado frases** · H2

```text
Compara mi guion con lo que te pegué de ese Short. Hazme una lista de
todos los tramos de cuatro palabras seguidas que compartan los dos, y
reescribe esas líneas.
```

**Poner tu voz** · PV

Graba tu guion con el móvil y mete el archivo en la carpeta.

```text
En esta carpeta hay una grabación de voz con mi guion. Si no se llama
voice.m4a, búscala y dime cómo se llama. Claude Code no puede escuchar
audio por sí solo, así que instala una herramienta gratuita de voz a
texto que funcione en este ordenador, transcribe la grabación y guarda
en words.json el inicio y el final de cada palabra. Después haz que cada
plano y cada subtítulo cuadren con esas palabras.
```
