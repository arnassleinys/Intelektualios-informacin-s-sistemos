# 1.4 Dirbtinio intelekto agentas

## DI agento koncepcija

Kuriama dirbtiniu intelektu grindžiama žodinių studentų atsakymų vertinimo sistema konceptualizuojama kaip vientisas sprendimas, valdomas vieno dirbtinio intelekto agento.

DI agentas gauna pradinius duomenis (X), koordinuoja jų apdorojimą visuose sistemos etapuose ir pateikia prognozuojamą rezultatą (y).

## Įvesties duomenys (X)

- Studento žodinio atsakymo garso įrašas.
- Egzamino klausimas.
- Etaloninis atsakymas.

## DI agento veikimo etapai

1. **Duomenų supratimas (Data Understanding)** – garso failo validavimas ir automatinis kalbos atpažinimas naudojant „Whisper“ modelį.
2. **Duomenų analizė (Inference)** – natūraliosios kalbos apdorojimas, teksto reprezentacijų sudarymas ir vertinimo požymių išskyrimas.
3. **Vertinimas ir sprendimo priėmimas (Reasoning)** – atsakymo analizė pagal nustatytus vertinimo kriterijus ir kokybės klasės nustatymas.
4. **Rezultato generavimas (Output Generation)** – automatinio įvertinimo, patikimumo rodiklio ir generatyvinio DI grįžtamojo ryšio pateikimas.

## Išvesties duomenys (y)

- Automatinis atsakymo įvertinimas.
- Atsakymo kokybės klasė.
- Vertinimo patikimumo rodiklis.
- Įvertinimo paaiškinimas.
- Rekomendacijos atsakymui tobulinti.

## Užklausų pavyzdžiai

DI agento veikimui demonstruoti pateikiami du užklausų pavyzdžiai:

- [Prompt 1 – Zero-shot](prompt_1_zero_shot.md)
- [Prompt 2 – Few-shot](prompt_2_few_shot.md)