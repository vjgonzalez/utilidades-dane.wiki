# Información general

El módulo audio permite musicalizar la aplicación.

Las clases principales son [MusicaFondo](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/audio/MusicaFondo.html) y [BotonConSonido](https://vjgonzalez.github.io/utilidades-dane/apidocs/ar/uba/fi/utilidadesdane/audio/BotonConSonido.html).

## Botón con sonido

Permite añadir un sonido cada vez que un botón es seleccionado.

### Ejemplo de uso

En el layout:

```xml
    <ar.uba.fi.utilidadesdane.audio.BotonConSonido
        android:id="@+id/botonConSonido"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Botón con sonido" />
```

En la actividad (considerando que en el directorio ```raw``` se tiene un archivo de audio llamado sonido_boton)

```java
    BotonConSonido boton = findViewById(R.id.botonConSonido);
    boton.setResource(R.raw.sonido_boton);
```

## Musica de fondo

[MusicaFondo](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/audio/MusicaFondo.html) es una clase estática que permite tener música de fondo en una Activity o mantenerse durante diferentes pantallas, así como también cambiar a diferentes músicas en cada pantalla.

Como primer paso al inicializar la aplicación se deben indicar los recursos de música que se utilizarán, a través del método [setMusicas](https://vjgonzalez.github.io/utilidades-dane/apidocs/ar/uba/fi/utilidadesdane/audio/MusicaFondo.html#setMusicas-int:A-)

```java
    int[] musicas = {R.raw.cancion0, R.raw.cancion1, R.raw.cancion2};
    MusicaFondo.setMusicas(musicas);
```

Para iniciar la reproducción con un recurso en particular, se utiliza el método [start](https://vjgonzalez.github.io/utilidades-dane/apidocs/ar/uba/fi/utilidadesdane/audio/MusicaFondo.html#start-android.content.Context-int-boolean-) indicando el índice del mismo en el array seteado y si se desea reproducir en loop:

```java
    MusicaFondo.start(this, 2, true);
```

También es posible pausar, reanudar y silenciar la música.
