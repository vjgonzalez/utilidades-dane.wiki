# Información general
El módulo calendario permite visualizar un calendario mensual, guardar objetos asociados a una fecha determinada y mostrar información al seleccionar una fecha.

Las clases principales son [CalendarioView](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/calendario/CalendarioView.html) y [ObjetoCalendarizado](https://vjgonzalez.github.io/utilidades-dane/apidocs/ar/uba/fi/utilidadesdane/calendario/ObjetoCalendarizado.html)

# ObjetoCalendarizado
La clase [ObjetoCalendarizado](https://vjgonzalez.github.io/utilidades-dane/apidocs/ar/uba/fi/utilidadesdane/calendario/ObjetoCalendarizado.html) representa un objeto persistente que almacena fecha, hora e información sobre la notificación asociada. Se puede heredar de esta clase para guardar más información, por ejemplo el nombre de un evento, una imagen, etc.

# Vista de calendario en la UI
La clase  es la vista del calendario. Para utilizarla se debe agregar al layout como cualquier otro elemento de la UI.[CalendarioView](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/calendario/CalendarioView.html)

```xml
    <ar.uba.fi.utilidadesdane.calendario.CalendarioView
        android:id="@+id/calendario_view"
        android:tag="calendarioView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
    </ar.uba.fi.utilidadesdane.calendario.CalendarioView>
```

Dado que el calendario se utiliza para mostrar información asociada a una fecha, se debe indicar cuál es la clase que contiene esa información (la cual debe heredar de [ObjetoCalendarizado](https://vjgonzalez.github.io/utilidades-dane/apidocs/ar/uba/fi/utilidadesdane/calendario/ObjetoCalendarizado.html)) a través del método [setClaseObjetoCalendarizado](https://vjgonzalez.github.io/utilidades-dane/apidocs/ar/uba/fi/utilidadesdane/calendario/CalendarioView.html#setClaseObjetoCalendarizado-java.lang.Class-)
De manera opcional, se puede indicar la acción a ejecutar al seleccionar una fecha a través del método [setOnSeleccionFechaListener](https://vjgonzalez.github.io/utilidades-dane/apidocs/ar/uba/fi/utilidadesdane/calendario/CalendarioView.html#setOnSeleccionFechaListener-ar.uba.fi.utilidadesdane.calendario.CalendarioView.OnSeleccionFechaListener-)

## Ejemplo de uso

```java
public class CalendarioEventosActivity extends Activity implements CalendarioView.OnSeleccionFechaListener {

        CalendarioView calendarioView = findViewById(R.id.calendario_view);
        calendarioView.setClaseObjetoCalendarizado(EventoCalendarizado.class);
        calendarioView.setOnSeleccionFechaListener(this);

   @Override
    public void onSeleccionFechaListener(List<ObjetoCalendarizado> eventos, Date fechaSeleccionada) {
        // Acción personalizada
    }

```

## Layout

Con la configuración por defecto, el calendario se ve de la siguiente manera:

[[https://github.com/vjgonzalez/utilidades-dane/blob/master/source/utilidadesdane/wiki-resources/CalendarioView.png|alt=calendarioview]]

Los colores se pueden modificar a través de diferentes métodos que proporciona la clase [CalendarioView](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/calendario/CalendarioView.html)