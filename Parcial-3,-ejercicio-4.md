for numero in range(1, 51):

    if numero % 3 == 0:
        continue

    if numero == 42:
        print("Brecha de seguridad detectada.")
        break

    print(f"Procesando registro ID: {numero}")


Este código simula una auditoría de registros del 1 al 50 siguiendo algunos lineamientos.

-for numero in range(1, 51): recorre los números del 1 al 50.

-if numero % 3 == 0: verifica si el número es múltiplo de 3.

-continue: salta esos registros y no los procesa.

-if numero == 42: detecta una amenaza de seguridad (numero invalido).

-break: detiene completamente el ciclo al encontrar el 42.

-print(): muestra los registros que sí fueron procesados.
