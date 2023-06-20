## Formato
[__Fiador__](https://purl.org/fiador/exe) utiliza el formato **CSV** para hilar los objetos digitales con sus metadatos. 

Para facilitar su edición se ha creado una **plantilla de prueba** en [Google Sheets](https://docs.google.com/spreadsheets/d/1nN_k4JQB4LJraIzns7WcM3OXK-xxGMQhW1shMssflNM/edit?usp=sharing). 

![](https://github.com/lpitac/fiador/blob/main/capturas/metadatos_google_sheets.svg)

Lo más recomendable es que hagas una **copia de esta plantilla** y la guardes en tu cuenta de **Google Drive**. De este modo podrás editarla en línea, lo cual simplifica el proceso ya que se ha optimizado para facilitar su uso (campos desplegables, relleno automático, ...). 

Una vez editada, tan solo deberás descargarla en formato **CSV** a tu equipo e indicar su ruta de acceso en **Fiador**.

## Campos
A continuación se describen los campos que forman parte de la **plantilla de prueba** publicada en [Google Sheets](https://docs.google.com/spreadsheets/d/1nN_k4JQB4LJraIzns7WcM3OXK-xxGMQhW1shMssflNM/edit?usp=sharing).

### Campos "obligatorios"

#### _objectiD_
Este es el campo que se utiliza para identificar cada objeto digital de la colección. Debe ser una cadena única, toda en minúsculas sin espacios ni caracteres especiales, ya que se utilizará para formar la URL del elemento. Los números, guiones "-"  y guiones bajos "_" están admitidos, pero no las barras diagonales "/".

Los objetos sin un _objectid_ no se mostrarán en la colección. 

Los objetos con _objectid_ no único se sobrescribirán.

`Valor de ejemplo: id000001_1`

#### _nombre de archivo_

`Valor de ejemplo: id000001.jpg`	

#### _parentid_	

`Valor de ejemplo: id000001`

#### _display_template_	
Este campo se utiliza para elegir el tipo de plantilla de página que se usará para representar cada objeto digital. 
Si se deja en blanco, se utilizará una plantilla genérica.

Tipos de plantillas:
* imagen
* pdf
* video 
* audio
* panoramica (vista de 360 grados)
* registro (sólo metadatos)
* archivo (página genérica)
* postal (permite incluir diferentes imágenes de un mismo objeto) 
* recopilación: (permite incluir varios archivos, en cualquiera de los formatos admitidos, relacionados entre sí) 

Los objetos digitales que usen las plantillas "postal" o "recopilación" deben ser descritas en el CSV de una forma muy concreta. [Pulse para obtener más detalles]

`Valor de ejemplo: imagen`

### Campos recomendados
Los campos descritos en esta sección no son obligatorios pero sí muy recomendables.

#### _titulo_	
El campo de título se utiliza para indicar el nombre del objeto digital. Este debe ser un conjunto corto y descriptivo de palabras o números que lo identifiquen. El título no es técnicamente necesario, pero si no se indica se verán áreas en blanco en la plantilla.

`Valor de ejemplo: Postal Arsenal de Ferrol (1906)`

#### _autor_

`Valor de ejemplo: Casa Leira`

#### _fecha_

`Valor de ejemplo: 1906`

#### _descripcion_

`Valor de ejemplo: Postal editada en 1906 por Casa Leira en la que se muestra un vista del Arsenal de Ferrol`

#### _tema_

`Valor de ejemplo: Ferrol; arsenal; tarjeta postal; fototipia`

#### _idioma_

`Valor de ejemplo: Español`

#### _fuente_

`Valor de ejemplo: Biblioteca Nacional de España`

#### _licencia_

`Valor de ejemplo: Copyright BNE`

### Campos opcionales

#### _localizacion_

`Valor de ejemplo: Ferrol`

#### _latitud_

`Valor de ejemplo:`

#### _longitud_

`Valor de ejemplo:`

#### _image_alt_text_

`Valor de ejemplo: Fotografía del Arsenal de Ferrol`

#### _object_transcript_

`Valor de ejemplo:`

### Campos automáticos (y ocultos)

#### _object_location_

`Valor de ejemplo:/objects/id00001_1.jpg`

#### _image_small_	

`Valor de ejemplo:/objects/id00001_1.jpg`

#### _image_thumb_

`Valor de ejemplo:/objects/id00001_1.jpg`