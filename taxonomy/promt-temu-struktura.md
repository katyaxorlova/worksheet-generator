The full list of mathematics topics and subtopics for the Lithuanian upper-secondary
programme (grades 11–12) is at the end of this message. It is split into two courses:
- "B kursas (bendrasis)": topics B1–B31
- "A kursas (išplėstinis)": topics A1–A41
 
Each topic is a heading like "### B5. Logaritmai". Each subtopic is a bullet like
"- B5.3 Pagrindinė logaritminė tapatybė". Some names include "(patikrinti)";
keep that marker.
 
## Step 0: save the list
 
Save everything between the lines "=== TEMŲ SĄRAŠAS PRADŽIA ===" and
"=== TEMŲ SĄRAŠAS PABAIGA ===" to taxonomy/temos-potemes.md, exactly as written
(UTF-8, Lithuanian letters intact). That file is the single source of truth.
Don't change its content.
 
## Step 1: build the folders with a script
 
Don't create the folders by hand. Write a small Python script
(scripts/build_topic_folders.py) that parses taxonomy/temos-potemes.md and creates
everything, so I can re-run it if I edit the list.
 
Structure:
 
topics/
├── A/
│   ├── A01_Skaiciu-aibes/
│   │   ├── README.md
│   │   ├── A01.1_Realiuju-skaiciu-aibes-struktura/
│   │   │   └── README.md
│   │   └── ...
│   └── ...
└── B/
    ├── B01_Skaiciu-aibes/
    └── ...
 
Rules:
- A and B are completely separate folder trees. Never mix them, even where a topic
  has the same name in both courses.
- Folder names: the code, then "_", then the Lithuanian name transliterated to plain
  ASCII (š→s, ž→z, č→c, ą→a, ę→e, ė→e, į→i, ų→u, ū→u), with spaces replaced by "-".
  Drop characters that aren't safe in file names (√, ², ³, |, =, ⋛, ±, ·, ′, →, ∞,
  parentheses, commas, colons, slashes, quotes). Keep folder names under about
  60 characters, shortening the name part if needed.
- Zero-pad topic numbers so folders sort correctly: B01…B31, A01…A41.
  Subtopics: pad the subtopic number to two digits only where a topic has 10 or more
  subtopics (e.g. A31.01…A31.12, B10.01…B10.10); otherwise B05.1, B05.2, …
- Each topic README.md: the course, topic code, full original Lithuanian name with
  diacritics, and a list of its subtopic codes and names.
- Each subtopic README.md: course, topic code and name, subtopic code, full original
  Lithuanian name (with diacritics and the "(patikrinti)" marker if present), plus
  these empty sections for later: "## Pavyzdiniai uždaviniai",
  "## Egzaminų uždaviniai (nuorodos)", "## Pastabos".
 
## Step 2: index file
 
Also generate taxonomy/topics.csv with one row per subtopic:
course,topic_code,topic_name,subtopic_code,subtopic_name,folder_path,status
- names keep their original Lithuanian diacritics
- status = "patikrinti" if the topic or subtopic name contains that marker, otherwise "ok"
- save as UTF-8 with BOM so Lithuanian letters display correctly in Excel
 
This CSV will later be used to choose one or more subtopics when generating worksheets.
 
## Order of work
 
1. Save the list (step 0) and write the script. Do a dry run that only prints what
   it would create. Show me the output for B1, B5 and A31 and the totals
   (topics and subtopics per course).
2. Wait for my OK, then create the folders, READMEs and topics.csv.
3. Finish by checking the counts against the list: 31 B topics, 41 A topics, and
   every subtopic bullet has a folder. Report any line that couldn't be parsed
   instead of skipping it silently.
 
=== TEMŲ SĄRAŠAS PRADŽIA ===
 
# Matematikos temos ir potemės: A ir B kursai (11–12 kl.)
 
## B kursas (bendrasis)
 
### B1. Skaičių aibės
 
- B1.1 Realiųjų skaičių aibės struktūra (natūralieji, sveikieji, racionalieji, iracionalieji skaičiai)
- B1.2 Aibių sąjunga ir sankirta
- B1.3 Aibių skirtumas
- B1.4 Veiksmai su aibėmis Veno diagramose
 
### B2. Realiojo skaičiaus modulis
 
- B2.1 Modulio apibrėžimas ir geometrinė prasmė
- B2.2 Modulio savybės
- B2.3 Skaitinių reiškinių su moduliais reikšmių skaičiavimas
- B2.4 Kvadratinės šaknies traukimas iš kvadrato: √(a²) = |a|
 
### B3. Šaknys
 
