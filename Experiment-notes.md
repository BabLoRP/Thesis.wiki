# Other
- 6 tasks should be 5
- Add ArchLens for VS Code extension to how to deliver for treatment
- Add PDF preview extension
- More GitHub help?
- Change to 1 h 30 m, setup takes a long time, especially for treatment
  - Even if you say have these things ready, they will not be ready (which is okay)
- Fix error test
- Setup script does not automatically run from powershell (but does from Git Bash)
- PR: Compare to base or trunk? Draft or not?
- Pre-survey unclear: Jobs, full-time/part-time
- Python and venv not needed for C


# 8/4 16.30-19.30
- Participants are less experienced
- Not too proficient in C#
- Still (or only) bachelor students

## During tasks
- Start time 17.25
- End time 18.55
- Q: Only depend on layer, but Logger in Infra? (That is the whole task, what do you then do :))
  - Noticed issue, we will see what solution then comes
- 1st task done after 30-40 ish min (and longer for some)
  - They will most likely not finish all without AI
  - Is 1st task slower due to learning the project?
- CoPilot used, but mostly due to insecurities in C#
- Max 3 tasks done
- Unsure about 3b description
- Comment: Need more screens

## Group discussion
### Overordnet
- Mangler overblik over projektet, små konkrete tasks uden slutmål er lidt forvirrende
- Svært at forstå folder-struktur
- Hvilke foldere giver mening, når man ikke kender projektet?
- CoPilot: Giver denne folder mening?
- Tjekkede med ArchLens, blev bekræftet
- Folder ift. logger, modstridende krav
- Nødt til at gøre noget private til public, er det ulovligt?
  - Svært at vide når man ikke har overblik
- 2 brugte slet ikke ArchLens
  - Efter 1. task vidste at have brudt dependencies, så fuck it
- 1. task tog lang tid, manglede overblik
- Issues gav mening, fedt med AC
- 3. task var forvirrende, "newly implemented snapshot"

### ArchLens brug
- 1: Konsekvent ved hver subtasks
  - Opdagede violation, men vidste ikke hvordan man skulle fixe det
  - En del af pipeline, implementer -> kør tests -> tjek ArchLens
- Resten: Nærmest ikke
  - Glemte det i farten, tidspres
  - Fokus på at få det til at virke
  - Fokus på passing tests, ikke ArchLens og README
- CoPilot læste README
- Måske bedre med strikse regler, skal være del af workflow, ellers bliver ikke håndhævet
  - Warnings ikke nok
- Godt med visuelt overblik
- Ønske om tekst output (han bruger mest VIM)
- Vidste ikke det var interaktivt
- Ville gerne have understreget archlens og den usages

## Analysis
- Task 1: All have violations (but 1 noted that there was a violation)
  - https://github.com/BabLoRP/CoDepend-T/pull/8
- Task 2: No violations, ExclusionManager is in Application
- Task 3: All who completed have violations
- Task 4: Started by 1, who moved method to path normalizer, so no violations

# 9/4 9-12
- Some participants might have previous knowledge of archlens, but that should not affect too much
- More architectural knowledge here, a bit more experience (all master students)
- How often do you use AI to code?
  - All: Multiple times a day

## During tasks
- Start time: 9.40
- End time: 11.10
- 1 is very fast (all done in around 30-35 min), but makes multiple mistakes (AI is probably involved, unit tests are added as well)
  - In general faster
- Tasks seem "too easy", just return null
- Task 4 is confusing

## Group discussion
- Stor forskel i opgave-sværhedsgrad og typer
- Ikke så realistiske opgaver ift. en arbejdsplads
- Fokus på arkitektur forøgedes løbende "ah jeg burde have lavet opgave 1 anderledes"
- Nemt at gå igennem tasks uden at tænke for meget
- Ikke noget overblik over kodebase og arkitektur
- README havde meget fokus på arkitektur, men man blev ikke tvunget til at følge det
- Et projekt, så ingen tjek på cirkulære dependencies
- Sidste task var mere kompleks end de første
- Stor forskel i hvor detaljeret README filer normalt er
- Mere onboarding end README normalt, men kontekst omkring det betyder en del
- 1: Glemte README så snart man gik i gang
- Prøvede at følge arkitekturen, men er usikker
- Svært at koble kode og README når man ikke har mere overblik over koden og systemet
- Havde været nemmere hvis man havde haft et helikopter overblik, startede med at kigge på kodebase uden at skulle noget
- Manglede visualiseringer, figurer i README var ikke nok
- 1: Arkitektur er en eftertanke, efter implementering
- Conways law
- Glemmer det når man koder alene, giver mere mening når man er i et team
- Hvis man vil have faste regler, så skal de også enforces, ellers kommer der undskyldninger
  - Svært hvis det skal sættes op tidligt i projektet (AHA - Avoid Hasty Abstractions)
  - "Det er bare en leg man leger" hvis ikke arkitekturen er bundet i virkeligheden
