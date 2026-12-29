# Los prompts del vídeo

En el mismo orden que en el vídeo. Copia, pega y mira lo que sale antes de pasar al siguiente. **Lo que va entre [corchetes] es nuestro ejemplo: pon lo tuyo.**

- [La voz, lo primero](#la-voz-lo-primero)
- [Estilo 1: personaje plano en un mundo 3D](#estilo-1-personaje-plano-en-un-mundo-3d)
- [Estilo 2: figuras de bloques de juguete](#estilo-2-figuras-de-bloques-de-juguete)
- [Estilo 3: mapa en relieve 3D](#estilo-3-mapa-en-relieve-3d)
- [Estilo 4: historias en una calle de noche](#estilo-4-historias-en-una-calle-de-noche)

## La voz, lo primero

Copia esto y pégalo. Claude hace la voz y saca en qué segundo se dice cada palabra. Tú solo entras en tu cuenta de ElevenLabs y dices que sí al precio, que se paga con tus créditos. **¿Tu Short no lleva voz? Sáltatelo.**

```text
Haz tú la voz de mi Short con ElevenLabs. El texto es:
[pega aquí el texto de tu Short]

1. Si en esta carpeta ya hay un audio con ese texto, úsalo y pasa al
   punto 4.
2. Si ElevenLabs no está conectado, conéctalo tú con su servidor MCP
   oficial, https://api.elevenlabs.io/v1/mcp, y dime paso a paso qué
   pulso para entrar en mi cuenta. Si hay que reiniciar la sesión,
   avísame. No me pidas claves ni contraseñas.
3. Elige una voz que pegue con el texto. Dime cuál es, cuántos créditos
   cuesta y si mi plan me deja usarla en YouTube, y espera mi sí. Haz
   una sola toma, descárgala y guárdala en esta carpeta como voice.mp3.
   Si no puedes descargarla, dime qué botón pulso.
4. Claude Code no puede escuchar audio por sí solo, así que instala una
   herramienta gratuita de voz a texto que funcione en este ordenador.
   Transcribe el audio, corrige con mi texto las palabras que oiga mal y
   guarda en words.json el inicio y el final de cada palabra.
5. Enséñame la lista de palabras con su segundo y para. Desde ahora,
   cada plano y cada subtítulo tienen que cuadrar con ella.
```

## Estilo 1: personaje plano en un mundo 3D

### Paso 1 · Medir

Pausa un Short de este estilo, haz una captura, métela en tu carpeta y pega esto. Claude saca las medidas. (P1A)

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

### Paso 2 · Dibujar y superponer

Dibuja tu personaje con esas medidas y lo pone encima de la captura, para ver qué no encaja. (P1B)

```text
Dibuja mi propio personaje como una imagen 2D plana con los números de
measurements.md: el mismo contorno de cabeza, las mismas proporciones y
el mismo grosor de línea. Lo demás es mío: [CAMBIA ESTO POR LO TUYO: un
gorro de pescador azul cielo, un chaleco acolchado rojo y unas botas
amarillas]. Pon mi dibujo encima de reference.png, al mismo tamaño y al
50 % de opacidad, guárdalo como overlay.png, ábrelo tú mismo y hazme una
lista de todo lo que no encaje, con la diferencia en píxeles.
```

### Paso 3 · Corregir la lista

Pega este cuando Claude te dé la lista de lo que no encaja. Corrige punto por punto, y repítelo hasta que encaje. (PC)

```text
Corrige la lista que me acabas de dar, de uno en uno, usando siempre el
número medido en measurements.md. Después de cada cambio, vuelve a
superponer mi imagen sobre reference.png al 50 % y enséñamela. No pases
al siguiente punto hasta que ese encaje.
```

<details>
<summary>Nuestra lista del vídeo (P1C). La tuya tendrá otros números</summary>

> Corrige solo esto, de uno en uno, y enséñame otra vez la superposición después de cada cambio. 1. La cabeza: usa los puntos del contorno trazado, no la vuelvas a dibujar a partir de una descripción. 2. El cuerpo mide 124 px de ancho arriba y 144 abajo: ponlo en 133 y 134, y termínalo en y 1006, no en 1025. 3. Las piernas están separadas 65 px: ponlas a 42. 4. El horizonte está en y 710, con colinas: ponlo en 650, plano. 5. Las sombras son cortas y se alejan de la cámara: hazlas largas, hacia la cámara y hacia la izquierda. 6. El cielo es demasiado oscuro y está demasiado saturado: luminosidad 200 y saturación 0,04, no 103 y 0,73.

</details>

### Paso 4 · Tu historia

Mira un Short que funcionó y apunta lo que se dice. Con esto sacas su orden y escribes una historia tuya. (H1)

```text
Debajo te pego lo que se dice en un Short que funcionó; lo he apuntado
yo viéndolo. Hazme una lista de sus momentos, en orden, una línea por
momento, con tus propias palabras y sin copiar sus frases. Después
ayúdame a escribir una historia nueva sobre esos momentos, con mis
propios personajes, objetos y chistes: tres versiones. [PEGA AQUÍ LO QUE
HAS APUNTADO]
```

Después, comprueba que no has copiado frases. (H2)

```text
Compara mi guion con lo que te pegué de ese Short. Hazme una lista de
todos los tramos de cuatro palabras seguidas que compartan los dos, y
reescribe esas líneas.
```

### Paso 5 · Plano a plano

Pide el movimiento de un plano cada vez. Este es nuestro ejemplo: cambia lo que pasa y los segundos. (P1E)

```text
Plano 6, del segundo 17,5 al 19,4: vista general, con una pequeña
sacudida de cámara en el golpe. Tres ciclistas llegan en curva desde
tres lados y chocan con la vaca a la vez. Tres sándwiches salen volando
por el mismo lado, y un casco aterriza encima de la vaca. Ella sigue
masticando. Todo son recortables planos: sin huesos ni articulaciones.
Subtítulo: tres. Renderízalo primero en pequeño, como prueba.
```

## Estilo 2: figuras de bloques de juguete

### Paso 1 · Medir proporciones

Pausa un Short de este estilo, haz una captura, métela en tu carpeta y pega esto. Claude saca las medidas. (P2A)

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

### Paso 2 · Construir

Monta tu muñeco con esas proporciones. (P2B)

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

### Paso 3 · Superponer y corregir

Pega este cuando Claude te dé la lista de lo que no encaja. Corrige punto por punto, y repítelo hasta que encaje. (PC)

```text
Corrige la lista que me acabas de dar, de uno en uno, usando siempre el
número medido en measurements.md. Después de cada cambio, vuelve a
superponer mi imagen sobre reference.png al 50 % y enséñamela. No pases
al siguiente punto hasta que ese encaje.
```

<details>
<summary>Nuestra lista del vídeo (P2C). La tuya tendrá otros números</summary>

> 1. La cabeza mide 0,92 del ancho del torso: ponla en 0,61, e igual de alta que de ancha. 2. Quita el cuello: la barbilla se apoya en el torso. 3. Los brazos miden 0,32 del ancho del torso: ponlos en 0,46, y cambia los dedos por una mano que sea un bloque liso. 4. El cielo es demasiado oscuro, #2395E2 arriba: ponlo en #84DAFB. 5. El subtítulo es demasiado grande: mayúsculas de 30 px de alto, no de 52, en dos líneas como mucho, en blanco y con una palabra en rojo.

</details>

### Paso 4 · Seis caras

Hace todas las caras de una vez. Para actuar, solo hay que ir cambiándolas. (P2D)

```text
Hazle seis caras como imágenes planas: neutra, desconcertada, sonrisa de
pillo, pánico con los ojos hacia arriba y la boca en zigzag, de
listillo, y empapada. Enséñame las seis en una sola imagen.
```

## Estilo 3: mapa en relieve 3D

### Paso 1 · Medir

Pausa un Short de este estilo, haz una captura, métela en tu carpeta y pega esto. Claude saca las medidas. (P3A)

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

### Paso 2 · Costas de verdad

Descarga las costas reales de tu sitio y monta el mapa. No quites la última frase: algunos datos piden que los cites. (P3B)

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

### Paso 3 · El aspecto

Pone los colores, los nombres y la línea con la distancia. Comprueba tú esa distancia antes de publicar. (P3C)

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

### Paso 4 · Superponer y corregir

Pega este cuando Claude te dé la lista de lo que no encaja. Corrige punto por punto, y repítelo hasta que encaje. (PC)

```text
Corrige la lista que me acabas de dar, de uno en uno, usando siempre el
número medido en measurements.md. Después de cada cambio, vuelve a
superponer mi imagen sobre reference.png al 50 % y enséñamela. No pases
al siguiente punto hasta que ese encaje.
```

<details>
<summary>Nuestra lista del vídeo (P3D). La tuya tendrá otros números</summary>

> 1. Los territorios son dos islas pequeñas, el 6 % y el 1,5 % del cuadro: acerca la cámara hasta que los dos se salgan por los bordes y cada uno ocupe entre el 12 y el 16 %. 2. La cámara está inclinada 45 grados: para el plano teñido, ponla casi en vertical, mirando hacia abajo. 3. El fondo marino es demasiado claro: baja su luminosidad media de 135 a 93. 4. La tierra proyecta sombras largas y duras sobre el fondo marino: desactiva esas sombras proyectadas. 5. Los rótulos llevan un contorno negro: quítaselo y ponles una sombra corta y suave.

</details>

## Estilo 4: historias en una calle de noche

### Paso 1 · Medir

Pausa un Short de este estilo, haz una captura, métela en tu carpeta y pega esto. Claude saca las medidas. (P4A)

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

### Paso 2 · La calle

Construye tu calle con esas medidas. (P4B)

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

### Paso 3 · Las señales

Pone al personaje, el rastro de lo que sí hay que hacer, la X sobre el error y el texto. (P4C)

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

### Paso 4 · Superponer y corregir

Pega este cuando Claude te dé la lista de lo que no encaja. Corrige punto por punto, y repítelo hasta que encaje. (PC)

```text
Corrige la lista que me acabas de dar, de uno en uno, usando siempre el
número medido en measurements.md. Después de cada cambio, vuelve a
superponer mi imagen sobre reference.png al 50 % y enséñamela. No pases
al siguiente punto hasta que ese encaje.
```

<details>
<summary>Nuestra lista del vídeo (P4D). La tuya tendrá otros números</summary>

> 1. La calle va a 17 grados en pantalla y debería subir a 34: gira la cámara de 30 a 55 grados y baja su ángulo de 33 a 28. 2. La X pesa demasiado: un trazo de 14 px, no de 21. 3. Quita los conos de luz de los faros sobre el asfalto y el resplandor de las farolas. 4. Las farolas son demasiado bajas: 2,6 veces la persona, no 1,4. 5. El rastro de la persona a la que siguen es lima, no amarillo.

</details>

### Paso 5 · Animar las señales

Se mueven las señales, no la gente. En el vídeo se explica de palabra; este es el prompt que lo hace. (P4E)

```text
Plano 4, del segundo 6,0 al 8,0: el rastro lima se dibuja solo por el
paso de cebra y de vuelta por la acera de enfrente, y ella lo sigue. El
texto entra palabra a palabra, subiendo, y pasa de gris a color. Anima
primero las señales; a ella le basta con un ciclo de andar. Renderízalo
primero en pequeño, como prueba.
```

Son dibujos animados, no un consejo profesional de seguridad. Si te sientes en peligro, llama al número de emergencias de tu país.
