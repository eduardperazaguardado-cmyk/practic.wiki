etiqueta = input("Ingrese la etiqueta de rastreo. Ejemplo:2025-Deportes-SV: ")

if etiqueta == "" or etiqueta is None:
    print("Error: la etiqueta está vacía.")
else:

    primer_guion = etiqueta.find("-")
    ultimo_guion = etiqueta.rfind("-")

    categoria = etiqueta[primer_guion + 1 : ultimo_guion]

    print("Categoría:", categoria)

    print("Ruta Local" if etiqueta.endswith("SV") else "Ruta Internacional")


El código sirve para analizar etiquetas de rastreo que se le piden al usuario, separando la información con guiones -.
-INPUT: Pide la etiqueta al usuario
-.FIND("-"): Encuentra el primer guion
-.RFIND("-"): Encuentra el ultimo guion
-texto[inicio:fin]: extrae la categoria de los guiones (Slicing)
- .endswith("SV"): verifica si la etiqueta termina en “SV” para saber si la ruta es local o internacional.
- if/else: lo ejecuta según la información encontrada.