- B3.1 n-tojo laipsnio šaknies apibrėžimas
- B3.2 Iracionaliųjų skaičių vaizdavimas skaičių tiesėje
- B3.3 Apytikslių šaknų reikšmių skaičiavimas skaičiuotuvu
- B3.4 Šaknų sandauga ir dalmuo
- B3.5 Šaknis iš šaknies
- B3.6 Daugiklio įkėlimas po šaknimi ir iškėlimas prieš šaknies ženklą
- B3.7 Reiškinių su šaknimis reikšmių skaičiavimas
- B3.8 Iracionalumo naikinimas vardiklyje, kai jame yra √a
- B3.9 Iracionalumo naikinimas vardiklyje, kai jame yra √a ± b
 
### B4. Laipsniai su racionaliuoju rodikliu
 
- B4.1 Laipsnio su racionaliuoju rodikliu apibrėžimas
- B4.2 Perėjimas tarp laipsnio ir šaknies užrašo: a^(m/n) = ⁿ√(a^m)
- B4.3 Laipsnių sandauga ir dalmuo
- B4.4 Laipsnio kėlimas laipsniu
- B4.5 Sandaugos ir dalmens kėlimas laipsniu
- B4.6 Reiškinių su laipsniais pertvarkymas ir prastinimas
- B4.7 Apytikslių laipsnių reikšmių skaičiavimas skaičiuotuvu
 
### B5. Logaritmai
 
- B5.1 Logaritmo apibrėžimas; logaritmo skaičiavimas pagal apibrėžimą
- B5.2 Dešimtainis logaritmas
- B5.3 Pagrindinė logaritminė tapatybė
- B5.4 Sandaugos logaritmas (logaritmų suma)
- B5.5 Dalmens logaritmas (logaritmų skirtumas)
- B5.6 Laipsnio logaritmas
- B5.7 Skaitinių reiškinių su logaritmais reikšmių skaičiavimas
- B5.8 Apytikslių logaritmų reikšmių skaičiavimas skaičiuotuvu
 
### B6. Sinusas ir kosinusas
 
- B6.1 Posūkio kampas ir vienetinis apskritimas
- B6.2 Sinuso ir kosinuso apibrėžimas pagal vienetinį apskritimą
- B6.3 Tikslios sinuso ir kosinuso reikšmės (0°, ±30°, ±45°, …, ±360°)
- B6.4 Sinuso ir kosinuso reikšmių sritis [−1; 1]
- B6.5 Lyginumo formulės: sin(−α), cos(−α)
- B6.6 Periodiškumo formulės: α + 360°·k
- B6.7 Arksinusas ir arkkosinusas: apibrėžimas ir reikšmių sritys
- B6.8 Tikslių ir apytikslių sin, cos, arcsin, arccos reikšmių skaičiavimas
- B6.9 Trigonometrinių reiškinių pertvarkymas taikant sin²α + cos²α = 1
 
### B7. Skaičių sekos
 
- B7.1 Skaičių sekos apibrėžimas; baigtinė ir begalinė seka
- B7.2 Seka, nusakyta n-tojo nario formule
- B7.3 Seka, nusakyta rekurentiniu būdu
- B7.4 Kūrybiniai uždaviniai (Kocho snaigė, vėžlio ir bėgiko problema)
 
### B8. Aritmetinė progresija
 
- B8.1 Apibrėžimas ir skirtumas; ar seka yra aritmetinė progresija
- B8.2 n-tojo nario formulė
- B8.3 Pirmųjų n narių sumos formulė
- B8.4 Tekstiniai uždaviniai su aritmetine progresija
 
### B9. Geometrinė progresija
 
- B9.1 Apibrėžimas ir vardiklis; ar seka yra geometrinė progresija
- B9.2 n-tojo nario formulė
- B9.3 Pirmųjų n narių sumos formulė
- B9.4 Tekstiniai uždaviniai su geometrine progresija
 
### B10. Funkcijų savybės ir grafikų transformacijos
 
- B10.1 Lyginė ir nelyginė funkcija
- B10.2 Periodinė funkcija
- B10.3 Lyginumo ir periodiškumo nustatymas pagal grafiką
- B10.4 Sudėtinė funkcija
- B10.5 Grafiko postūmis: y = f(x) + a ir y = f(x + a)
- B10.6 Grafiko atspindys: y = −f(x) ir y = f(−x)
- B10.7 Grafiko ištempimas ir suspaudimas: y = a·f(x) ir y = f(ax)
- B10.8 Grafikas y = |f(x)|
- B10.9 Dviejų transformacijų kompozicija
- B10.10 Grafinis lygčių, nelygybių ir sistemų sprendimas
 
### B11. Laipsninė ir šaknies funkcijos
 
- B11.1 Funkcija y = xⁿ, kai n lyginis ir nelyginis
- B11.2 Funkcija y = x⁻ⁿ (n = 1, 2, 3, 4)
- B11.3 Šaknies funkcija y = ⁿ√x
- B11.4 Grafikų kitimas priklausomai nuo laipsnio rodiklio
- B11.5 Formulės užrašymas pagal grafiko tašką
- B11.6 Grafinis lygčių ir nelygybių a·f(kx + b) + c ⋛ 0 sprendimas
- B11.7 Praktinės situacijos, aprašomos laipsninėmis ir šaknies funkcijomis
 