- Vandfald vs iterativ process, hvor kommer arkitekturen ind
  - Løbende adapter på arkitekturen, ikke ændre noget der virker, men hvis mange større ændringer skal det måske kigges ordentligt igennem
- .NET lægger mere op til arkitektur end fx Python, indbygget i frameworket
  - (Good quote)


# 13/4 16.30-19.30
- LOTS of setup issues :(
- Freddy: Git branches not from trunk, but commits should still be incremental

## During tasks
- Start time 17.40
- End time 19.10 

## Group discussion
### Tasks
- 1b var svær (formulering)
- Claude var dårlig (ikke Claude Code), CoPilot var dårlig
- Opgaverne var klart nok definerede, Claude Code kunne godt forstå det
  - Godt med AC
- Manglede tid til at forstå kodebasen inden man gik i gang
  - Og derfor stolede mere blindt på AI

### ArchLens
- Brugte ArchLens for at dobbelttjekke om man havde ret i at dependency policy blev brudt
  - "Facit"
  - God når man ikke kender Clean Architecture så godt
- Sammenlignede med remote
- Rough UI, not hot enough reload
- Holde øje med at AI gjorde det rigtigt
- 1 tænkte ikke over at det var violations
- Få AI til at læse README og how to deliver -> prompt med tasks -> tjek med ArchLens
  - Claude init fil
- Fulgte arkitekturen fordi den stod i README, "policy" lyder vigtigt, meget defineret
- Gav ikke mening mid-development, men når man er færdig med en task
- Gav ikke forståelse af kodebasen
- Kunne godt være en del af pipeline/test suite/linting
  - Måske lidt irriterende
  - Beskyttelse inden man bliver shamet af senior reviewer
- Fedt med visualisering
  - Umuligt at have overblik ellers
  - Sort på hvidt, er der fejl
  - Godt med interaktiv mappe click-through
- "In a world" hvor AI bruges mere er det godt som tjekker af AI kode
- Arkitektur er vigtigt, især i komplicerede kodebaser
- Mangler lidt lækrere UI for at være ægte brugbart
- Lidt ekstra data output ved siden af, evt. compare med regelsæt


# 14/4 9-12

## During tasks
- Start time 9.50
- End time 11.20
- T13 had less time, moved car (1h5m)
- T12 mention that they have a circular dependency in task 1, but does not fix it
- T14 did not use ArchLens, did not finish task 1, had git issues all the way through


## Group discussion
### Tasks
- Velbeskrevne tasks, men svært at vide om man skulle tænke mere end the basic solution
  - Hvad skal man gøre når man finder en violation?
  - Usikker i eksperiment setuppet
- Har LIGE haft forelæsning med Mircea, attention bias
  - Men mere farvet af visualisering fra ArchLens
- Taskene var fine nok, men langt væk fra normale arbejdsopgaver, så svært

### ArchLens
- 1 så at der var fejl, fixede det ikke
- 1 brugte meget tid på at fixe de policy violations den fandt
- "Gamified"
- Rart med visuel feedback
- En form for statisk test der sker før push
  - Nice, brugbart
- Hurtig feedback loops, det man "craver" som udvikler
- "Billig test"
- 1 havde åben hele tiden
- 1 åbnede efter hver delopgave
  - Manglede skærmplads ift. at have åben hele tiden
- 1 ignorerede den til sidst, fokus på at løse opgaverne
  - Men var stadig glad for visuel feedback
- 1 nåede ikke helt langt nok, men fik en formodning om at der nok ville være issues
  - Der ville komme teknisk gæld på et tidspunkt
- Rart som tool til et team, vi er enige om at policies skal holde, pilene skal vende rigtigt
- Godt i en AI verden, man skal bare være enige om tid vs kvalitet/arkitektur
- Mistænkte at det var imports, hackede pilen væk ved at bruge direkte path i koden og ikke import
- Havde ikke spottet issues uden ArchLens
- Godt til formidling når funktionalitet ikke er eneste parameter
  - Ofte ikke den højeste prioritet
- Nemt at bruge, hurtigt
- Savner recommendations eller lignende, hvordan fixer jeg issues
  - Highlighter ikke forkerte pile, de kunne godt være røde/markerede
  - Igen, rule set :)
  - Mangler analyse, ikke bare redegørelse
  - Ikke nødvendigvis forceret, men obs. på at her er noget der måske er problematisk
