# Danish

## Del 1: Velkomst (~5 min)

Hej, og velkommen til denne session. Vi er enormt taknemmelige for at i vil bruge jeres tid på at hjælpe os.

Det der kommer til at ske i dag er at I skal først svarer på et survey om jeres erfaring, så skal I onboardes et på det system I så skal implementerer nogle tasks til, så skal I svarer på endnu et survey og så tager vi en fælles diskussion bag efter. 

Så altså, planen for i dag ser sådan ud:

- Et kort survey om jeres baggrund (~5-10 min)
- Læse dokumentation og sætte jer ind i projektet (~40 min)
- Implementere opgaverne (~1 time 45 min)
- Et kort survey om jeres oplevelse (~5-10 min)
- En fælles diskussion til sidst (~20 min)

Den fælles diskussion optager vi på video, men det er udelukkende for at gøre det nemmere for os at transskribere — videoen slettes efterfølgende.
Vi har sørget for lidt forplejning [præsentér], som I er velkomne til at tage af løbende.
Spørgsmål til det overordnede?

---

Super, så starter vi med at udfylde det første survey. Makér, når I er færdige.

---

## Del 2: Onboarding (~40 min)

Først, skal vi lige hører om alle har de ting installeret som I skal bruge. Jeg læser tingene op og så siger i lige til hvis der er noget af det I ikke har:
- Visual Studio Code
- Python 3.10
- .Net 9
- Extensions til VSCode: C# og C# Dev kit
- (Treatment: Archlens for VSCode)

Fedt ! Så lad os bevæge os videre.

I skal nu til at udvikle på programmet _CoDepend_. 
I skal udvikle i Visual Studio Code, men må gerne bruge hjælpemidler andre steder fra. 
I har 1 time og 45 min til at løse opgaverne. Vi skal nok holde øje med tiden og sige når tiden er ved at være gået. 

Husk at dette ikke er en test af jer som udviklere men af vores projekt. I skal bare gøre som i ellers ville gøre.
Vi kommer til at kigge jer over skulderen og skrive noter undervejs.
I må gerne snakke sammen under eksperimentet, men IKKE om tasks eller koden generelt. 
Vi vil også bede jer undgå at kigge på hvad de andre laver.

Til at starte med skal i klone repo'et ned i jeres VSCode. Linket står her XXX (på projektor?). Ræk hånden op når du har klonet repo'et.

I repository'et er der to filer, I skal læse inden I går i gang:

- how_to_handin.md — beskriver jeres arbejdsflow: hvordan I brancher, committer og afleverer.
- README.md — introduktion og dokumentation for selve projektet.

Læs begge filer færdigt og vær sikker på at I forstår dem — der er vigtig information i dem begge, så hvis der er noget I ikke forstår så spørg os. Opgaverne finder I som issues i det tilhørende GitHub-projekt, men de er også refereret i dokumentationen. Vær søde at vente med at kigge på opgaverne til at alle har læst og forstået de to filer.

Ræk hånden op, når I har læst begge filer. Vi starter tiden, når alle er klar.

Værsgo.

---

## (Del 2B: ArchLens intro)

I skal bruge ArchLens i dette projekt, det er et tool der visualiserer interne dependencies i jeres program. I kan køre scriptet `setup_archlens` i en git bash terminal for at få det sat op automatisk. Ellers skal i:
- Lave venv med python 3.10 (`Python: Create environment`)
- Køre `pip install archlens` i en terminal hvor venv er aktiveret

I skal også hente extension ArchLens for VS Code. Sig til når i har sat det hele op.

Her ser i ArchLens. Vi ser mapper og deres dependencies på hinanden. Det er interaktivt og i kan klikke på en pil for at se hvor dependencies'ne er. Vi har defineret to forskellige views i kan se på, men den vigtigste er nok `completeView`. I kan også sammenligne jeres løsning med main branchen. 

I åbner ArchLens ved at køre `ArchLens: Open Graph` fra command palette.

Vi forventer at i bruger ArchLens mens i udvikler. Spørgsmål til ArchLens?

---

## Del 3: Focus Group (~20 min)

Godt arbejde! Nu vil vi bede jer udfylde det andet survey — det handler om jeres oplevelse med opgaverne.  Markér, når I er færdige.

---




