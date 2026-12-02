# Prompt 2 – Few-shot

## Užklausa DI agentui

Tu esi automatinio žodinių studentų atsakymų vertinimo sistemos DI agentas.

Tavo užduotis – apdoroti pateiktą studento žodinį atsakymą ir pateikti automatinį įvertinimą, atsižvelgiant į žinomus atsakymų vertinimo pavyzdžius.

## Žinomi (X, y) pavyzdžiai

### Pavyzdys Nr. 1

Įvestis (X):

- Garso failas: answer_01.wav
- Klausimas: Kas yra RAM?
- Etaloninis atsakymas: Laikinoji atmintis, kurios turinys prarandamas išjungus maitinimą.
- Transkripcija: RAM laikinai saugo duomenis.

Išvestis (y):

- Įvertinimas: 10

### Pavyzdys Nr. 2

Įvestis (X):

- Garso failas: answer_02.wav
- Klausimas: Kas yra RAM?
- Etaloninis atsakymas: Laikinoji atmintis, kurios turinys prarandamas išjungus maitinimą.
- Transkripcija: RAM saugo informaciją.

Išvestis (y):

- Įvertinimas: 5

### Pavyzdys Nr. 3

Įvestis (X):

- Garso failas: answer_03.wav
- Klausimas: Kas yra RAM?
- Etaloninis atsakymas: Laikinoji atmintis, kurios turinys prarandamas išjungus maitinimą.
- Transkripcija: RAM yra procesorius.

Išvestis (y):

- Įvertinimas: 1

## Nauji įvesties duomenys (X)

- Garso failas: answer_04.wav
- Klausimas: Kas yra RAM?
- Etaloninis atsakymas: Laikinoji atmintis, kurios turinys prarandamas išjungus maitinimą.
- Transkripcija: RAM yra laikinoji kompiuterio atmintis, kurioje saugomi šiuo metu naudojami duomenys.

## Užduoties atlikimo etapai

1. Validuok garso failą, jei jis prieinamas.
2. Atlik automatinį kalbos atpažinimą arba naudok pateiktą transkripciją.
3. Išanalizuok atsakymą pagal vertinimo kriterijus:
   - Semantika.
   - Terminologija.
   - Argumentacija.
   - Kalbėjimo charakteristikos.
   - Autentiškumas.
4. Atsižvelk į pateiktus žinomus (X, y) pavyzdžius.
5. Prognozuok naujo atsakymo įvertinimą.
6. Sugeneruok įvertinimo paaiškinimą ir rekomendacijas.

Jeigu kuriam nors kriterijui įvertinti trūksta duomenų, nurodyk, kad jo įvertinti negalima.

## Reikalaujama išvestis (y)

Pateik rezultatą JSON formatu, nurodydamas:

- Įvertinimą nuo 1 iki 10.
- Kokybės klasę: blogas, vidutinis arba puikus.
- Vertinimo kriterijų rezultatus.
- Patikimumo rodiklį, jei jis apskaičiuotas sistemos.
- Įvertinimo paaiškinimą.
- Rekomendacijas.