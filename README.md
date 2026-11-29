# Actividades de primaria

Actividades interactivas para repasar en casa (5.º de primaria, Comunidad de Madrid).

## Publicar en GitHub Pages
1. Sube el contenido de esta carpeta a un repositorio nuevo (por ejemplo `actividades-primaria`).
2. En el repositorio: **Settings → Pages → Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. La web quedará en `https://TU-USUARIO.github.io/actividades-primaria/`.

Enlace a la web actual [aquí](https://nietootein.github.io/actividades-primaria/).

## Añadir una actividad
1. Nombra el archivo `asignatura-recurso-NN.html` (por ejemplo `mates-recurso-01.html`). Asignaturas: `lengua`, `mates`, `naturales`, `sociales`, `ingles` y `musica`.
2. Súbelo a la raíz del repositorio.
3. Añade una línea a la lista `RECURSOS` de `index.html`, indicando el curso (`curso:5`).

La numeración es por asignatura y no se repite aunque en el futuro haya varios cursos (por ejemplo, si `lengua-recurso-01` es de 5.º, la siguiente actividad de Lengua será `lengua-recurso-02`, sea del curso que sea).

## Recursos
| Archivo | Curso | Asignatura | Título |
|---|---|---|---|
| lengua-recurso-01.html | 5.º | Lengua | Academia de Dragones |
| mates-recurso-01.html | 5.º | Matemáticas | La Noche de los Números |
| naturales-recurso-01.html | 5.º | Ciencias de la Naturaleza | El Laboratorio de las Mil Especies |
| sociales-recurso-01.html | 5.º | Ciencias Sociales | La Fábrica de los Paisajes |
| ingles-recurso-01.html | 5.º | Inglés | Pawprint Air: la vuelta al mundo |
| musica-recurso-01.html | 5.º | Música | La Travesía de las Islas Musicales |

## Música: tipos de retos, sonido y micrófono
En `musica-recurso-01.html`, al escribir el nombre se eligen los tipos de retos (se pueden cambiar después en el mapa):

- **Ver y pensar** (siempre incluidos).
- **Ritmos con toques**: se tocan en la pantalla, con un clic o con la barra espaciadora; funcionan sin sonido (la cuenta de 4 también se ve).
- **Retos de escuchar**: necesitan altavoces o auriculares.
- **Tocar con tu flauta**: la actividad escucha la flauta dulce por el micrófono y reconoce la nota (digitación barroca, del Do grave al Re agudo). El sonido se analiza en el propio navegador: no se graba ni se envía a ningún sitio. Si no hay micrófono o flauta, cada reto se puede hacer en la flauta de la pantalla.

## Inglés: idioma, voz y escritura
En `ingles-recurso-01.html` las instrucciones y los mensajes están en inglés sencillo; el botón **«¿Me lo traduces?»** muestra cada instrucción (y cada explicación) en español. Al escribir el nombre se eligen los tipos de retos (se pueden cambiar en el mapa):

- **Look and think** (siempre incluidos): banderas, relojes, frases para completar eligiendo, ordenar, emparejar, pintar banderas…
- **Listening**: usa la voz del propio navegador (síntesis de voz, en inglés británico si está disponible). Si el navegador no tiene voz, el reto muestra el texto para leerlo, sin penalizar.
- **Writing**: se escriben palabras y frases con el teclado. Los países y las nacionalidades deben llevar mayúscula.

Los textos de lectura son resúmenes propios de los del libro. La población de Singapur se ha actualizado con datos oficiales (6,21 millones en junio de 2026, *Population in Brief 2026*).

## Informe para la familia o el profesorado
Cada actividad tiene, en su pantalla principal, el botón **«Informe para tu familia o tu profe»**. El informe muestra:

- Actividad, fecha del informe, fecha desde la que hay datos registrados, número de sesiones y fechas de la primera y la última.
- Zonas completadas y logros conseguidos.
- Porcentaje de aciertos al primer intento, en total y por zona.
- **Conviene repasar**: en Lengua, Matemáticas e Inglés, los conceptos con menos del 70 % de aciertos (mínimo, 2 retos); en Ciencias de la Naturaleza, Ciencias Sociales y Música, las mesas, salas o islas con menos del 70 % (mínimo, 3 retos) y los enunciados de los retos más fallados.

Se puede **compartir** (menú del dispositivo), **copiar como texto** o **imprimir / guardar en PDF**. El texto para el alumno o la alumna usa la forma elegida al empezar; el informe para el adulto está redactado en lenguaje neutro.

Los datos del informe se guardan solo en el navegador (`localStorage`), en una clave propia (`…-informe`) que no modifica el progreso del juego. Los resultados no se envían a ningún servidor. Desde el propio informe se pueden borrar sus datos sin tocar el progreso.

## Estadísticas de visitas
La web publicada cuenta las visitas con [GoatCounter](https://www.goatcounter.com/) (panel: `nietootein.goatcounter.com`), de forma anónima y sin cookies.

- Se registra cada visita a la portada y a cada actividad, y, como eventos, cuándo se abre el informe y cuándo se comparte, se copia o se imprime (por ejemplo, `informe-abierto-lengua`).
- **No se envían** el nombre, las respuestas ni los resultados: siguen guardándose solo en el navegador.
- Solo se cuenta en `nietootein.github.io`. Al abrir los archivos en local o desde una copia en otra web no se envía nada.
- No se carga ningún script externo: cada HTML incluye unas líneas propias que llaman a la dirección de recuento de GoatCounter, así que las actividades siguen siendo un único archivo y funcionan sin conexión.

Si reutilizas estas actividades en tu propia web, cambia o elimina `GC_URL` y `GC_HOST` al final del código de cada archivo.

## Licencia
© 2026 NietooteiN. Estas actividades se publican bajo la licencia [Creative Commons Atribución/Reconocimiento-NoComercial-CompartirIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es).

Puedes usarlas, copiarlas y adaptarlas siempre que:
- **Cites la autoría:** «Actividades de primaria, por NietooteiN, CC BY-NC-SA 4.0».
- **No las uses con fines comerciales.**
- **Compartas tus adaptaciones con la misma licencia.**

El texto legal completo está en el archivo [LICENSE](LICENSE).
