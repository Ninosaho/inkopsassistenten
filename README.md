# Inköpsassistenten

På många inköpsavdelningar är det inte systemen som är problemet, utan att ingen riktigt vet
vem som ansvarar för vad. Två personer tror att de äger samma beslut, en viktig lista ligger i
någons egen OneDrive, en delad e-postlåda får hundratals mejl i veckan utan att någon bevakar
den, och det tar veckor att få behörighet att beställa.

## Bakgrund

En chef på ett stort företag frågade om jag kunde bygga en AI-agent, eller se över hur
IT-upplägget på inköp fungerar, eftersom det ofta är oklart vem som ansvarar för vad. Jag tog
mig an uppgiften, och det här är en första liten demo av hur en lösning skulle kunna se ut.

Demon gör ansvaret synligt och gör det lättare att hitta rätt person. Den bygger på ett påhittat
företag, Ninos AB, med en avdelning för indirekt inköp. Inga uppgifter kommer från företaget
som ställde frågan.

*Ninos Aho, data- och systemvetenskap vid Stockholms universitet.
Byggt genom vibe coding med Claude.*

![Assistenten och sammanfattningen av brister](docs/skarmbild.png)

## Vad den gör

**Ansvarskarta.** Varje arbetsuppgift på inköp, i vilket system den görs och vem som äger
beslutet, utför arbetet, tillfrågas och informeras. Det är samma upplägg som en RACI-matris,
men med vanliga ord. Allt går att ändra direkt på sidan.

**Automatisk kontroll.** Sidan kontrollerar kartan mot några enkla regler:

- varje uppgift ska ha exakt en som äger beslutet
- varje uppgift ska ha minst en som utför arbetet
- varje system ska ha en systemägare och en förvaltare
- ingen ska äga eller utföra fem uppgifter eller fler

Bristerna sorteras i fyra problemområden: oklart vem som äger vad, Excel och mappar, svårt att
veta vem man frågar, och behörigheter och åtkomst.

![Bristerna sorterade per problemområde](docs/brister.png)

**AI-assistent.** Man kan fråga till exempel *"Vem bevakar inkop@-brevlådan?"* eller
*"Hur får jag behörighet att beställa i e-handeln?"*. Assistenten är en AI-agent med verktyg:
den söker i ansvarskartan, slår upp personer, system och brister, och visar vad den har slagit
upp. Den svarar bara utifrån det som står i kartan och säger till när ingen äger frågan, i stället
för att gissa.

## Köra den

Allt finns i en enda fil, `index.html`. Öppna den i en webbläsare.

AI-assistenten fungerar när sidan körs som artefakt i Claude. Öppnas filen någon annanstans
svarar assistenten med en enkel sökning i kartan i stället, och ändringar sparas inte mellan
besöken.

## Anpassa den

Exempeldatan ligger överst i skriptet i `index.html`, i objektet `DEMO`: personer, system och
uppgifter med roller. Byt ut den mot en verklig kartläggning, så räknas bristerna ut automatiskt.

## Tanken bakom

Demon är tänkt som sista steget i en kartläggning:

1. Intervjua personerna på avdelningen om vilka uppgifter och system som finns och vem som gör vad.
2. Lägg in svaren i ansvarskartan och låt sidan visa var ansvaret saknas, krockar eller hänger på en person.
3. Bestäm ägare för det som saknar, och låt assistenten göra kunskapen lätt att hitta.

Alla personer, system och problem i demon är påhittade.
