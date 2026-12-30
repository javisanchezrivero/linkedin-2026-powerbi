# Mi 2026 en LinkedIn: plantilla de Power BI

Plantilla para convertir tu analítica de LinkedIn de 2026 en un informe interactivo de Power BI: cada rayo y cada torre son un día de tu año, y todo se filtra al pulsar.

**[Descargar la plantilla (.pbit)](https://github.com/javisanchezrivero/linkedin-2026-powerbi/releases/latest/download/LinkedIn-2026-plantilla.pbit)**

[![Página «El ritmo del año» del informe](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhkqSKqEaae-Og4EXxcRHbXitDkLrpiOqWSQ8hwZLyVKzKjnAsSwBFes0dSYiJA_CaIN8eRn6KNt6_c2jjt0egYQNu6gjsz0v8E6XFucJ_ZIRh3-PPJtLtyjTjAINKlLePiPRSVc33jax_qm_6JM1TsBwj4Wk2geWwrsVxBOQ_DWcp7EpRM4R04YfQLaP4/s1600/mi-2026-en-linkedin-ciudad.jpg)](https://losdatoscomoherramienta.blogspot.com/2026/12/mi-2026-en-linkedin-contado-con-power-bi.html)

Puedes ver el informe en funcionamiento en [la entrada del blog](https://losdatoscomoherramienta.blogspot.com/2026/12/mi-2026-en-linkedin-contado-con-power-bi.html).

## Qué necesitas

- Power BI Desktop en Windows, en una versión reciente. La plantilla se creó con la de diciembre de 2026.
- Conexión a Internet la primera vez, para que se cargue el objeto visual **HTML Content** de AppSource. Si tu organización bloquea los objetos visuales sin certificar, no se verá.
- El Excel de analítica que exporta LinkedIn, **con LinkedIn en español**, porque la plantilla busca las hojas y las columnas por su nombre en ese idioma.

## Cómo usarla

1. En LinkedIn, abre la analítica de tus publicaciones, elige el periodo de 2026 y pulsa **Exportar**. Se descarga un archivo `.xlsx`. LinkedIn [permite elegir hasta 365 días](https://www.linkedin.com/help/linkedin/answer/a701208).
2. Comprueba que el Excel tiene las hojas `DESCUBRIMIENTO`, `INTERACCIÓN`, `PUBLICACIONES PRINCIPALES` y `SEGUIDORES`. No cambies sus nombres ni su contenido.
3. Abre la plantilla. En **RutaExcel**, escribe la ruta completa del archivo, por ejemplo `C:\Descargas\MiExport.xlsx`, sin comillas, y pulsa **Cargar**.
4. Guarda el resultado como `.pbix`.

## Ponle tu nombre y tu foto

Son dos medidas de la tabla `Medidas`:

| Medida | Carpeta | Qué poner |
| --- | --- | --- |
| `Nombre portada` | `0 Personalizar` | Tu nombre, entre comillas |
| `HTML foto` | `4 HTML` | Tu foto en base64, entre comillas, con este formato: `"data:image/jpeg;base64,…"` |

Usa una foto cuadrada y pequeña, de unos 300 × 300 píxeles.

## Límites

- El calendario y los textos son de **2026**. Para otro año hay que adaptar la tabla `Calendario` y varias medidas.
- LinkedIn solo exporta el detalle de las 50 publicaciones principales. De los seguidores da las altas, pero no las bajas.
- El título y el tema de cada publicación se deducen de su enlace, con reglas pensadas para mis publicaciones. Seguramente tendrás que cambiar las de los temas en la tabla `Publicación`.

## Tus datos

La plantilla no contiene datos míos ni envía los tuyos a ningún sitio mío: se cargan en tu ordenador. Si después publicas tu informe con «Publicar en la web», cualquiera con el enlace podrá ver los datos del modelo.

## Autoría y licencia

Creado por **Javier Sánchez Rivero**, [Los Datos como Herramienta](https://losdatoscomoherramienta.blogspot.com), para la comunidad.

Se distribuye con licencia [Creative Commons Atribución-NoComercial 4.0 Internacional](LICENSE.md): puedes usarla, compartirla y adaptarla si citas al autor. **Quedan prohibidos su venta y cualquier uso comercial.**

Este proyecto no tiene relación con LinkedIn ni con Microsoft.