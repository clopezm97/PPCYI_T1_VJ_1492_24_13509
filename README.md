# PPCYI_T1_VJ_1492_24_13509
PROYECTO _1_VUELOS

DIAGRAMA DE CLASES <img width="1454" height="1024" alt="DIAGRAMA DE CLASES" src="https://github.com/user-attachments/assets/667be4fa-449a-4885-aab2-7cc5f6e40a40" />

LINK VIDEO YOUTUBE: https://www.youtube.com/watch?v=s4gWtoNRJKY


import xml.etree.ElementTree as ET


# CLASE VUELOS
class Vuelo:
    def __init__(self, codigo, origen, destino, duracion, aerolinea):
        # Atributos del vuelo (Corregido con doble guion bajo __init__)
        self.codigo = codigo
        self.origen = origen
        self.destino = destino
        self.duracion = duracion
        self.aerolinea = aerolinea

    def mostrar_info(self):
        print(f"\n--- INFORMACIÓN DEL VUELO: {self.codigo} ---")
        print(f"Origen:    {self.origen}")
        print(f"Destino:   {self.destino}")
        print(f"Duración:  {self.duracion} horas")
        print(f"Aerolínea: {self.aerolinea}")


# LISTAS
lista_vuelos = []


# FUNCIÓN PARA CARGAR ARCHIVO XML
def cargar_archivo():
    ruta = input("Ingrese el nombre o ruta del archivo: ")
    try:
        tree = ET.parse(ruta)
        root = tree.getroot()
        contador = 0

        for vuelo_xml in root.findall("vuelo"):
            # Extraemos y limpiamos los datos
            codigo = vuelo_xml.find("codigo").text.strip()
            origen = vuelo_xml.find("origen").text.strip()
            destino = vuelo_xml.find("destino").text.strip()
            duracion = int(vuelo_xml.find("duracion").text)
            aerolinea = vuelo_xml.find("aerolinea").text.strip()

            # Validación de duplicados
            if any(v.codigo == codigo for v in lista_vuelos):
                print(f"![!] El código {codigo} ya existe. Saltando...")
            else:
                nuevo_vuelo = Vuelo(codigo, origen, destino, duracion, aerolinea)
                lista_vuelos.append(nuevo_vuelo)
                contador += 1

        print(f"\n[OK] Se cargaron {contador} vuelos exitosamente.")

    except FileNotFoundError:
        print("Error: No se encontró el archivo. Asegúrese de que el nombre sea correcto.")
    except Exception as e:
        print(f"Error al procesar el XML: {e}")


# FUNCIÓN PARA MOSTRAR DETALLE
def detalle_vuelo():
    codigo_buscar = input("Ingrese el código del vuelo a buscar: ").upper()
    for v in lista_vuelos:
        if v.codigo.upper() == codigo_buscar:
            v.mostrar_info()
            return
    print("Vuelo no encontrado.")


# FUNCIÓN PARA AGRUPAR POR AEROLÍNEA
def agrupar_por_aerolinea():
    if not lista_vuelos:
        print("No hay vuelos cargados.")
        return

    aerolineas = {}
    for v in lista_vuelos:
        if v.aerolinea not in aerolineas:
            aerolineas[v.aerolinea] = []
        aerolineas[v.aerolinea].append(v.codigo)

    print("\n--- VUELOS POR AEROLÍNEA ---")
    for aero, codigos in aerolineas.items():
        print(f" {aero}: {', '.join(codigos)}")


# FUNCIÓN PARA ORDENAR POR DURACIÓN
def ordenar_por_duracion():
    v_ordenados = sorted(lista_vuelos, key=lambda v: v.duracion, reverse=True)
    print("\n--- RANKING DE DURACIÓN (Mayor a Menor) ---")
    for v in v_ordenados:
        print(f"{v.duracion} hrs - Código: {v.codigo} ({v.aerolinea})")


# MENÚ PRINCIPAL
def menu():
    while True:
        print("\n" + "=" * 30)
        print("  SISTEMA DE REGISTRO DE VUELOS")
        print("=" * 30)
        print("1. Cargar archivo XML")
        print("2. Ver detalle de vuelo")
        print("3. Agrupar por aerolínea")
        print("4. Ordenar por duración")
        print("5. Salir")

        opcion = input("\nSeleccione una opción: ")

        if opcion == "1":
            cargar_archivo()
        elif opcion == "2":
            detalle_vuelo()
        elif opcion == "3":
            agrupar_por_aerolinea()
        elif opcion == "4":
            ordenar_por_duracion()
        elif opcion == "5":
            print("Cerrando sistema...");
            break
        else:
            print("Opción no válida.")


if __name__ == "__main__":
    menu()

