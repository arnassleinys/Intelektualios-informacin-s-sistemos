# Prompt 1 – Zero-shot

## Užklausa DI agentui

Tu esi automatinio žodinių studentų atsakymų vertinimo sistemos DI agentas.

Tavo užduotis – apdoroti pateiktą studento žodinį atsakymą, atlikti jo analizę ir pateikti automatinį įvertinimą.

### Įvesties duomenys (X)

- Garso failas: answer_04.wav
- Klausimas: Kas yra RAM?
- Etaloninis atsakymas: Laikinoji atmintis, kurios turinys prarandamas išjungus maitinimą.
- Žodinio atsakymo transkripcija: RAM yra laikinoji kompiuterio atmintis, kurioje saugomi šiuo metu naudojami duomenys.

### Užduoties atlikimo etapai

1. Validuok garso failą, jei jis prieinamas.
2. Atlik automatinį kalbos atpažinimą arba naudok pateiktą transkripciją.
3. Išanalizuok atsakymą pagal vertinimo kriterijus:
   - Semantika.
   - Terminologija.
   - Argumentacija.
   - Kalbėjimo charakteristikos.
   - Autentiškumas.
4. Nustatyk atsakymo kokybę.
5. Sugeneruok įvertinimo paaiškinimą ir rekomendacijas.

Jeigu kuriam nors kriterijui įvertinti trūksta duomenų, nurodyk, kad jo įvertinti negalima.

### Reikalaujama išvestis (y)

Pateik rezultatą JSON formatu, nurodydamas:

- Įvertinimą nuo 1 iki 10.
- Kokybės klasę: blogas, vidutinis arba puikus.
- Vertinimo kriterijų rezultatus.
- Patikimumo rodiklį, jei jis apskaičiuotas sistemos.
- Įvertinimo paaiškinimą.
- Rekomendacijas.

Galimas agento atsakymas
Pavyzdžiui, agentas galėtų grąžinti tokį rezultatą:
{
  "score": 8,
  "quality_class": "puikus",
  "criteria": {
    "semantics": 8,
    "terminology": 9,
    "argumentation": 7,
    "speech_characteristics": null,
    "authenticity": null
  },
  "confidence": null,
  "explanation": "Atsakymas iš esmės teisingas, tačiau nepaminėta, kad išjungus maitinimą RAM turinys prarandamas.",
  "recommendations": [
    "Paaiškinti RAM atminties laikinumą.",
    "Paminėti duomenų praradimą išjungus maitinimą."
  ]
}