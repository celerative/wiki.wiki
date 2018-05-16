## Una clase por archivo

Por cuestiones de legibilidad

## Código auto-explicativo

* Evitar que sea necesario el uso de comentarios para explicar el "qué o el cómo" del código.
* Evitar métodos que hagan demasiadas cosas, en estos casos modularizar.
* Evitar números mágicos, usar variables, campos o parámetros.

Mal:
```
public void SpawnPlayer() 
{
  // First we calculate the player's health
  ...

  // Then we place the player in the correct spawn point
  ...
  
  // Initialize weapons
  ...
}
```

Mejor:
```
public void SpawnPlayer() 
{
  CalculateHealth();
  PlacePlayer();
  InitializeWeapons();
}

private void CalculateHealth() 
{
  ...
}

private void PlacePlayer() 
{
  ...
}

private void InitializeWeapons() 
{
  ...
}
```

## Arquitectura de directorios (Proyectos chicos-medianos)

* Animations > Animation Clips y Animator Controllers
* ExternalAssets > Assets y librerías externas
* Materials
* Models > Modelos 3D
* Prefabs
* Scenes
* Scripts
* Textures

