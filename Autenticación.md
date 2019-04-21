# Información general
El módulo autenticación permite limitar la ejecución de determinados métodos a usuarios administradores mediante un PIN.

La clase principal es [Autenticacion](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/autenticacion/Autenticacion.html)

## Código mágico
Ante la necesidad de contar con un modo de acceder al modo administrador si se olvida el código se implementó un código mágico que siempre es válido.
* El código mágico es `3263` ("DANE" en teclado telefónico).

# Ejemplo de uso
## Iniciar sesión administrador
```java
Autenticacion.instancia().autenticar(getFragmentManager());
```
Solicita ingresar PIN y, de hacerlo correctamente, la sesión pasa a estar en modo administrador y todos los métodos protegidos pueden ejecutarse.
## Finalizar sesión administrador
```java
Autenticacion.instancia().setEsAdmin(false);
```
## Definir / ejecutar un método protegido
Los métodos protegidos se definen mediante la clase [ComandoAdministrador](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/autenticacion/ComandoAdministrador.html). Si se está en modo admistrador, se ejecuta directamente. Caso contrario, se solicita el PIN en el momento y se ejecuta si se ingresa correctamente.
_Opcional:_ Se puede definir un método a ejecutar si no esá logueado como administrador e ingresa PIN incorrecto.
```java
ComandoAdministrador ejecutarSiEsAdmin = new ComandoAdministrador() {
    @Override
    public void ejecutar() {
        Log.d("DANE", "Esto se ejecuta si ingresa PIN correcto o ya está logueado como administrador.");
    }
};

// Opción 1: Definir sólo método si es admin
Autenticacion.instancia().autenticarYEjecutar(ejecutarSiAdmin, getFragmentManager());

// Opción 2: Definir método adicional si no es admin y no ingresa PIN correcto
ComandoAdministrador ejecutarSiNoEsAdmin = new ComandoAdministrador() {
    @Override
    public void ejecutar() {
        Log.d("DANE", "Esto se ejecuta si no esá logueado como administrador e ingresa PIN incorrecto.");
    }
};
Autenticacion.instancia().autenticarYEjecutar(ejecutarSiAdmin, ejecutarSiNoEsAdmin , getFragmentManager());
```
## Solicitar cambio de PIN al usuario
```java
Autenticacion.instancia().solicitarNuevoCodigoAdmin(getFragmentManager());
```
## Determinar si se está logueado como admin actualmente (no solicita ingresar PIN en caso de no serlo).
```java
if (Autenticacion.instancia().esAdmin()) {
    Log.d("DANE", "Es admin.");
} else {
    Log.d("DANE", "No es admin.");
}
```