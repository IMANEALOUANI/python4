# python4
seuil = 10

try:
    note = float(input("Entrez la note de l'étudiant : "))
    if note >= seuil:
        print("Admis")
    else:
        print("Refusé")
except ValueError:
    print("Saisie invalide. Veuillez entrer un nombre.")

    
    mot_cle = "stop"
message = ""

while message.lower() != mot_cle:
    message = input("Tapez un message (ou 'stop' pour quitter) : ")
    if message.lower() != mot_cle:
        print(f"Vous avez saisi : {message}")

print("Boucle terminée, mot-clé détecté.")


for i in range(1, 6):
    print(f"Nombre {i}")

for i in range(0, 11, 2):
    print(f"Incrément de 2 : {i}")

    
fruits = ["Pomme", "Banane", "Orange"]
for index, fruit in enumerate(fruits, start=1):
 print(f"Fruit n°{index} : {fruit}")


notes = []

while True:
    saisie = input("Entrez une note (ou 'fin' pour terminer) : ")
    if saisie.lower() == 'fin':
        break

    
    try:
        n = float(saisie)
        if 0 <= n <= 20:
            notes.append(n)
        else:
            print("La note doit être entre 0 et 20.")
    except ValueError:
        print("Erreur : Entrez un nombre valide.")

print("\n--- Résultats ---")
for i, n in enumerate(notes, start=1):
    resultat = "Admis" if n >= 10 else "Refusé"
    print(f"Note {i}: {n}/20 ({resultat})")

if notes:
    print(f"\nMoyenne : {sum(notes)/len(notes):.22f}/20")


    