### B12. Rodiklinė funkcija
 
- B12.1 Apibrėžimas ir savybės, kai a > 1 ir 0 < a < 1
- B12.2 Grafikas ir charakteringi taškai
- B12.3 Formulės užrašymas pagal grafiko tašką
- B12.4 Grafinis lygčių ir nelygybių sprendimas
- B12.5 Praktinės situacijos (augimas ir mažėjimas)
 
### B13. Logaritminė funkcija
 
- B13.1 Apibrėžimas ir savybės, kai a > 1 ir 0 < a < 1
- B13.2 Grafikas ir charakteringi taškai
- B13.3 Formulės užrašymas pagal grafiko tašką
- B13.4 Grafinis lygčių ir nelygybių sprendimas
- B13.5 Praktinės situacijos
 
### B14. Trigonometrinės funkcijos
 
- B14.1 Funkcija y = sin x: grafikas ir savybės
- B14.2 Funkcija y = cos x: grafikas ir savybės
- B14.3 Funkcija y = tg x (patikrinti, ar B kurse)
- B14.4 Apibrėžimo ir reikšmių sritys, lyginumas, mažiausiasis teigiamasis periodas, nuliai
- B14.5 Didžiausia ir mažiausia reikšmė (visoje srityje ir uždarame intervale)
- B14.6 Didėjimo, mažėjimo ir ženklo pastovumo intervalai
- B14.7 Funkcijos y = a·f(kx + b) + c savybės
- B14.8 Grafinis trigonometrinių lygčių ir nelygybių sprendimas
 
### B15. Racionaliosios lygtys
 
- B15.1 Aukštesnio nei antrojo laipsnio lygtys, sprendžiamos skaidant dauginamaisiais
- B15.2 Bikvadratinės lygtys
 
### B16. Iracionaliosios lygtys
 
- B16.1 Lygtys √f(x) = g(x)
- B16.2 Lygtys √f(x) = √g(x) + a
- B16.3 Lygtys ⁿ√f(x) = a
- B16.4 Sprendinių tikrinimas ir pašalinių sprendinių atmetimas
 
### B17. Rodiklinės lygtys
 
- B17.1 Lygtys, suvedamos į bendrą pagrindą a^f(x) = a^g(x)
- B17.2 Lygtys, sprendžiamos iškeliant bendrą daugiklį
- B17.3 Lygtys t·a^(2x) + k·a^x + p = 0, sprendžiamos keitiniu
 
### B18. Logaritminės lygtys
 
- B18.1 Lygtys, sprendžiamos pagal logaritmo apibrėžimą
- B18.2 Lygtys log_a f(x) = log_a g(x)
- B18.3 Lygtys, sprendžiamos taikant logaritmų savybes
- B18.4 Apibrėžimo sritis ir sprendinių tikrinimas
- B18.5 Lygtys, sprendžiamos keitiniu
 
### B19. Lygtys su moduliais (patikrinti, ar B kurse)
 
- B19.1 Lygtys |f(x)| = a
- B19.2 Lygtys |f(x)| = g(x)
 
### B20. Lygčių sistemos
 
- B20.1 Tiesės lygtis ax + by + c = 0
- B20.2 Apskritimo lygtis (x − a)² + (y − b)² = r²
- B20.3 Dviejų lygčių su dviem nežinomaisiais sistemos (tiesinės ir netiesinės)
- B20.4 Daugiau nei dviejų lygčių sistemos (patikrinti, ar B kurse)
- B20.5 Tekstiniai uždaviniai, sprendžiami lygčių sistemomis
 
### B21. Racionaliosios nelygybės
 
- B21.1 Kvadratinės nelygybės intervalų metodu
- B21.2 Aukštesnio laipsnio nelygybės intervalų metodu
- B21.3 Trupmeninės racionaliosios nelygybės
- B21.4 Nelygybių sistemos (tiesinė ir kvadratinė ar trupmeninė)
 
### B22. Rodiklinės nelygybės
 
- B22.1 Nelygybės a^f(x) ⋛ a^r
- B22.2 Nelygybės a^f(x) ⋛ a^g(x)
- B22.3 Pagrindo įtaka nelygybės ženklui (a > 1 ir 0 < a < 1)
 
### B23. Logaritminės nelygybės
 
- B23.1 Nelygybės log_a x ⋛ b
- B23.2 Nelygybės log_a f(x) ⋛ log_a g(x)
- B23.3 Apibrėžimo srities įvertinimas sprendžiant nelygybes
 
### B24. Trigonometrinės lygtys
 
