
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

## 21. Uso del operador de módulo (%) y (//) 

El operador de módulo (%) en Python se utiliza para obtener el residuo de una división entre dos números. Por ejemplo:

```python
residuo = 10 % 3
print(residuo)  # Salida: 1
```

Por otro lado, el operador (//) en Python se utiliza para obtener el cociente entero de una división, es decir, la parte entera del resultado de la división. Por ejemplo:


```python
cociente = 10 // 3
print(cociente)  # Salida: 3
```

El operador de módulo es útil para verificar si un número es divisible por otro y para realizar operaciones relacionadas con ciclos.

## 22. Ingresar una lista de strings

Para ingresar una lista de strings en Python, puedes utilizar la función input() junto con el método split(). Por ejemplo:

```python
lista = input("Ingrese su lista de datos separados por espacios: ").split()
```

## 23. Conversión de formatos de strings

Python proporciona métodos para convertir el formato de strings. Puedes convertir un string a minúsculas, mayúsculas o capitalizado (inicial en mayúscula) utilizando los métodos lower(), upper() y title(), respectivamente. Por ejemplo:

```python
nombre_completo = "juan perez"
print(nombre_completo.lower())  # Salida: juan perez
print(nombre_completo.upper())  # Salida: JUAN PEREZ
print(nombre_completo.title())  # Salida: Juan Perez
```

Estos métodos son útiles para normalizar el formato de los strings según sea necesario en tu programa.

## 24. Obtener la longitud de un string ingresado

Puedes obtener la longitud de un string ingresado utilizando la función len() directamente sobre la entrada del usuario. Por ejemplo:

```python
nombre = input("Ingrese su nombre: ")
longitud = len(nombre)
print(longitud)
```

Esto imprimirá la cantidad de caracteres en el string ingresado por el usuario.

## 25. Invertir un string

Para invertir un string en Python, puedes utilizar la técnica de slicing. Por ejemplo:


```python
mi_string = "Hola mundo"
mi_string_invertido = mi_string[::-1]
print("String invertido:", mi_string_invertido)
```

## 26. Insertar un elemento en una posición específica de una lista

Puedes insertar un elemento en una posición específica de una lista utilizando el método insert(). Por ejemplo:

```python
mi_lista = [1, 2, 3, 4, 5]

# Insertar el número 10 en la posición 2
mi_lista.insert(2, 10)

print(mi_lista)  # Salida: [1, 2, 10, 3, 4, 5]
```
Esto insertará el número 10 en la posición 2 de la lista.

## 27. Dividir cadenas en base a caracteres

Para dividir una cadena en Python en base a ciertos caracteres, puedes utilizar el método split(). Por ejemplo, para dividir una fecha en día, mes y año:

```python
fecha_str = input("Ingrese su fecha de nacimiento (dd/mm/aaaa): ")
dia, mes, año = map(int, fecha_str.split('/'))
```

Esto dividirá la cadena de fecha ingresada por el usuario en sus componentes individuales (día, mes y año), asumiendo que la fecha está separada por "/".

## 28. Uso de formato específico en el print formato {variable:02d}

Al usar {variable:02d} en una cadena de formato f con la función print en Python, estás especificando que deseas que un número entero se muestre con al menos dos dígitos, agregando ceros a la izquierda si es necesario. Por ejemplo:

```python
dia = 5
mes = 7
año = 2024
print(f"Su fecha de nacimiento es {dia:02d}/{mes:02d}/{año}")
```

Esto imprimirá "Su fecha de nacimiento es 05/07/2024", con los números de día y mes mostrados con dos dígitos cada uno.

## 29. Uso de enumerate en un bucle for

La función enumerate() en Python se utiliza para agregar un contador a un iterable y devolverlo como un objeto enumerado. Es útil para obtener tanto el índice como el valor de los elementos en un bucle for. Por ejemplo:


```python
productos = ["manzana", "banana", "naranja"]
for index, producto in enumerate(productos, start=1):
    print(f"Producto {index}: {producto}")
```

Esto imprimirá cada producto junto con su índice, comenzando desde 1.

## 30. Uso del método strip()

El método strip() en Python se utiliza para eliminar caracteres especificados (por defecto, espacios en blanco) del principio y el final de un string. Por ejemplo:

```python
texto = "   Hola mundo   "
texto_limpio = texto.strip()
print(texto_limpio)  # Salida: "Hola mundo"
```

## 31. Copia superficial (shallow copy) de la lista

Una copia superficial de una lista en Python se realiza utilizando la sintaxis de segmentación. Esto crea una nueva lista que contiene los mismos elementos que la lista original. Es importante tener en cuenta que, aunque la lista resultante es nueva, los elementos dentro de ella son los mismos objetos que los de la lista original. Por lo tanto, si modificas uno de los elementos en la copia superficial, también se verá afectado en la lista original.

```python
lista_original = [1, 2, 3, 4, 5]
copia_superficial = lista_original[:]
```

En este ejemplo, copia_superficial contendrá los mismos elementos que lista_original, pero cualquier modificación realizada en copia_superficial no afectará a lista_original.

## 32. Uso de booleanos en Python

Los booleanos en Python son un tipo de dato que puede tener uno de dos valores: True o False. Estos valores se utilizan para representar el estado de verdad de una expresión o condición.

Por ejemplo, puedes usar un booleano para verificar si una cadena es un palíndromo:

```python
cadena = "anita lava la tina"
es_palindromo = (cadena == cadena[::-1])
print(es_palindromo)  # Salida: True
```

Aquí, es_palindromo será True si la cadena es un palíndromo, de lo contrario será False.

## 33. Ordenar una lista en Python

Para ordenar una lista en Python, puedes utilizar el método sort(). Por defecto, este método ordenará la lista en orden ascendente. Si deseas ordenar en orden descendente, puedes pasar el argumento reverse=True al método sort().

```python
precios = [50, 75, 46, 22, 80, 65, 8]

# Ordenar la lista en orden ascendente
precios.sort()
print(precios)  # Salida: [8, 22, 46, 50, 65, 75, 80]

# Ordenar la lista en orden descendente
precios.sort(reverse=True)
print(precios)  # Salida: [80, 75, 65, 50, 46, 22, 8]
```

En este ejemplo, precios se ordena en orden ascendente y descendente respectivamente.

## 34. Manejo de más de una lista en una variable

Para manejar más de una lista en una variable en Python, puedes utilizar estructuras de datos como tuplas. Las tuplas son secuencias inmutables de elementos.

```python
a = ((1, 2, 3),
     (4, 5, 6))
```

En este ejemplo, a es una tupla que contiene dos tuplas internas. Cada una de estas tuplas internas puede contener cualquier cantidad de elementos. Las tuplas son útiles cuando necesitas agrupar datos que no deberían cambiar.

## 35. Crear un diccionario en Python

Puedes crear un diccionario en Python utilizando llaves {} y separando cada par clave-valor con dos puntos :. Por ejemplo:

```python
mi_diccionario = {"nombre": "Juan", "edad": 25, "ciudad": "Madrid"}
```

## 36. Acceder a elementos del diccionario en Python

Puedes acceder a los valores del diccionario utilizando la clave correspondiente dentro de corchetes []. Por ejemplo:

```python
print(mi_diccionario["nombre"])  # Imprimirá "Juan"
```

## 37. Agregar elementos al diccionario en Python

Puedes agregar nuevos pares clave-valor al diccionario simplemente asignando un valor a una nueva clave. Por ejemplo:


```python
mi_diccionario["profesión"] = "Ingeniero"
```

## 38. Modificar valores en el diccionario en Python

Si deseas cambiar el valor asociado a una clave específica, simplemente asigna un nuevo valor a esa clave. Por ejemplo:

```python
mi_diccionario["edad"] = 26
```

## 39. Eliminar elementos del diccionario en Python

Puedes eliminar un par clave-valor utilizando la palabra clave del. Por ejemplo:

```python
del mi_diccionario["ciudad"]
```

## 40. Verificar si una clave existe en el diccionario en Python

Puedes utilizar el operador in para verificar si una clave existe en el diccionario. Por ejemplo:

```python
if "nombre" in mi_diccionario:
    print("La clave 'nombre' existe en el diccionario.")
```

## 41. Convertir la primera letra de una cadena en mayúscula en Python

Para convertir la primera letra de una cadena en mayúscula en Python, puedes usar el método capitalize(). Por ejemplo:

```python
pedido = input("Ingrese la fruta que desea comprar: ").capitalize()
```

## 42. Iterar sobre un diccionario en Python

Puedes usar un bucle for para iterar sobre un diccionario en Python. Puedes utilizar el método items() para iterar sobre los pares clave-valor. Por ejemplo:

```python
asignaturas = {"Matemáticas": 5, "Física": 4, "Química": 4}

for materia, credito in asignaturas.items():
    print(f"La asignatura {materia} tiene {credito} créditos.")
```

## 43. Uso de caracteres especiales en Python para formato de salida

Puedes utilizar caracteres especiales como \n para nueva línea y \t para tabulación al hacer print() en Python. Por ejemplo:


```python
print("Esta es una línea.\nEsta es otra línea.")
print("Primera columna\tSegunda columna")
```

## 44. Uso de items()

El método items() en Python se utiliza para obtener una vista de los pares clave-valor de un diccionario. Cada par clave-valor se devuelve como una tupla en una lista. Por ejemplo:

```python
mi_diccionario = {"nombre": "Juan", "edad": 25, "ciudad": "Madrid"}
print(mi_diccionario.items())
```

Esto producirá:

```python
dict_items([('nombre', 'Juan'), ('edad', 25), ('ciudad', 'Madrid')])
```
Cada elemento en la lista devuelta por items() es una tupla que contiene una clave y su valor correspondiente del diccionario. Este método es útil cuando necesitas iterar sobre todos los elementos de un diccionario y trabajar con ambos, las claves y los valores.