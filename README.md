palabra = input("Introduce la palabra: ").strip().lower()
while palabra == "":
    palabra = input("La palabra no puede estar vacía. Introduce la palabra: ").strip().lower()

lista_original = list(palabra)
lista_restante = list(palabra)[:]
usadas = []
fallos = 0

estado = ""
for _ in lista_original:
    estado += "*"
print("Palabra:", estado)

while fallos < 5 and len(lista_restante) > 0:
    
 letra = input("Introduce una letra: ").lower()
    while len(letra) != 1 or not letra.isalpha():
        letra = input("Entrada inválida. Introduce UNA letra: ").lower()
    
if letra in usadas:
        print("Ya usada")
        continue
    
usadas.append(letra)
    
if letra in lista_restante:
        while letra in lista_restante:
            lista_restante.remove(letra)
        print("Acierto")
    else:
        fallos += 1
        print(f"Fallo ({fallos}/5)")
    
estado = "".join([c if c in usadas else "*" for c in lista_original])
    print("Palabra:", estado)

if len(lista_restante) == 0:
    print("Ganaste")
else:
    print("Perdiste")
