# Gestiune-Biblioteca-Desktop

Aplicatie desktop pentru gestionarea unei biblioteci: evidenta fondului de carte si a imprumuturilor.

**Autor:** Vicol Vladislav, grupa P-2522, CEITI

## Functionalitati
- catalogul cartilor cu cautare si filtrare
- adaugarea unei carti noi
- inregistrarea imprumuturilor si a retururilor

## Structura proiectului
- `docs/` - documentatia tehnica
- `diagrams/` - diagrama UML de cazuri de utilizare (Use Case)
- `prototype/` - prototipul interfetei exportat din Figma (PNG/PDF)

## Arhitectura modulara
Aplicatia este impartita in 3 straturi, fiecare cu rolul lui:



- **Interfata grafica** - ecranele pe care le vede utilizatorul; doar afiseaza datele si preia actiunile.
- **Logica aplicatiei** - verifica datele, inregistreaza imprumuturile, calculeaza termenele.
- **Stratul de date** - salveaza si citeste informatiile din baza de date.

