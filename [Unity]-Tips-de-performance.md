## Sprite Atlas

Cuando se trabajan con muchos sprites se recomienda generar Sprite Atlas, que es básicamente un sprite grande que contiene otros. Para crearlo primero se deben poner los sprites en un directorio, luego hacer botón derecho -> Create -> Sprite Atlas. Una vez creado, arrastramos nuestro directorio de sprites al campo "Objects for packing" del editor del atlas y ya está. Los sprites se siguen usando normalmente como si el atlas no existiera.

## Find, GetComponent, GetChild, etc

Estos métodos son costosos, por lo que conviene hacerlos una vez en el código y no repetirlos.

Ejemplo:
```
private EnemyController enemy;

private void Start()
{
   enemy = GameObject.Find("Enemy").GetComponent<EnemyController>();
}

private void Update()
{
   enemy.sendTransform(transform.position)
}
```

## Mesh Colliders

Evitar a toda cosa los Mesh Colliders en GameObjects que tengan animaciones, física o que se muevan de alguna forma.

## Texturas en memoria

Ser cuidadosos cuando se generan texturas por código ya que pueden generar memory leaks, en general las variables de tipo Texture o Texture2D no contienen la información en sí de la textura, sino que apuntan a un asset, entonces cuando esa variable muera, el Garbage Collector se va a llevar esa referencia pero no la información de la textura, generando un Memory Leak. Para evitar esto debemos destruir explicitamente la información de la textura.

Ejemplo:
```
Destroy(www.texture);
```