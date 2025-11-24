### Índice y algoritmo de los ejercicios

A continuacion se va a presentar el indice de los ejercicicos realizados en la lección con sus respectivos algoritmos.

---

### Ejercicios de números (`carpeta1/numeros`)

| Nº | EJERCICIO | TAG FINAL 
|----|-----------|----------
| 1  | EJERCICIO1| `v1.0-ejer1-suma`
| 2  | EJERCICIO2| `v2.0-ejer2-resta`

## Algoritmo ejercicio 1: SUMA DE VARIABLES

**Descripción del problema:**
Mostrar el resultado de dos numeros enteros pedidos por teclado  

**Algoritmo:**

> 1. Pedir valores
> 2. Guardarlos en variables
> 3. Sumar variables

**Código:**

```python
variable1 = int(input("Dame un número"))
variable2 = int(input("Dame otro número"))

suma = variable1 + variable2

print(f"El resultado de {variable1} + {variable2} es {suma}")