
# Documentación de Python

## Introducción

Esta documentación tiene como objetivo proporcionar una guía básica sobre el lenguaje de programación Python. Aquí se cubrirán los conceptos fundamentales desde lo más básico hasta temas más avanzados.

## 1. Creación de funciones

Las funciones en Python se definen utilizando la palabra clave `def`. Aquí hay un ejemplo de cómo definir una función básica:

```python
def mi_funcion():
    # Código de la función aquí
    pass
```

## 2. Llamada de funciones

Una vez que una función está definida, se puede llamar simplemente escribiendo su nombre seguido de paréntesis:

```python
mi_funcion()
```

## 3. Tipos de datos

Python tiene varios tipos de datos incorporados, incluyendo:

- Enteros (int)
- Flotantes (float)
- Cadenas de caracteres (str)
- Listas (list)
- Tuplas (tuple)
- Diccionarios (dict)
- Booleanos (bool)

## 4. Entrada de datos

Para solicitar datos al usuario, se puede usar la función input(). Para convertir la entrada en un tipo específico de datos, se puede utilizar la función de conversión, como int() para enteros:

```python
nombre = input("Ingrese su nombre: ")
edad = int(input("Ingrese su edad: "))
```

## 5. Funciones de lista

Las listas en Python admiten varias funciones útiles, como len() para obtener la longitud de la lista y la indexación para acceder a elementos individuales:


```python
mi_lista = [1, 2, 3, 4, 5]
longitud = len(mi_lista)
primer_elemento = mi_lista[0]
```

## 6. Estructuras de control

Python tiene estructuras de control comunes como if, elif, y else para tomar decisiones, y for para iterar sobre secuencias:

```python
if condicion:
    # Código si la condición es verdadera
elif otra_condicion:
    # Código si la otra condición es verdadera
else:
    # Código si ninguna de las condiciones anteriores es verdadera

for elemento in lista:
    # Código que se repite para cada elemento en la lista

```

## 7. Impresión de datos

Python tiene diferentes formas de imprimir datos, incluyendo el método .format() y f-strings:

```python
dato = "mundo"
print("Hola {}".format(dato))
print(f"Hola {dato}")
```

## 8. Operadores lógicos

Python admite varios operadores lógicos, como and, or, e in, que se utilizan para combinar condiciones:

```python
if condicion1 and condicion2:
    # Código si ambas condiciones son verdaderas
if condicion1 or condicion2:
    # Codigo si una u otra condicion es verdadera
if condicion1 in lista1:
    # Codigo si un dato esta dentro de un conjunto de datos
```

## 9. Importación de bibliotecas

Para importar bibliotecas en Python, se usa la palabra clave import. Por ejemplo, para importar la biblioteca random:

```python
import random
```

## 10. Manejo de funciones de la biblioteca random

La biblioteca random proporciona funciones para generar números aleatorios. Por ejemplo, la función randint() devuelve un número entero aleatorio en un rango específico:


```python
import random
numero_aleatorio = random.randint(1, 10)
```

## 11. Manejo de pausas de tiempo

La biblioteca time proporciona funciones para trabajar con el tiempo. Por ejemplo, la función sleep() pausa la ejecución del programa durante un período de tiempo especificado en segundos:

```python
import time
time.sleep(2)  # Pausa la ejecución durante 2 segundos
```

## 12. Manejo de formato dentro de un bucle for

En algunos casos, puede ser útil iterar sobre una secuencia utilizando un bucle for, sin utilizar el valor del elemento en cada iteración. Para esto, se puede utilizar el guion bajo (_) como una convención:

```python
for _ in range(longitud):
    # Código que se repite 'longitud' veces
```

## 13. Manejo de errores

Para manejar errores en Python, se utiliza la estructura try y except:


```python
try:
    # Código que puede generar un error
except TipoDeError:
    # Código para manejar el error
```

## 14. Importar metodos o funciones de otros archivos .py

Para importar métodos o funciones específicas de otros archivos .py, puedes utilizar la palabra clave from seguida del nombre del archivo (sin la extensión .py) y luego import seguido del nombre de la función o método que deseas importar. Por ejemplo:

```python
from archivo import funcion
``` 

## 15. Tipo print usando 2f

Cuando usas el especificador de formato :.2f en una cadena de formato f con la función print, estás indicando que deseas que un número decimal se muestre con dos lugares decimales. Por ejemplo:

```python
numero = 123.456
print(f"El número es {numero:.2f}")
``` 

Esto imprimirá "El número es 123.46", ya que se redondea a dos decimales. El .2f se utiliza para especificar cuántos lugares decimales deseas mostrar.

## 16. Uso de un bucle while para mantener la ejecución del programa

En algunos casos, es útil utilizar un bucle while True para mantener la ejecución del programa hasta que el usuario decida salir. Esto se puede lograr mediante la verificación de una condición dentro del bucle y la interrupción del bucle cuando se cumple cierta condición, como la selección del usuario para salir del programa.

```python
while True:
    # Código que se ejecuta repetidamente
    opcion_salida = input("Si desea salir presion 1 o de lo contrario presione otro numero: ")
    if opcion_salida == '1':
        break
``` 

En este ejemplo, el bucle while True se ejecutará indefinidamente hasta que el usuario ingrese '1' para salir del programa. Una vez que se detecta esta entrada, el bucle se rompe utilizando la declaración break, lo que termina la ejecución del programa.

Agregar un bucle while True de esta manera puede ser útil para mantener la interactividad del programa y permitir al usuario tomar decisiones continuas durante la ejecución.

Con esta adición, cubres una técnica comúnmente utilizada para mantener la ejecución de un programa mientras se proporciona una opción para salir cuando el usuario lo desee.

## 17. Función sum

La función sum() en Python se utiliza para calcular la suma de elementos en una lista. Por ejemplo:

```python
numeros = [1, 2, 3, 4, 5]
suma = sum(numeros)
print(suma)  # Salida: 15
```

## 18. Convertir un entero ingresado en una lista de enteros

Para convertir un número entero ingresado por el usuario en una lista de enteros, puedes hacerlo de la siguiente manera:

```python
numero = [int(x) for x in str(int(input("Ingrese su numero: ")))]
```

## 19. Manejo del rango en el bucle for

El rango en un bucle for puede manejarse de la siguiente manera:

```python
for i in range(1, 100):
    # Código que se ejecuta para cada valor de i desde 1 hasta 99
```

## 20. Convertir una lista de enteros en un entero

Para convertir una lista de enteros en un solo entero, puedes usar la función join() junto con map() y str() para convertir los enteros en cadenas y luego unirlas. Por ejemplo:

```python
pares = [1, 2, 3, 4]
numero_entero = int(''.join(map(str, pares)))
print(numero_entero)  # Salida: 1234
```





