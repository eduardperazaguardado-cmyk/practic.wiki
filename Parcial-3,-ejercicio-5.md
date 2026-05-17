nombre_completo = input("Ingresa tu nombre y apellido: ")

lista_nombres = nombre_completo.split()

lista_invertida = lista_nombres[::-1]

for palabra in lista_invertida:

    for letra in palabra:
        print(letra, end=".")

    print()


Este código sirve para invertir el orden del nombre y apellido, y mostrar cada letra separada por puntos.

-input(): pide el nombre completo al usuario.

-.split(): convierte el texto en una lista separando las palabras.

-[::-1]: invierte el orden de la lista para que el apellido aparezca primero.

-for palabra in lista_invertida: recorre cada palabra de la lista invertida.

-for letra in palabra: recorre letra por letra.

-print(letra, end="."): imprime cada letra seguida de un punto sin saltar de línea.

-print(): hace un salto de línea entre apellido y nombre.