<p align="center">
  <img src=".github/icon.png" width="128" height="128" alt="Filurs appikon: en räv som tittar upp bakom en mapp">
</p>

<h1 align="center">Filur</h1>

<p align="center">
  En snabb filhanterare för Mac, med flera paneler, flikar och kortkommandon för allt.<br>
  <a href="https://github.com/huglab-dev/Filur-app/releases/latest"><b>Ladda ner senaste versionen</b></a>
</p>

---

<p align="center">
  <img src=".github/screenshot.png" width="900" alt="Filur med två paneler sida vid sida: en projektmapp med git-status till vänster och Dokument till höger, med flikar, mappstorlekar och färgade filikoner">
</p>

Filur är skriven för macOS med AppKit, och det tunga arbetet (mappläsning, sortering, sökning, mappstorlekar och git-status) görs av en kärna i Rust. Stora mappar öppnas direkt, och gränssnittet är på svenska.

Det här repot innehåller färdiga versioner av appen. Källkoden ligger inte här.

## Det här kan Filur

<p align="center">
  <img src=".github/features.png" width="900" alt="Filurs funktioner: flikar, en till sex paneler, kopiera och flytta med F5 och F6, Hyllan och Regler. Kortkommandon: Snabböppna ⌘P, Sök i filer ⇧⌘F, Jämför och synka ⌥⌘K, Döp om flera ⌃⌘R, Diskanvändning ⌥⌘U och Arkiv som mappar med Retur">
</p>

**Paneler och flikar**
- En till sex paneler sida vid sida, var och en med egna flikar. Dra flikar mellan paneler, eller dra en panel till flikraden.
- Kopiera och flytta till nästa panel med F5 och F6, som i en klassisk tvåpanelshanterare.
- Länkat läge, där panelerna följer varandra.
- Spara en uppsättning paneler och mappar som en arbetsyta i sidofältet och öppna den igen med ett klick.

**Visa och hitta**
- Lista, ikoner, kolumner och träd.
- Snabböppna (⌘P) söker bland filer, mappar och kommandon och kommer ihåg vad du brukar öppna. Sök i filer med ⇧⌘F.
- Förhandsvisningspanel och Snabbtitt.
- Mappstorlekar och diskanvändning, och git-gren och git-status direkt i listan.

**Arbeta med filer**
- Klipp ut, kopiera och klistra in mellan mappar. Allt går att ångra, också flytt till papperskorgen.
- Döp om många filer på en gång.
- Jämför två mappar, visa bara skillnaderna och synka dem.
- Zip, tar, 7z och liknande arkiv öppnas som vanliga mappar. Packa upp och komprimera från högerklicksmenyn.
- iCloud Drive och OneDrive syns i sidofältet.

**Hjälpare som följer med**
- **Hyllan:** ett tillfälligt ställe att lägga filer på medan du drar. Skaka pekaren under ett drag så dyker den upp.
- **Filur Menyrad:** fäst Hämtade filer och andra mappar i menyraden och bläddra i dem utan att öppna Filur.
- **Regler:** sortera mappar automatiskt, till exempel Hämtade filer efter filtyp.

Alla tre går att slå av och på under Inställningar.

**Utseende**
- Flera teman, bland annat Skiffer, One Half och Catppuccin, i ljust och mörkt.
- Egna filikoner för vanliga filtyper.

## Krav

- macOS 15 Sequoia eller senare
- Apple Silicon eller Intel

## Installera

1. Ladda ner `Filur.zip` från [senaste releasen](https://github.com/huglab-dev/Filur-app/releases/latest).
2. Packa upp och flytta `Filur.app` till mappen Program.
3. Öppna Filur.

Filur är inte notariserad av Apple, så första gången säger macOS att appen inte kan öppnas. Gör så här:

1. Öppna **Systeminställningar → Integritet och säkerhet**.
2. Scrolla ner till meddelandet om Filur och klicka på **Öppna ändå**.
3. Bekräfta.

Det behövs bara en gång. Filur letar efter uppdateringar en gång per dygn och installerar dem själv, och de behöver inget nytt godkännande. Automatiska uppdateringar stängs av under Inställningar → Allmänt.

## Kortkommandon i urval

| Funktion | Kortkommando |
|---|---|
| Ny flik, stäng flik, byt flik | ⌘T, ⌘W, ⌘1–⌘9 |
| En, två eller tre paneler | ⌥⌘1–3 |
| Kopiera eller flytta till andra panelen | F5, F6 |
| Länkat läge | ⌘L |
| Snabböppna, sök i filer | ⌘P, ⇧⌘F |
| Förhandsvisning, Snabbtitt | ⇧⌘P, mellanslag |
| Döp om flera | ⌃⌘R |
| Jämför mappar, synka | ⌥⌘K, ⌥⌘Y |
| Mappstorlekar, diskanvändning | ⌥⌘S, ⌥⌘U |
| Ångra, gör om | ⌘Z, ⇧⌘Z |

Alla kommandon finns också i Snabböppna: skriv vad du vill göra.

## Problem och förslag

Hittar du en bugg eller saknar något? Skriv en [issue](https://github.com/huglab-dev/Filur-app/issues). Ta gärna med Filurs version (Filur → Om Filur) och macOS-versionen.
