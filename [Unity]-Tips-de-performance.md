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

Evitar a toda cosa los Mesh Colliders en GameObjects que tengan animaciones o física.