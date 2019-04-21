El módulo permite programar notificaciones locales configurándolas con una fecha o a partir de un [ObjetoCalendarizado](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/calendario/ObjetoCalendarizado.html) (ver módulo [calendario](https://github.com/vjgonzalez/utilidades-dane/wiki/Calendario-(inc))).

La clase principal es [AdministradorNotificaciones](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/notificaciones/AdministradorNotificaciones.html).

# Ejemplo de uso
## Programar una notificación para dentro de 24 horas.
```java
notificacion = new Notificacion(this, "Título notif.", "Texto notif.", R.drawable.icono_notificacion, ActivityAEjecutar.class);
long fechaNotificacion = System.currentTimeMillis() + 86400000;
AdministradorNotificaciones administradorNotificaciones = new AdministradorNotificaciones();
administradorNotificaciones.agendarNotificacionConWakeUp(notificacion, fechaNotificacion, this);
```
## Programar una notificación en función a un ObjetoCalendarizado
```java
// objetoCalendarizado es un ObjetoCalendarizado ya existente
notificacion = new Notificacion(this, "Título notif.", "Texto notif.", R.drawable.icono_notificacion, EstaActivity.class);
AdministradorNotificaciones administradorNotificaciones = new AdministradorNotificaciones();
administradorNotificaciones.agendarNotificacionConWakeUp(notificacion, objetoCalendarizado, this);
```