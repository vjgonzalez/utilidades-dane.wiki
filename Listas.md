# Información general
El módulo listas permite categorizar y etiquetar objetos, depende en gran parte del módulo persistencia.

Las clases principales son [ItemLista](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/listas/ItemLista.html) y [ListaUtils](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/listas/ListaUtils.html).

# ItemLista, categorías y etiquetas
## ItemLista
Es la clase base de los objetos a ser clasificados, y extiende a su vez de [ObjetoPersistente](https://vjgonzalez.github.io/utilidades-dane/apidocs/index.html?ar/uba/fi/utilidadesdane/persistencia/ObjetoPersistente.html).<br/>
Basta con hacer que una clase extienda `ItemLista `para que cuente con las funcionalidades del presente módulo.
## Categorías
Las categorías permiten clasificar objetos ItemLista siguiendo las reglas a continuación:
* Un ItemLista puede pertenecer sólo a una categoría (o a ninguna).
* Las categorías pueden estar agrupadas de manera jerárquica: una categoría puede tener sólo una categoría padre (o ninguna).
* Las categorías se identifican por su nombre y su categoría padre.
Por ejemplo, pueden existir las categorías <Prenda>, <Parte superior>, <Parte inferior>, <Remera>, <Pantalón> con la siguiente jerarquía:
```
<Ropa>
   ├── <Parte superior>
   │         └── <Remera>
   └── <Parte inferior>
            └── <Pantalón>
```
La implementación de esta funcionalidad permite obtener todos los elementos en una determinada categoría, opcionalmente incluyendo los elementos de sus subcategorías.
## Etiquetas
Las etiquetas permiten clasificar objetos ItemLista siguiendo las reglas a continuación:
* Un ItemLista puede tener múltiples etiquetas
* Las etiquetas se identifican mediante su nombre y no tienen estructura jerárquica
Por ejemplo, pueden existir las etiquetas [Formal], [Informal], [Frío], [Calor] y usarse para clasificar distintas prendas, independientemente de su categoría.<br/>
La implementación de esta funcionalidad permite buscar elementos por una o más etiquetas (eligiendo si se busca que cumplan todas las etiquetas deseadas o aunque sea una).

# Ejemplo de uso
## Definir la clase a listar
```java
public class Prenda extends ItemLista {

    public String nombre;

    public Prenda() {
        super();
    }

    public Prenda(String nombre)
    {
        super();
        this.nombre = nombre;
        save();
    }
}

```
## Crear categorías
Para crear la jerarquía de categorías definida anteriormente:
```java
Categoria catRopa = Categoria.obtenerOCrear("Ropa", null);
Categoria catSuperior = Categoria.obtenerOCrear("Parte superior", catRopa);
Categoria catInferior = Categoria.obtenerOCrear("Parte inferior", catRopa);
Categoria catRemera = Categoria.obtenerOCrear("Remera", catSuperior);
Categoria catPantalon = Categoria.obtenerOCrear("Pantalón", catInferior);
```
## Crear etiquetas
Para crear las etiquetas listadas anteriormente:
```java
Etiqueta.obtenerOCrear("Formal");
Etiqueta.obtenerOCrear("Informal");
Etiqueta.obtenerOCrear("Frío");
Etiqueta.obtenerOCrear("Calor");
```
Este paso es opcional, también pueden crearse al momento de asignarse.
## Clasificar prendas
```java
Prenda remeraRoja = new Prenda("Remera roja");
remeraRoja.setCategoria(catRemera );
remeraRoja.agregarEtiqueta("Informal");
remeraRoja.agregarEtiqueta("Calor");

Prenda remeraFormal = new Prenda("Remera fomal");
remeraRoja.setCategoria(catRemera);
remeraRoja.agregarEtiqueta("Formal");
remeraRoja.agregarEtiqueta("Calor");

Prenda pantalonVestir = new Prenda("Pantalón de vestir");
remeraRoja.setCategoria(catPantalon);
remeraRoja.agregarEtiqueta("Formal");
remeraRoja.agregarEtiqueta("Frío");
```
## Obtener prendas
```java
// Buscar por categoría - Remeras
List<Prenda> remeras = ListaUtils.listarPorCategoria(Prenda.class, catRemera);

// Buscar por etiqueta - Formal y Frío
List<Prenda> formalesYFrios = ListaUtils.listarPorEtiquetas(Prenda.class, new Etiqueta[]{Etiqueta.obtener("Formal"), Etiqueta.obtener("Frío")}, true); // Devuelve pantalonVestir 

// Buscar por etiqueta - Formal o Frío
List<Prenda> formalesOFrios = ListaUtils.listarPorEtiquetas(Prenda.class, new Etiqueta[]{Etiqueta.obtener("Formal"), Etiqueta.obtener("Frío")}, false); // Devuelve remeraRoja y pantalonVestir 
```