- B24.1 Trigonometrinių reiškinių tapatūs pertvarkiai
- B24.2 Lygtis sin x = a
- B24.3 Lygtis cos x = a
- B24.4 Lygtys a·f(x) + b = 0, kai f(x) = sin x arba cos x
- B24.5 Sprendinių radimas nurodytame intervale
- B24.6 Praktinės situacijos, aprašomos trigonometrinėmis lygtimis
 
### B25. Funkcijos išvestinė
 
- B25.1 Argumento ir funkcijos pokytis, pokyčių santykis Δy/Δx
- B25.2 Liestinė ir geometrinė išvestinės prasmė (k = f′(a))
- B25.3 Išvestinės taške ir išvestinės funkcijos apibrėžimas
- B25.4 Išvestinės radimas pagal apibrėžimą (pastovioji, tiesinė, kvadratinė funkcijos)
- B25.5 Laipsninės funkcijos išvestinė (xⁿ)′
- B25.6 Pastovaus daugiklio, sumos ir skirtumo išvestinė
- B25.7 Išvestinės reikšmė taške
- B25.8 Lygtis f′(x) = a
- B25.9 Fizikinė išvestinės prasmė (greitis)
 
### B26. Funkcijos tyrimas išvestine
 
- B26.1 Kritiniai taškai
- B26.2 Didėjimo ir mažėjimo intervalai
- B26.3 Ekstremumo taškai ir ekstremumai
- B26.4 Didžiausia ir mažiausia reikšmė uždarame intervale
- B26.5 Ne aukštesnio kaip trečiojo laipsnio daugianario tyrimas ir grafiko eskizas
- B26.6 Optimizavimo uždaviniai
 
### B27. Tiesės ir plokštumos erdvėje
 
- B27.1 Stereometrijos aksiomos
- B27.2 Teoremos apie plokštumos nusakymą
- B27.3 Dviejų tiesių tarpusavio padėtis
- B27.4 Tiesės ir plokštumos tarpusavio padėtis
- B27.5 Dviejų plokštumų tarpusavio padėtis
- B27.6 Tiesės ir plokštumos lygiagretumo požymis
- B27.7 Tiesės ir plokštumos statmenumo požymis
- B27.8 Pasviroji ir jos statmenoji projekcija
 
### B28. Atstumai ir kampai erdvėje
 
- B28.1 Atstumas tarp taškų erdvėje
- B28.2 Atstumas nuo taško iki tiesės
- B28.3 Atstumas nuo taško iki plokštumos
- B28.4 Atstumas tarp lygiagrečių tiesių, tiesės ir lygiagrečios plokštumos, lygiagrečių plokštumų
- B28.5 Kampas tarp susikertančių tiesių
- B28.6 Kampas tarp tiesės ir plokštumos
- B28.7 Dvisienis kampas
- B28.8 Taikymas paprastose realiose situacijose
 
### B29. Briaunainiai
 
- B29.1 Briaunainio sąvoka; stačiosios prizmės ir piramidės atpažinimas
- B29.2 Prizmės paviršiaus plotas
- B29.3 Prizmės tūris
- B29.4 Piramidės paviršiaus plotas
- B29.5 Piramidės tūris
- B29.6 Taisyklingosios keturkampės prizmės ir piramidės įstrižinis pjūvis
- B29.7 Taisyklingieji briaunainiai gamtoje ir žmogaus veikloje
 
### B30. Sukiniai
 
- B30.1 Sukinio sąvoka; ritinio, kūgio ir rutulio atpažinimas
- B30.2 Ritinys: paviršiaus plotas ir tūris
- B30.3 Kūgis: paviršiaus plotas ir tūris
- B30.4 Rutulys: paviršiaus plotas ir tūris
- B30.5 Ritinio ir kūgio ašiniai pjūviai
- B30.6 Sudėtinių erdvinių kūnų uždaviniai
 
### B31. Tikimybės
 
- B31.1 Tikimybės apibrėžimas ir savybės
- B31.2 Būtinasis, negalimasis ir priešingas įvykiai
- B31.3 Elementarieji ir sudėtiniai įvykiai
- B31.4 Nesutaikomi ir sutaikomi įvykiai
- B31.5 Įvykių „A arba B“ ir „A ir B“ tikimybės
- B31.6 Dviejų ir trijų etapų bandymai; tikimybių medžiai
- B31.7 Nepriklausomi ir priklausomi įvykiai (grąžintinis ir negrąžintinis ėmimas)
- B31.8 Palankių baigčių vaizdavimas Veno diagramomis ir lentelėmis
 
## A kursas (išplėstinis)
 
### A1. Skaičių aibės
 
- A1.1 Realiųjų skaičių aibės struktūra (natūralieji, sveikieji, racionalieji, iracionalieji skaičiai)
- A1.2 Baigtinės ir begalinės aibės
- A1.3 Diskrečiosios ir tolydžiosios (intervalų) aibės
- A1.4 Skaičių, dalijamų iš d su liekana r, užrašymas reiškiniu n·d + r
- A1.5 Aibių sąjunga ir sankirta
- A1.6 Aibių skirtumas
- A1.7 Veiksmai su aibėmis Veno diagramose
 