- Godt til onboarding eller nye større features
- Særlig godt i en AI verden
- Brugte kun complete view
- Brugte IKKE compare with remote, men det ser smart ud
- (GitHub actions ved PR lyder mere fornuftigt end i IDE)


### Arkitektur og AI
- Tester perspektiv: Hvis man ikke følger arkitekturen vil det gå galt
- Arkitektur skaber forståelighed til mennesker
  - Men hvad hvis alt er AI-kodet alligevel?
  - Arkitektur er også en måde at holde multi-agent workflows "on track"
- Forretningskritiske områder skal stadig være læsbart for mennesker
  - Human-in-the-loop


# 14/4 16.30-19.30

## During tasks
- Start time 17.07
- End time 18.37
- It was mentioned that task 1 had a dependency discrepancy "den skal være i infra, men i næste skal den bruges et sted den ikke må"
  - Maybe this influenced the others

## Group discussion
- Mangler kollegaer at sparre med, især når man ikke bruger sproget til hverdag
- God udfordring at holde styr på arkitekturen
- Tidspres, kvalitet faldt til sidst "konsulenthjerne"
- Post survey satte refleksioner i gang, måske man ikke fulgte arkitekturen
- Task 1 gjorde en aware, da det var tydeligt man kunne komme til at bryde arkitekturen
- Arkitektur lød som hard requirement i readme
- Kunne være fedt med live graph med dependencies (hæhæ)
  - Men lidt biased af at kode basen lavede PUML
- 1 glemte dependency policy helt
- Claude + human review
  - Claude fik MD filerne
  - Kiggede efter patterns (fx dependency injection)
  - Samme som normalt workflow, hvis en evt. kunde ville tillade det
- CoPilot direkte i VSCode med flere modeller
  - Bruges til "rugbrødsarbejde"
  - Fik også README
  - Koder selv samtidig
- Holdt øje med imports AI havde indført
  - "Det man burde have gjort..."
- 1 havde mere fokus på AC
- Ikke så mange linjer kode required, udfordringen var mere forståelse og overblik
- 1 er vant til at arkitekturen er vigtig, går op i strukturen
- Jo større kodebase, jo mere bliver arkitekturen prioriteret
  - Ved mindre projekter er læsbarhed vigtigt, men ikke arkitektur nødvendigvis
- At have udtænkt en struktur kan hjælpe AI rigtigt på vej
- Skal kunne kigge sine kolleager i øjnene
- Når man har taget i mod dårlige projekter bliver man mere obs. på selv at lave noget godt
- Visualisering kunne have hjulpet (sagt med blink i øjet)
- Mangler ofte dokumentation, både på system og på tasks
  - Her var tasks meget specifikt beskrevet
  - Men mangler overblik og årsag til tasks, ikke en del af design processen
  - Er at følge kravene godt nok?
- Rules igen, arkitektur tests
- Ønske om live dokumentation, men obs. på store projekter, hvad skal dybden være
- Imports er tydelige dependencies, måske andre typer dependencies kunne være relevante
- Folk betaler for software der virker, ikke for non-functional ting som arkitektur og quality
- Funktionelle requirements er altid vigtigst
- Kan føles ærgerligt ikke at have tid til at prioritere non-functional stuff
  - Bruger nogle gange egen tid på det
  - Kunden gider ikke betale for det


# 15/4 16.30-19.30
- Mads is using Babette's PC (which is slow)
- All professionals, two senior software engineers (wauw)

## During tasks
- Start time 17.18 
- End time 18.48
- Sebastian is struggling with understanding task 1
- Mads is struggling with the speed
- Mads is not using AI very often


## Group discussion

### Tasks
- Langt væk fra normale arbejdsopgaver
- Hvordan er strukturen lige? Initial forståelse

### ArchLens
- README og ArchLens sagde at der var forkerte dependencies
  - Hvad gør man så lige
- Lækkert med overblik med graf
  - Især når det er lang tid siden man har lavet C#
- Nemt at gå til
- Ud af øjenkrogen kunne man se ændringerne
  - Blev reminded, hvis den var lukket havde man nok ikke opdaget det
