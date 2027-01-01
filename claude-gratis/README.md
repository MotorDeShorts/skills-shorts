# Shorts animados con Claude gratis

Esta skill la he preparado yo. Detrás hay muchas horas de trabajo y un solo motivo: que tú puedas crear Shorts al estilo de Ricks Clips sin pagar un euro. Es para ti.

La **skill** es un archivo con el decorado, los personajes y las instrucciones que Claude necesita. Un **prompt** es la orden que le escribes.

Son cinco pasos. Cada prompt se copia con el botón que sale en su esquina.

## Paso 1 · Dale la skill a Claude

1. Un solo archivo: descárgalo y no lo abras.

   <a href="https://github.com/MotorDeShorts/skills-shorts/raw/descarga-mundo-3d/shorts-mundo-3d.zip"><img src="img/zip.png" width="420" alt="Descargar shorts-mundo-3d.zip"></a>

   **Solo si lo descargas con Safari, en un Mac.** ¿Usas Chrome u otro navegador? Sáltate esto. Safari puede abrir el archivo solo, y se arregla así:

   1. Abre Safari. Arriba a la izquierda, al lado de la manzana, pulsa **Safari › Ajustes…**
   2. Entra en la primera pestaña, **General**.
   3. Abajo del todo, quita la marca de **Abrir archivos “seguros” al descargarlos**.
   4. Descarga el archivo otra vez. A Claude le das el que acaba en **.zip**, no la carpeta.

2. Entra en [claude.ai](https://claude.ai) desde un ordenador y crea tu cuenta gratis.
3. Pulsa en tu nombre, abajo a la izquierda. **Configuración › Capacidades**. Deja encendida la **ejecución de código y creación de archivos** (en algunas cuentas, **Crear y editar archivos**).
4. Abre un chat nuevo, arrastra el archivo y espera a que suba.
5. Copia el prompt 1, pégalo y envíalo.

### Prompt 1. Abre la skill

```text
Te adjunto un archivo. Abre shorts-mundo-3d.zip, sigue su SKILL.md y
comprueba que todo funciona. No escribas programas ni instales nada.
Cuando ponga LISTO, dímelo en una frase.
```

¿No aparece LISTO? Revisa el interruptor y repite en un chat nuevo.

Todo se hace en un solo chat: en otro, el archivo no está.

## Paso 2 · Elige la historia

### Prompt 2. Pide historias

```text
Dame cinco ideas de Short, como dice SKILL.md en «Si pide ideas».
Historias reales: alguien hace algo que parece un error, otro se burla
y, al final, un porqué que nadie ve venir. Con el enlace de la fuente.
No hagas nada más: espera a que elija.
```

### Prompt 3. Elige la tuya

¿Te gusta una? Pega este prompt con su número. Cambia el 3 por el de tu favorita.

```text
Me quedo con la 3. Haz las fotos, arregla lo que veas mal y enséñame la
hoja. Todavía no hagas el vídeo.
```

¿Ninguna? Pide otras cinco.

```text
Dame otras cinco.
```

¿Ya traías la tuya? Cuéntasela con tus palabras en el hueco.

```text
Tengo esta idea: ___. Repártela en escenas, haz las fotos, arregla lo
que veas mal y enséñame la hoja. Todavía no hagas el vídeo.
```

## Paso 3 · Corrige sobre las fotos

Claude te enseña el Short en viñetas: esa es la hoja. Mira el número de la esquina de cada foto: 2.1 es la escena 2, primera foto. Si todo te gusta, salta al paso 4.

### Prompt 4. Corrige una escena

Rellena los dos huecos: qué escena y qué cambia. Un prompt, un cambio.

```text
En la escena ___ cambia esto: ___. No toques nada más. Enséñame otra vez
las fotos de esa escena.
```

## Paso 4 · Ponle voz

### Prompt 5. Prepara la voz

```text
Quiero ponerle voz a este Short con ElevenLabs. La voz la hago yo en su
web: no me pidas claves.
1. Dame todas las frases, en orden, en un solo texto para copiar. Entre
   una y otra escribe [short pause]. Espera a que adjunte el audio.
2. Cuando lo adjunte, ponlo como dice SKILL.md en «Con voz» y enséñame
   las fotos. Todavía no hagas el vídeo.
```

Claude te da todas las frases, listas para copiar. Ahora, ElevenLabs (el enlace está en la descripción del vídeo):

1. Crea tu cuenta gratis.
2. Entra en **Texto a voz** (en inglés, **Text to Speech**).
3. Pega las frases.
4. Escucha las voces en español y quédate con una.
5. Dale a generar, que es cuando se gastan los créditos.
6. Descarga el audio.

Vuelve al mismo chat, arrastra el audio y envíalo. Claude te enseña las fotos otra vez.

## Paso 5 · Pide el vídeo

### Prompt 6. Pide el vídeo

```text
Me gusta. Haz el vídeo. Si pone PAUSA, repite la misma orden hasta que
ponga TERMINADO, sin preguntarme. Después dame final.mp4 para descargar
y, en un bloque para copiar: un título que haga la pregunta sin contar
el final, una línea de descripción y tres hashtags.
```

Cuando ponga TERMINADO, descarga `final.mp4`. Si Claude se queda callado, escribe:

```text
sigue
```

¿Te avisa de que has llegado al límite? Ahí pone a qué hora puedes seguir, en este mismo chat.

¿Quieres otro Short? Mismo chat, cinco historias nuevas, y vuelta al paso 2.

## Súbelo a YouTube

1. En el ordenador, entra en [YouTube Studio](https://studio.youtube.com). ¿Sin canal? Créalo antes: en YouTube, pulsa en tu foto de perfil y ve a **Configuración › Añadir o gestionar canales › Crea un canal**.
2. Arriba a la derecha, **Crear › Subir vídeos**, y elige `final.mp4`.
3. Pega el título que te dio Claude. Debajo, en la descripción, pega la línea y los tres hashtags.
4. En **Audiencia**, marca **No, no es contenido creado para niños**, salvo que tu Short esté pensado para niños.
5. Pulsa **Siguiente** hasta llegar a **Visibilidad**. ¿Lo quieres ya? **Público**, y publicar. ¿Prefieres elegir la hora? **Programar**, con día y hora.
6. ¿Qué hora? Si empiezas de cero, entre las siete y las ocho de la tarde, hora del país de tu público.