### A2. Realiojo skaičiaus modulis
 
- A2.1 Modulio apibrėžimas ir geometrinė prasmė
- A2.2 Modulio savybės
- A2.3 Reiškinių su moduliais reikšmių skaičiavimas
- A2.4 Funkcijos y = |x| grafiko eskizas
- A2.5 Lygčių |x| = a sprendinių aibės
- A2.6 Nelygybių |x| ⋛ a sprendinių aibės
- A2.7 Lyginio laipsnio šaknies traukimas: √(a²) = |a|
 
### A3. Sutrumpintos daugybos formulės
 
- A3.1 Sumos ir skirtumo kvadratas
- A3.2 Kubų suma
- A3.3 Kubų skirtumas
- A3.4 Reiškinių pertvarkymas ir skaidymas dauginamaisiais taikant formules
 
### A4. Šaknys
 
- A4.1 √2 iracionalumo įrodymas
- A4.2 n-tojo laipsnio šaknies apibrėžimas ir egzistavimo sąlygos
- A4.3 Iracionaliųjų skaičių vietos skaičių tiesėje nustatymas
- A4.4 Šaknų sandauga ir dalmuo
- A4.5 Šaknis iš šaknies
- A4.6 Daugiklio įkėlimas po šaknimi ir iškėlimas prieš šaknies ženklą
- A4.7 Reiškinių su šaknimis pertvarkymas
- A4.8 Iracionalumo naikinimas trupmenos vardiklyje
 
### A5. Laipsniai su racionaliuoju rodikliu
 
- A5.1 Laipsnio su racionaliuoju rodikliu apibrėžimas
- A5.2 Perėjimas tarp laipsnio ir šaknies užrašo
- A5.3 Laipsnio vietos tarp gretimų sveikųjų skaičių nustatymas
- A5.4 Laipsnių palyginimas
- A5.5 Laipsnių savybių įrodymas
- A5.6 Reiškinių su laipsniais pertvarkymas ir prastinimas
 
### A6. Logaritmai
 
- A6.1 Logaritmo apibrėžimas; logaritmo skaičiavimas pagal apibrėžimą
- A6.2 Skaičius e
- A6.3 Dešimtainis ir natūralusis logaritmai
- A6.4 Pagrindinė logaritminė tapatybė
- A6.5 Sandaugos, dalmens ir laipsnio logaritmas
- A6.6 Logaritmų savybių įrodymas
- A6.7 Reiškinių su logaritmais skaičiavimas ir pertvarkymas
 
### A7. Trigonometrinės funkcijos: apibrėžimai ir reikšmės
 
- A7.1 Posūkio kampas ir vienetinis apskritimas
- A7.2 Kampų matavimas radianais; laipsnių ir radianų keitimas
- A7.3 Sinuso, kosinuso ir tangento apibrėžimas; tangentų tiesė
- A7.4 Tikslios sin, cos ir tg reikšmės
- A7.5 Lyginumo formulės
- A7.6 Periodiškumo formulės
- A7.7 Arksinusas, arkkosinusas ir arktangentas: apibrėžimai ir reikšmių sritys
 
### A8. Trigonometrinių reiškinių pertvarkymas
 
- A8.1 Pagrindinė tapatybė sin²α + cos²α = 1 ir 1 + tg²α = 1/cos²α
- A8.2 Sumos ir skirtumo sinuso formulės (su įrodymu)
- A8.3 Sumos ir skirtumo kosinuso formulės (su įrodymu)
- A8.4 Sumos ir skirtumo tangento formulės
- A8.5 Dvigubo kampo formulės
- A8.6 Tapatūs trigonometrinių reiškinių pertvarkiai
 
### A9. Skaičių sekos
 
- A9.1 Skaičių sekos apibrėžimas; baigtinė ir begalinė seka
- A9.2 Seka, nusakyta n-tojo nario formule
- A9.3 Seka, nusakyta rekurentiniu būdu
- A9.4 Kūrybiniai projektiniai uždaviniai (Kocho snaigė, vėžlio ir bėgiko problema)
 
### A10. Aritmetinė progresija
 
- A10.1 Apibrėžimas ir skirtumas; ar seka yra aritmetinė progresija
- A10.2 n-tojo nario formulė ir jos įrodymas
- A10.3 Pirmųjų n narių sumos formulė ir jos įrodymas
- A10.4 Tekstiniai uždaviniai su aritmetine progresija
 
### A11. Geometrinė progresija
 
