# Editando los metadatos
[__Fiador 1.1__](https://purl.org/fiador/exe) utiliza la plantilla [___Exposición Virtual___](https://github.com/lpitac/exposicion) para hilar los objetos digitales con sus metadatos.

Para comenzar, prepara los __metadatatos__ de tu colección en formato __CSV__ siguiendo la __plantilla__ __de__ __prueba__ publicada en [Google Sheets](https://docs.google.com/spreadsheets/d/1nN_k4JQB4LJraIzns7WcM3OXK-xxGMQhW1shMssflNM/edit?usp=sharing). 
Lo más recomendable es que hagas una __copia de esta plantilla__ y la guardes en tu cuenta de __Google Drive__. De este modo podrás editarla en línea, lo cual simplifica el proceso ya que se ha optimizado para facilitar su uso (campos desplegables, relleno automático, ...). Una vez editada, descárgala en formato __CSV__ a tu equipo.

## Campos obligatorios

### ObjectID:
Este es el campo que se utiliza para identificar cada objeto. Debe ser una cadena única, toda en minúsculas sin espacios ni caracteres especiales, ya que se utilizará para formar la URL del elemento. Los guiones "-"  y guiones bajos "_" están admitidos, pero no las barras diagonales "/".
Los objetos sin un objectid no se mostrarán en la colección. Los objetos con objectid no único se sobrescribirán.
Valor de ejemplo: coll002

### Título 
El campo de título se utiliza para indicar el nombre del objeto digital. Este debe ser un conjunto corto y descriptivo de palabras que identifiquen el elemento. Cada artículo solo puede tener un título.
Un título no es técnicamente necesario, pero dejará áreas en blanco en la plantilla.
Valor de ejemplo: Haystack Rock
Campos fuertemente sugeridos
Los campos descritos en esta sección no son obligatorios, ¡pero son muy recomendables!

### Display_tempalte
Este campo se utiliza para elegir el tipo de página Elemento y las representaciones de elemento correctas en otras páginas. La configuración de la plantilla permite una gran flexibilidad y simplifica la personalización de su colección, y combinada con los campos de ubicación de objetos que se enumeran a continuación, representa la mayor diferencia con respecto a otras versiones de CollectionBuilder como GH.display_template

display_template:
Establece el tipo de plantilla utilizado para la página Elemento y se utiliza en lógica para elegir representaciones en otras páginas.
Si está en blanco, el objeto se establecerá de forma predeterminada en una página de elemento genérico.
Los valores admitidos coinciden con los archivos que se encuentran en "_layouts/item/". ¡Puede crear nuevas plantillas personalizadas agregando el archivo de diseño en esta carpeta!display_template
Opciones admitidas por defecto: ,, , , , , , ,.imagepdfvideoaudiorecorditempanoramacompound_objectmultiple
image: muestra image_small si está disponible, con reserva de object_location. Agrega vista de galería para abrir imágenes a pantalla completa usando object_location, con respaldo a image_small.
pdf: muestra image_small si está disponible, con reserva a image_thumb o un icono pdf.
video: muestra un vídeo incrustado en la página con soporte predeterminado para archivos de vídeo (utilizando el elemento con object_location como src), YouTube (desde el enlace en object_location) o vídeos de Vimeo (desde el enlace en object_location).<video>
audio: utiliza el elemento para incrustar archivos de audio desde object_location como src.<audio>
panorama: una imagen de 360 grados. Las páginas de elementos utilizarán el visor panorámico basado en Javascript, [Panellum](https://pannellum.org/) para mostrar la imagen en una vista de 360 grados.
record: registro sólo metadatos.
item: página genérica de elemento de reserva, muestra una imagen o icono en función de "image_thumb"
compound_object: un registro para un elemento que incluye varias instancias de archivo que se describen o administran por separado en los metadatos. La página del elemento mostrará una cuadrícula de elementos recopilados (de cualquier tipo CB aceptado) cuyos metadatos y medios se pueden ver en una serie de modales navegables. Los objetos compuestos utilizan un conjunto adicional de convenciones, consulte [a continuación para obtener más detalles](https://collectionbuilder.github.io/cb-docs/docs/metadata/csv_metadata/#compound-object-display-templates).
multiple: un registro de un elemento que incluye varias imágenes (como una postal) que se enumeran por separado en los metadatos. La página del elemento contará con una serie vertical de imágenes grandes que se desplazan hacia abajo en la página y una función de galería emergente. Los múltiplos utilizan un conjunto adicional de convenciones, consulte [a continuación para obtener más detalles](https://collectionbuilder.github.io/cb-docs/docs/metadata/csv_metadata/#compound-object-display-templates).
Consulte "[docs/item-pages.md"](https://github.com/CollectionBuilder/collectionbuilder-csv/blob/main/docs/item_pages.md) en el repositorio de proyectos de CollectionBuilder-CSV para obtener más información.