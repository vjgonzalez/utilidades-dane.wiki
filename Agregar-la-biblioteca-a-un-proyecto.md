Instrucciones basadas en la [documentación de Android](https://developer.android.com/studio/projects/android-library#AddDependency).

***

1. Compilar o descargar la biblioteca `utilidadesdane.aar`.

2. Agregar utilidadesdane.aar al proyecto. Usando Android Studio:
   1. Ir a `File -> New -> New Module...`
   2. Seleccionar `Import .JAR/.AAR Package -> Next`
   3. Ingresar la ubicación de `utilidadesdane.aar` y luego hacer clic en `Finish`.

3. Verificar que la biblioteca se agregue a la primera línea del archivo `settings.gradle`. Por ejemplo, en un proyecto cuyo módulo principal es `app`, el archivo `settings.gradle` quedaría:
```gradle
`include ':app', ':utilidadesdane'`
```

4. Agregar la línea que incluye la biblioteca al bloque `dependencies` en el archivo `build.gradle` del módulo de la app principal:
```gradle
dependencies {
    //...
    compile project(":utilidadesdane")
    //...
}
```

5. Agregar las siguientes dependencias requeridas por los distintos módulos de la biblioteca:
```gradle
dependencies {
    //...
    compile 'com.github.satyan:sugar:1.5'
    compile 'com.theartofdev.edmodo:android-image-cropper:2.3.+'
    compile 'com.android.support:appcompat-v7:28.0.0'
    compile 'com.android.support:design:28.0.0'
    compile 'com.android.support.constraint:constraint-layout:1.1.3'
    //...
}
```

6. Hacer que la clase principal de la aplicación extienda DaneApplication. Ejemplo:

   * En AndroidManifest.xml:
```xml
    <application
        android:name="app.MiAplicacionParaDANE">
```
   * En app/MiAplicacionParaDANE.java:
```java
package app;
public class MiAplicacionParaDANE extends DaneApplication {

    @Override
    public void onCreate() {
        super.onCreate();
        //...
    }
    //...
}
```

7. Si se usa el módulo de persistencia, deshabilitar Instant Run en el IDE al correr la app por primera vez. Más detalles [acá](./Persistencia#problemas-conocidos).