- A11.1 Apibrėžimas ir vardiklis; ar seka yra geometrinė progresija
- A11.2 n-tojo nario formulė ir jos įrodymas
- A11.3 Pirmųjų n narių sumos formulė ir jos įrodymas
- A11.4 Nykstamosios geometrinės progresijos suma
- A11.5 Periodinės dešimtainės trupmenos užrašymas paprastąja trupmena (0,(9) = 1)
- A11.6 Tekstiniai uždaviniai su geometrine progresija
 
### A12. Funkcijų savybės ir grafikų transformacijos
 
- A12.1 Lyginė ir nelyginė funkcija
- A12.2 Periodinė funkcija
- A12.3 Sudėtinė funkcija
- A12.4 Grafiko postūmis: y = f(x) + a ir y = f(x + a)
- A12.5 Grafiko atspindys: y = −f(x) ir y = f(−x)
- A12.6 Grafiko ištempimas ir suspaudimas: y = a·f(x) ir y = f(ax)
- A12.7 Grafikai y = |f(x)| ir y = f(|x|)
- A12.8 Kelių transformacijų kompozicija
- A12.9 Grafinis lygčių, nelygybių ir sistemų sprendimas
 
### A13. Laipsninė ir šaknies funkcijos
 
- A13.1 Funkcija y = xⁿ, kai n lyginis ir nelyginis
- A13.2 Funkcija y = x⁻ⁿ
- A13.3 Šaknies funkcija y = ⁿ√x
- A13.4 Savybės ir grafikų eskizai
- A13.5 Formulės užrašymas pagal grafiko tašką
- A13.6 Praktinės situacijos
 
### A14. Rodiklinė funkcija
 
- A14.1 Apibrėžimas ir savybės, kai a > 1 ir 0 < a < 1
- A14.2 Funkcija y = eˣ
- A14.3 Grafikas, charakteringi taškai ir transformacijos
- A14.4 Formulės užrašymas pagal grafiko tašką
- A14.5 Praktinės situacijos (augimas ir mažėjimas)
 
### A15. Logaritminė funkcija
 
- A15.1 Apibrėžimas ir savybės, kai a > 1 ir 0 < a < 1
- A15.2 Funkcija y = ln x
- A15.3 Grafikas, charakteringi taškai ir transformacijos
- A15.4 Rodiklinės ir logaritminės funkcijų ryšys
- A15.5 Praktinės situacijos
 
### A16. Trigonometrinės funkcijos ir jų grafikai
 
- A16.1 Funkcija y = sin x: grafikas ir savybės
- A16.2 Funkcija y = cos x: grafikas ir savybės
- A16.3 Funkcija y = tg x: grafikas ir savybės
- A16.4 Apibrėžimo ir reikšmių sritys, lyginumas, periodas, nuliai
- A16.5 Didėjimo ir mažėjimo intervalai, ekstremumai
- A16.6 Funkcijos y = a·f(kx + b) + c savybės ir grafikai
 
### A17. Racionaliosios lygtys
 
- A17.1 Aukštesnio laipsnio lygtys, sprendžiamos skaidant dauginamaisiais
- A17.2 Bikvadratinės lygtys
- A17.3 Trupmeninės racionaliosios lygtys
 
### A18. Iracionaliosios lygtys
 
- A18.1 Lygtys su viena kvadratine šaknimi
- A18.2 Lygtys su dviem šaknimis
- A18.3 Lygtys su aukštesnio laipsnio šaknimis
- A18.4 Sprendinių tikrinimo būtinumas ir pašalinių sprendinių atmetimas
 
### A19. Rodiklinės lygtys
 
- A19.1 Lygtys, suvedamos į bendrą pagrindą
- A19.2 Lygtys, sprendžiamos keitiniu
- A19.3 Lygtys, sprendžiamos logaritmuojant
 
### A20. Logaritminės lygtys
 
- A20.1 Lygtys, sprendžiamos pagal logaritmo apibrėžimą
- A20.2 Lygtys log_a f(x) = log_a g(x)
- A20.3 Lygtys, sprendžiamos taikant logaritmų savybes
- A20.4 Lygtys, sprendžiamos keitiniu
- A20.5 Apibrėžimo sritis ir sprendinių tikrinimas
 
### A21. Lygtys su moduliais
 
- A21.1 Lygtys |f(x)| = a
- A21.2 Lygtys |f(x)| = g(x)
- A21.3 Lygtys su keliais moduliais (intervalų metodas)
 
### A22. Lygčių sistemos
 
- A22.1 Tiesės lygtis ir apskritimo lygtis
- A22.2 Tiesės ir apskritimo bendri taškai
- A22.3 Netiesinių lygčių sistemos su dviem nežinomaisiais
- A22.4 Daugiau nei dviejų lygčių sistemos
- A22.5 Tekstiniai uždaviniai, sprendžiami lygtimis ir sistemomis
 
### A23. Racionaliosios nelygybės
 
