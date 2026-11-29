---
title: Política de privacidad del programa de publicación de youtube-nicho
---

# Política de privacidad del programa de publicación de youtube-nicho

- Versión 5, del 29 de noviembre de 2026. Esta página es la página principal del programa y su política de privacidad.


## 1. Qué es este programa

- Es un programa que corre en el ordenador del dueño del canal y **usa los servicios de la API de YouTube** (YouTube API Services) para escribir en los vídeos del propio canal y para leer las cifras de su público, con los permisos que da el dueño desde su cuenta de Google.
- Solo lo usa el dueño del canal. No tiene más usuarios.
- **Al usar este programa aceptas las Condiciones de servicio de YouTube:** https://www.youtube.com/t/terms
- Como usa servicios de Google, también vale la **Política de privacidad de Google:** http://www.google.com/policies/privacy

## 2. Qué puede hacer con tu permiso

- Pide un solo permiso de Google («youtube.force-ssl»). Google lo describe como ver, editar y borrar vídeos, valoraciones, comentarios y subtítulos, pero **el programa solo hace estas cosas**:
  1. subir el fichero del vídeo que apruebas, **siempre en privado** (se hace público solo a la hora que apruebes), y mirar cuándo lo ha procesado YouTube;
  2. leer un vídeo del canal (título, descripción, etiquetas, categoría, idioma, títulos en otros idiomas y su estado: visibilidad, fecha de publicación, licencia);
  3. cambiar esos textos y el estado del vídeo (visibilidad, día y hora de publicación, licencia, si se puede insertar en otras webs, si se ven sus cifras, la casilla de contenido hecho con IA y si lleva publicidad pagada), cuando apruebas el vídeo; **nunca la marca «hecho para niños»**;
  4. subir la miniatura principal del vídeo que apruebas;
  5. ver qué subtítulos tiene un vídeo (sin su texto) y subir los que apruebas;
  6. ver si un vídeo ya está en una lista del canal y, si no, añadirlo;
  7. dejar en el vídeo el comentario del canal que apruebas;
  8. leer y cambiar la descripción del canal, la de sus listas y sus traducciones, cuando las apruebas.
- **Un segundo permiso, aparte y solo de lectura** («yt-analytics.readonly», ver los informes de YouTube Analytics del contenido propio, y «youtube.readonly», ver la cuenta de YouTube, que Google pide para esos informes). Con él, **el programa solo lee las cifras del público de los vídeos del propio canal**: visitas, tiempo visto, duración media y porcentaje visto, «me gusta», comentarios y veces compartido (el número, no su texto), suscriptores ganados y perdidos, de dónde llega el público, en qué aparatos y dónde lo ve, países, edad y sexo (en porcentajes de grupo, nunca de una persona), suscritos o no y la curva de retención. No puede escribir nada: para eso hace falta el otro permiso. No lee ingresos.
- **Nunca borra nada en YouTube**, no lee ni contesta comentarios de nadie, no toca valoraciones, no sube vídeos que no hayas aprobado y no lee nada de otros canales.
- Antes de cada cambio, necesita la frase con la que apruebas ese vídeo; sin ella, no escribe.

## 3. Qué guarda y cuánto tiempo

| Qué | Dónde | Cuánto tiempo |
|---|---|---|
| El permiso de Google (una clave de acceso que renueva el permiso) | En tu ordenador, en un fichero privado (`.env`) que nunca va a git ni sale en mensajes | Hasta que caduca (7 días en el modo de prueba) o lo retiras |
| Lo que responde Google a cada llamada, tal como llega | En tu ordenador (`data/api_youtube/`) | 7 días como mucho; después se borra solo. Si retiras el permiso, en el momento (§5) |
| Un registro de cada llamada: qué se pidió, cuándo, cuánta cuota gastó y si salió bien | En tu ordenador (`data/publicar/registro_api.jsonl`) | Sin plazo: no lleva ni el permiso ni lo que devuelve Google |
| El permiso de lectura (otra clave de acceso, aparte de la de escribir) | En el mismo fichero privado (`.env`), con otro nombre | Hasta que caduca (7 días si la aplicación sigue en modo de prueba) o lo retiras |
| Las cifras del público que responde Google, tal como llegan | En tu ordenador (`data/analytics/`) | Mientras sigas dando el permiso de lectura: el programa comprueba que sigue cada vez que lee; si pasan 30 días sin poder renovarlo, se borran. Si lo retiras, en el momento (§5) |
| Un registro de cada lectura de cifras: qué informe, cuándo y si salió bien | En tu ordenador (`data/analytics/registro.jsonl`) | Sin plazo: no lleva ni el permiso ni las cifras |
| Cuándo aceptaste esta política, con tu frase, y cuándo diste o retiraste el permiso | En tu ordenador (`data/publicar/`) | Sin plazo |

- No recoge datos de ninguna persona concreta: de quien ve los vídeos, solo las cifras de grupo que da YouTube Analytics (nunca nombres, cuentas ni comentarios).
- No pone cookies ni lee nada de tu navegador. La página donde das el permiso es de Google, con sus propias cookies, según su política.

## 4. Para qué lo usa y con quién lo comparte

- Para publicar los vídeos y los textos del canal que tú apruebas, uno a uno, y comprobar que quedan como los aprobaste; y para leer cómo le va a cada vídeo con su público, los días fijados, y decidir con esas cifras tal como las da YouTube (el programa no calcula ninguna puntuación propia con ellas).
- El programa lo maneja Claude, un asistente de inteligencia artificial de la empresa Anthropic, en tu ordenador y con tu «sí» para cada vídeo. Por eso, lo que el programa lee de YouTube pasa por tu conversación con Claude.
- Nada más: no se vende, no se presta, no se publica ni se pasa a nadie. No hay anuncios ni contenido de terceros dentro del programa.

## 5. Cómo retirar el permiso y qué se borra

- **Cuando quieras, en la página de seguridad de tu cuenta de Google:** https://security.google.com/settings/security/permissions (ahí sale el programa con el nombre que le diste al crearlo).
- **O pidiéndoselo a Claude** («retira el permiso de publicar» o «retira el permiso de lectura»): el programa lo retira en Google, lo quita de tu ordenador y **borra en el momento todo lo que leyó con él**. Ojo: Google dice que retirar un permiso de un programa quita todos los que le diste a ese programa; si pasa, el otro se vuelve a dar.
- Las normas de la API piden borrar lo leído con el permiso en 7 días si lo retiras desde el programa, en 30 si lo retiras desde la página de Google, y también cuando el permiso ya no se puede renovar. Como lo leído con el permiso de publicar se borra solo a los 7 días, se cumplen los tres plazos. Las cifras de YouTube Analytics, las normas dejan guardarlas mientras hagan falta si se comprueba al menos cada 30 días que el permiso sigue: el programa lo comprueba cada vez que lee y las borra si pasan 30 días sin poder renovarlo o si lo retiras.

## 6. Contacto

- El programa lo usa y lo gestiona la misma persona, el dueño del canal. **Si se publica para alguien más, falta poner aquí cómo contactarle** (lo decide el usuario; nunca su correo personal sin que lo diga).
