# 1.3 Įmonės pasirinkimas ir generatyvinio dirbtinio intelekto integracija

## Įmonės pasirinkimas

Magistrinio darbo sprendimui pasirinkta dirbtinio intelekto technologijas kurianti įmonė „OpenAI“.

Įmonės pasirinkimas grindžiamas tuo, kad kuriamoje žodinių studentų atsakymų vertinimo sistemoje naudojamas „OpenAI“ sukurtas automatinio kalbos atpažinimo modelis „Whisper“.

Siekiant išplėsti kuriamos sistemos funkcionalumą, papildomai siūloma integruoti generatyvinio dirbtinio intelekto GPT modelį.

## Generatyvinio dirbtinio intelekto integracija

Kuriama automatinio žodinių studentų atsakymų vertinimo sistema apima keturis pagrindinius modulius:

- **ASR** – automatinis kalbos atpažinimas naudojant „Whisper“ modelį.
- **NLP** – natūraliosios kalbos apdorojimas naudojant BERT modelį.
- **AWE** – automatinis atsakymų vertinimas ir klasifikavimas.
- **GAI** – siūlomas generatyvinio dirbtinio intelekto modulis, naudojantis GPT modelį.

Generatyvinio dirbtinio intelekto moduliui perduodami šie duomenys:

- Egzamino klausimas.
- Etaloninis atsakymas.
- Studento atsakymo transkripcija.
- Vertinimo kriterijų rezultatai.
- Atsakymo kokybės klasė.
- Vertinimo patikimumo rodiklis.

Remdamasis pateiktais duomenimis, GPT modelis generuoja atsakymo įvertinimo paaiškinimą, išskiria atsakymo trūkumus ir pateikia rekomendacijas.

Generatyvinio dirbtinio intelekto modulis nekeičia automatiškai apskaičiuoto įvertinimo. Galutinį sprendimą priima žmogus vertintojas.

## UML diagramos

Sistemos architektūrai ir generatyvinio dirbtinio intelekto integracijai atvaizduoti naudojamos UML diagramos, sudarytos naudojant „PlantUML“ įrankį ir didįjį kalbos modelį „ChatGPT“.

### Panaudos atvejų diagrama

Panaudos atvejų diagramoje vaizduojama žmogaus vertintojo sąveika su automatinio žodinių atsakymų vertinimo sistema ir generatyvinio dirbtinio intelekto moduliu.

![Panaudos atveju diagrama](Panaudos_atveju_diagrama.png)


### Komponentų diagrama

Komponentų diagramoje vaizduojama kuriamos žodinių atsakymų vertinimo sistemos architektūra ir pagrindinių komponentų tarpusavio sąveika.

Sistema integruoja automatinio kalbos atpažinimo (ASR), natūraliosios kalbos apdorojimo (NLP) ir automatinio atsakymų vertinimo (AWE) modulius.

Papildomai numatoma generatyvinio dirbtinio intelekto (GAI) integracija, naudojant „OpenAI GPT API“, skirtą individualizuotam grįžtamajam ryšiui ir rekomendacijoms generuoti.

![Žodinių atsakymų vertinimo sistema ](Žodiniu_atsakymu_vertinimo_sistema.png)


### Sekų diagrama

Sekų diagramoje vaizduojama studento, vertintojo ir sistemos komponentų tarpusavio sąveika bei duomenų perdavimo eiliškumas.

Studentui įkėlus žodinio atsakymo garso įrašą, sistema automatiškai atlieka failo validavimą, kalbos atpažinimą, natūraliosios kalbos apdorojimą ir atsakymo vertinimą.

Generatyvinio dirbtinio intelekto moduliui perduodami vertinimo rezultatai ir atsakymo kontekstas, pagal kuriuos generuojamas individualizuotas grįžtamasis ryšys.

Studentui pateikiamas automatinis įvertinimas ir rekomendacijos, o vertintojas prireikus gali peržiūrėti, patvirtinti arba koreguoti įvertinimą.


![Sekų diagrama ](Seku_diagrama.png)


### Veiklos diagrama


Veiklos diagramoje vaizduojamas automatinio žodinių studentų atsakymų vertinimo procesas.

Studentui įkėlus garso įrašą, sistema automatiškai atlieka failo validavimą, kalbos atpažinimą, natūraliosios kalbos apdorojimą ir atsakymo vertinimą.

Sistema nustato atsakymo kokybės klasę ir vertinimo patikimumą. Papildomai, naudojant generatyvinio dirbtinio intelekto GPT modelį, generuojamas individualizuotas grįžtamasis ryšys ir rekomendacijos.

Studentui pateikiami vertinimo rezultatai, kuriuos prireikus gali peržiūrėti ir koreguoti žmogus vertintojas.

![Veiklos diagrama ](Veiklos_diagrama.png)

