## Miembros
Usar **Pascal Case** métodos tanto públicos como privados y **Camel Case** para campos.

Ejemplo:
```
public Vector3 initialPosition;

private void InitializePlayerPosition() 
{
  ...
}
```

## Modificadores de accesibilidad

Especificar explicitamente los modificadores de accesibilidad por estas razones:
1. El default puede no ser siempre `private`
2. Expresamos nuestra intención de hacer privada una variable o un método
3. Legibilidad

## Parámetros y variables
Los parámetros y variables de un método se escriben en Camel Case por lineamientos de .NET

Ejemplo:

```
public void SpecialAttack(float chargedEnergy) 
{
  float totalDamage;
  ...
} 
```

## Llaves

Para las llaves usamos Allman Style, es decir, las llaves en una línea aparte

Ejemplo:
```
public void Attack() 
{
  while (...) 
  {
    if (...) 
    {
      ...
    }
    else 
    {
      ...
    }
  }
}
```

## Usar nombres descriptivos

Mal:
```
public int p;
public Vector3 v;

public void DoIt() 
{
  ...
}
```
Mejor:
```
public int enemiesCount;
public Vector3 spawnPosition;

public void SpawnPlayer() 
{
  ...
}
```