- A23.1 Kvadratinės ir aukštesnio laipsnio nelygybės intervalų metodu
- A23.2 Trupmeninės racionaliosios nelygybės
- A23.3 Racionaliųjų nelygybių sistemos
- A23.4 Mišrios lygčių ir nelygybių sistemos
 
### A24. Rodiklinės ir logaritminės nelygybės
 
- A24.1 Rodiklinės nelygybės, suvedamos į bendrą pagrindą
- A24.2 Rodiklinės nelygybės, sprendžiamos keitiniu
- A24.3 Logaritminės nelygybės ir apibrėžimo sritis
- A24.4 Pagrindo įtaka nelygybės ženklui
 
### A25. Nelygybės su moduliais
 
- A25.1 Nelygybės |f(x)| ⋛ a
- A25.2 Nelygybės |f(x)| ⋛ g(x)
 
### A26. Trigonometrinės lygtys
 
- A26.1 Lygtis sin x = a
- A26.2 Lygtis cos x = a
- A26.3 Lygtis tg x = a
- A26.4 Lygtys a·f(kx + b) + c = 0
- A26.5 Lygtys (a·f(x) + b)(c·g(x) + d) = 0
- A26.6 Lygtys, suvedamos į kvadratines keitiniu
- A26.7 Lygtys, sprendžiamos taikant trigonometrines formules
- A26.8 Sprendinių radimas nurodytame intervale
 
### A27. Trigonometrinės nelygybės
 
- A27.1 Nelygybės sin x ⋛ a ir cos x ⋛ a
- A27.2 Nelygybės tg x ⋛ a
- A27.3 Nelygybės a·f(x) + b ⋛ 0
 
### A28. Plokštumos vektoriai
 
- A28.1 Vektoriaus sąvoka; vektorių lygybė, kolinearūs vektoriai
- A28.2 Vektorių sudėtis ir atimtis; daugiakampio taisyklė
- A28.3 Vektoriaus daugyba iš skaičiaus
- A28.4 Veiksmų su vektoriais savybės
- A28.5 Kampas tarp vektorių
- A28.6 Skaliarinė sandauga; vektoriaus kvadratas
 
### A29. Vektoriai koordinačių plokštumoje
 
- A29.1 Vektoriaus koordinatės (pradžios ir pabaigos taškai); taško vietos vektorius
- A29.2 Vienetiniai koordinačių ašių vektoriai
- A29.3 Vektoriaus ilgis (formulė ir jos įrodymas)
- A29.4 Vektorių suma, skirtumas ir daugyba iš skaičiaus koordinatėmis
- A29.5 Skaliarinė sandauga koordinatėmis
- A29.6 Vektorių kolinearumo sąlyga
- A29.7 Vektorių statmenumo sąlyga
 
### A30. Funkcijos riba ir tolydumas
 
- A30.1 Tolydžiosios funkcijos sąvoka
- A30.2 Funkcijos riba, kai x → a
- A30.3 Funkcijos riba, kai x → +∞ ir x → −∞
- A30.4 Ribų savybės (suma, skirtumas, sandauga, dalmuo)
 
### A31. Funkcijos išvestinė
 
- A31.1 Išvestinės taške ir išvestinės funkcijos apibrėžimas
- A31.2 Geometrinė išvestinės prasmė: k = f′(a) = tg α
- A31.3 Liestinės lygtis
- A31.4 Fizikinė išvestinės prasmė (judėjimo uždaviniai)
- A31.5 Sumos, skirtumo ir pastovaus daugiklio išvestinė
- A31.6 Sandaugos išvestinė
- A31.7 Dalmens išvestinė
- A31.8 Sudėtinės funkcijos išvestinė
- A31.9 Laipsninės funkcijos išvestinė
- A31.10 Rodiklinių funkcijų eˣ ir aˣ išvestinės
- A31.11 Logaritminių funkcijų ln x ir log_a x išvestinės
- A31.12 Trigonometrinių funkcijų sin x, cos x, tg x išvestinės
 
### A32. Funkcijos tyrimas išvestine
 
- A32.1 Kritiniai taškai
- A32.2 Didėjimo ir mažėjimo intervalai
- A32.3 Ekstremumo taškai ir ekstremumai
- A32.4 Didžiausia ir mažiausia reikšmė uždarame intervale
- A32.5 Ne aukštesnio kaip ketvirtojo laipsnio daugianario tyrimas ir grafiko eskizas
- A32.6 Optimizavimo uždaviniai uždarame intervale
- A32.7 Optimizavimo uždaviniai atvirame intervale
 
### A33. Pirmykštė funkcija ir neapibrėžtinis integralas
 
- A33.1 Pirmykštės funkcijos apibrėžimas
- A33.2 Neapibrėžtinis integralas
- A33.3 Pagrindinių funkcijų pirmykštės
- A33.4 Sumos ir pastovaus daugiklio pirmykštė
- A33.5 Funkcijos f(ax + b) pirmykštė
- A33.6 Pirmykštė, einanti per nurodytą tašką
 
