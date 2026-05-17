temperaturas = []
for i in range(5):
    temp = int(input(f"Ingrese la temperatura #{i + 1}: "))
    temperaturas.append(temp)

for temp in temperaturas:
    match temp:
        case 0:
            print("Alerta: Punto de Congelación")

        case 100:
            print("Alerta: Punto de Ebullición")

        case _:
            print("Estado: Estable" if 10 <= temp <= 30 else "Estado: Crítico")




Este código sirve para analizar temperaturas y clasificar su estado según el valor ingresado.


- temperaturas = []: crea una lista para guardar las temperaturas.

- for i in range(5): pide las 5 temperaturas al usuario.

- .append(temp): agrega las temperaturas a la lista.

- for temp in temperaturas: recorre todas las temperaturas guardadas.

- match temp: compara el valor de la temperatura con los distintos casos dados.

- case 0: detecta el punto de congelación.

- case 100: detecta el punto de ebullición.

- case _: se ejecuta para cualquier otro valor.

- "Estable" if 10 <= temp <= 30 else "Crítico": usa un operador ternario para decidir el estado.