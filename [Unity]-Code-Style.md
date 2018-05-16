## Miembros
Usar **Pascal Case** para campos y métodos tanto públicos como privados

Ejemplo:
```
public Vector3 InitialPosition;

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
public int EnemiesCount;
public Vector3 SpawnPosition;

public void SpawnPlayer() 
{
  ...
}
```
