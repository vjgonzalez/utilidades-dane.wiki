# Información general
El módulo cámara e imágenes permite tomar fotos y seleccionar imágenes de la galería para utilizar en la aplicación, incluyendo la opción de _cropear_ la imagen original.

Las clases principales son [TomarFotoActivity](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/imagenes/TomarFotoActivity.html) y [SeleccionarFotoActivity](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/imagenes/SeleccionarFotoActivity.html).

Este módulo usa [Picasso v2.5.2](http://square.github.io/picasso/) y [Android Image Cropper v2.3](https://github.com/ArthurHub/Android-Image-Cropper).

# Ejemplo de uso
## Tomar foto
```java
Intent i = new Intent(this, TomarFotoActivity.class);
i.putExtra(AdministrarFotosActivity.PARAMETRO_INTENT_SUBCARPETA, "ImagenesTomadas");
startActivityForResult(i, 0);

//...

public void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (resultCode == RESULT_OK && data != null) {
        Uri imagenUri = Uri.parse(data.getExtras().getString(AdministrarFotosActivity.PARAMETRO_INTENT_URI_RESULTADO));
        Picasso.with(this).load(contentUri).fit().centerCrop().into(imageViewDestino);
    }
}
```
## Seleccionar imagen de galería
```java
Intent i = new Intent(this, SeleccionarFotoActivity.class);
i.putExtra(AdministrarFotosActivity.PARAMETRO_INTENT_SUBCARPETA, "ImagenesGaleria");
startActivityForResult(i, 0);

//...

public void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (resultCode == RESULT_OK && data != null) {
        Uri imagenUri = Uri.parse(data.getExtras().getString(AdministrarFotosActivity.PARAMETRO_INTENT_URI_RESULTADO));
        Picasso.with(this).load(contentUri).fit().centerCrop().into(imageViewDestino);
    }
}
```
# FileAndImageUtils
La clase [FileAndImageUtils](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/utils/FileAndImageUtils.html) implementa métodos necesarios para este módulo que también pueden ser de utilidad de manera individual para la aplicación.<br/>
Algunas de las funcionalidades son:
* Copiar el contenido de un archivo a otro
* Crear un archivo de imagen con el contenido de un Bitmap
* Eliminar archivos