### A34. Apibrėžtinis integralas ir jo taikymai
 
- A34.1 Kreivinė trapecija ir jos plotas per integralines sumas
- A34.2 Apibrėžtinio integralo apibrėžimas
- A34.3 Apibrėžtinio integralo savybės (tiesiškumas, rėžių sukeitimas, adityvumas)
- A34.4 Niutono–Leibnico formulė
- A34.5 Kreivinės trapecijos ploto skaičiavimas
- A34.6 Figūros, apribotos kelių kreivių, plotas
- A34.7 Sukinio tūrio formulė
- A34.8 Įvairaus konteksto integralų taikymo uždaviniai
 
### A35. Tiesės ir plokštumos erdvėje
 
- A35.1 Stereometrijos aksiomos ir teoremos
- A35.2 Tiesių padėtys erdvėje (sutampa, kertasi, lygiagrečios, prasilenkia)
- A35.3 Plokštumų tarpusavio padėtys
- A35.4 Tiesės ir plokštumos tarpusavio padėtys
- A35.5 Lygiagretumo požymiai
- A35.6 Tiesės ir plokštumos statmenumo požymis
- A35.7 Pasviroji ir jos statmenoji projekcija
- A35.8 Trijų statmenų teorema ir jai atvirkštinė teorema
- A35.9 Stereometrijos brėžinių braižymas
 
### A36. Atstumai ir kampai erdvėje
 
- A36.1 Atstumas nuo taško iki tiesės ir iki plokštumos
- A36.2 Atstumas tarp lygiagrečių tiesių, tiesės ir plokštumos, lygiagrečių plokštumų
- A36.3 Atstumas tarp prasilenkiančių tiesių
- A36.4 Kampas tarp susikertančių tiesių
- A36.5 Kampas tarp prasilenkiančių tiesių
- A36.6 Kampas tarp tiesės ir plokštumos
- A36.7 Dvisienis kampas
 
### A37. Briaunainiai
 
- A37.1 Briaunainių klasifikacija ir sąvokos (šoninis ir visas paviršius, pagrindas, aukštinė, apotema)
- A37.2 Stačioji prizmė ir gretasienis; gretasienio įstrižainė
- A37.3 Taisyklingoji ir netaisyklingoji piramidė
- A37.4 Nupjautinė piramidė
- A37.5 Briaunainių pjūviai (taisyklingosios piramidės, gretasienio per priešingas briaunas, lygiagretūs pagrindui)
- A37.6 Briaunainių paviršiaus plotas
- A37.7 Briaunainių tūris
- A37.8 Atskirų elementų (briaunų, kampų, aukštinių) skaičiavimas
 
### A38. Sukiniai
 
- A38.1 Sukinių klasifikacija ir sąvokos (sudaromoji, aukštinė, spindulys)
- A38.2 Ritinys
- A38.3 Kūgis ir nupjautinis kūgis
- A38.4 Sfera ir rutulys; rutulio nuopjova
- A38.5 Sukinių pjūviai (ašiniai, lygiagretūs pagrindui, rutulio pjūviai)
- A38.6 Sukinių paviršiaus plotas
- A38.7 Sukinių tūris
- A38.8 Sudėtinių erdvinių kūnų uždaviniai
 
### A39. Kombinatorika
 
- A39.1 Kombinatorikos daugybos taisyklė
- A39.2 Kombinatorikos sudėties taisyklė
- A39.3 Kėliniai
- A39.4 Gretiniai
- A39.5 Deriniai
- A39.6 Kėlinių, gretinių ir derinių ryšys; kada kurį taikyti
- A39.7 Niutono binomo formulė
- A39.8 Galimybių medžiai ir lentelės
 
### A40. Tikimybės
 
- A40.1 Klasikinis tikimybinis modelis
- A40.2 Neklasikiniai bandymai
- A40.3 Būtinasis, negalimasis ir priešingas įvykiai
- A40.4 Nesutaikomųjų įvykių tikimybės
- A40.5 Sutaikomųjų įvykių tikimybės
- A40.6 Nepriklausomųjų įvykių tikimybės
- A40.7 Priklausomi įvykiai (grąžintinis ir negrąžintinis ėmimas)
- A40.8 Tikimybių savybių pagrindimas ir įrodymas
- A40.9 Bernulio bandymai ir Bernulio formulė
 
### A41. Atsitiktiniai dydžiai
 
- A41.1 Atsitiktinis dydis ir jo skirstinys
- A41.2 Skirstinio lentelės sudarymas
- A41.3 Matematinė viltis (vidurkis)
- A41.4 Dispersija ir standartinis nuokrypis
- A41.5 Normalusis (Gauso) skirstinys ir jo savybės
- A41.6 Normaliojo skirstinio taikymas realiose situacijose
 
=== TEMŲ SĄRAŠAS PABAIGA ===
 