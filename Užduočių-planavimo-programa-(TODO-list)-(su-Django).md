Padaryti programą su Django, kuri leistų prisijungusiam vartotojui (per frontendą, ne tik per admin puslapį):
1. Peržiūrėti savo užduotis (skirtingiems prisijungusiems vartotojams rodomos skirtingos, tik jų užduotys).
2. Sukurti naują užduotį.
3. Redaguoti savo užduotis.
4. Ištrinti savo užduotis.

Modelis Uzduotis turi turėti šiuos laukus:
* Užduoties tekstas.
* Vartotojas (ryšys su User).
* Sukūrimo data ir laikas (automatiškai nustatomi).
* Galima pridėti papildomų norimų laukų, pvz. eiliškumo numeris, terminas, kiti priskirti vartotojai ir pan.