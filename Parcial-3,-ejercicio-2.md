from decimal import Decimal

total = Decimal("0")

while True:
    try:

        entrada = input("Ingrese el precio del producto (0 para salir): ")
        precio = Decimal(entrada)

        if precio == 0:
            break

        total += precio

    except ValueError:
        print("Error: debe ingresar un número válido.")

    except:
        print("Error: entrada inválida.")


print(f"El total acumulado es: ${total}")


Este código sirve para llevar un acumulado de precios de productos hasta que el usuario escriba 0 y ahi cerrar la consola.

-Decimal: Para trabajar con decimales ya que se trata de dinero.

-while True: Bucle que cierra cuando el usuario decida salir.

-input(): pide el precio del producto.

-if precio == 0: detiene el programa cuando se ingresa 0.

-total += precio:  suma cada precio al total acumulado.

-try y except: para cuando el usuario escribe algo inválido.