- Svært at overskue hvordan det hele hænger sammen, fedt med visuelt overblik
- Især godt når man er ny på et projekt
- Når man skal bruge information hurtigt er en README for lang
  - ArchLens giver lynhurtigt overblik over specifikt violations
- Især med én skærm, ikke plads til README, ArchLens fyldte en del
- Åben konstant, men ikke konstant fokus på det
- ArchLens en del af flow: Implementer -> build -> test -> ArchLens
  - Lukkede ned hver gang, åbnede den ved hver færdig implementation
- Måske speed er et problem ved større projekter
- Største issue: Pladsmangel på skærm
- Mentalt dobbelttjek efter implementation
- En form for støttehjul, keep on track
- Visualiseringen ændrede ikke noget som sådan, ikke nogle argumenter eller lignende
- Logik vs arkitektur modarbejdede lidt hinanden
  - Logik er meget individuelt
- Fulgte bare reglerne, satte ikke spørgsmålstegn siden man ikke kender projektet
- Mest brugbart ved indledende stadier af et projekt
- Primært for arkitekter, udviklere kan følge en struktur, men først når den reelt er der
- En måde at blive mere familiær med projektet, godt når man er usikker og ny
- Godt til peer review som del af pipeline
- Der skal være en struktur før det er brugbart


# 19/4 9-12

## During tasks
- Start time 9:45
- End time 11:15
- Niko har underspillet hendes evner i pre survey
- Gode erfaringer med arkitektur
  - Især Simone
- Meget kritiske overfor kodebasen (rip)

## Group discussion
- Nogle tasks virker sværere end andre, men usikker på arkitekturen, måske snyde-opgaver/fælder
- Lagde mærke til arkitekturen i README
- Hvis ægte situation havde man snakket med ens team om hvor tingene burde ligge
- Manglede noget reel dependency injection (det i Program blev ikke helt set)
- Usynlig introduktion af teknisk gæld
- Brød ikke grænser, men tingene lå i "forkerte" lag
- Fortalte AI at den skulle følge arkitekturen, tjekkede imports
- Opg. 1: Kunne godt se der var issue, men kendte ikke en god løsning
- Ændrede også i tests, i tvivl om det var "for meget"
- 1 tænkte ikke på arkitekturen i README'en
- "Umuligt" at følge dependency policyen nogle gange, men fuck it
- Mapper vs. projects, projects havde gjort det til et mere aktivt valg
  - Specielt farligt med AI
- Tidspres, små opgaver, get it done stemning
  - Arkitektur ud af vinduet
- Modsat: Man skal følge dokumenterne nøje (arbejder i det offentlige, maybe thats why)
  - Vigtigt i hvert fald at prøve at følge
- 1: Aktivt tanke, kender det meget fra arbejdet
  - Hvis jeg skulle gøre det ordentligt havde det taget halvanden time bare at sætte op
  - Kompromis mellem tasks/time og best practice
- Hvis det kan misbruges, bliver det misbrugt
  - Så bedre med regler
- Compiler warnings ved build
- Arkitektur er ikke 1-to-1 sandhed, så ikke fast regel, men bare warnings
- .NET warnings
- "Mærkelig" arkitektur, følger ikke normal onion (what?)
  - Forvirrende at application og infra begge pegede på domain, og ikke på hinanden
- Man skal lige fange arkitekturen
- README: Et par gange
  - Docs mappe med billeder
- Kommer an på kultur hvor meget arkitekturen passer, og om den overhovedet er der
- Projects + rigtig dependency injection havde lagt mere op til at følge arkitekturen
- Jo flere eksempler i koden, jo bedre
- Ikke meget råderum i tasksene, må man rykke ting rundt? Lægger op til at bryde arkitekturen
- Mangler overblik over hvad changes man har indført ved hvert commit
- Usings er go to ift. at få ide om dependencies
- Mangler at blive opmærksom på det, evt. med visualisering
- Commit vs. PR
  - En del af PR linting workflow
  - Lægger op til at få review af coworkers, de kan måske hjælpe med bedre løsning
  - PR er convenient sted
  - For sent efter merge
  - Mulighed for begge, kald linter selv inden PR, eller kør automatisk på PR
  - Det vigtigste er det er før merge
  - What if no PR, commit direkte til main
- Gerne visuelt, hvis tekst så gerne med farver/emojis
- Tasks så simple man ikke kørte build og test så tit