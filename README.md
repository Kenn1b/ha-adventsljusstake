<img src="https://raw.githubusercontent.com/Kenn1b/kenn1b/main/assets/logo.svg" width="72" align="right" alt="Kenn1b">

# 🕯️ Adventsljusstake för Home Assistant

Ett animerat dashboard-kort som räknar ner till julafton med en adventsljusstake som sköter sig själv.

Kortet finns i två varianter. Båda visar här samma dag, 3:e advent:

| Original | Stilren |
|:--------:|:-------:|
| <img src="skarmbild-original-3advent.png" alt="Originalkortet med röda ljus, granris och julgranskulor" width="400"> | <img src="skarmbild-stilren-3advent.png" alt="Den stilrena varianten med fyra smala ljus" width="400"> |
| Röda ljus, granris, rinnande stearin och julgranskulor | Tunna linjer, en accentfärg och små rörelser |
| [Läs mer](#originalkortet) · [`adventsljusstake.yaml`](adventsljusstake.yaml) | [Läs mer](#stilren-variant) · [`adventsljusstake-stilren.yaml`](adventsljusstake-stilren.yaml) |

Båda räknar ut datumen själva, tänder ett nytt ljus varje advent och börjar om från början till nästa jul.

## Originalkortet

![Adventsljusstaken](skarmbild.png)

Från julafton byts ljusen mot en julgran:

![Julgranen](skarmbild-jul.png)

- **Tänder ett nytt ljus varje adventssöndag** helt automatiskt.
- **Ljusen brinner sakta ner.** Varje ljus krymper från tändningen och är en stump efter tre veckor, så första ljuset är nere på 4:e advent. Lågan följer med ner.
- **Stearin rinner** längs de tända ljusen.
- **Röda ljus och granris med röda bär** runt staken.
- **Nedräkning** till julafton, och vilken dag nästa advent infaller ("2:a advent på söndag").
- **Julafton, juldagarna och nyår:** "God jul" och på nyårsafton "Gott nytt år!" med fyrverkerier.
- **Julgran från den 24 december.** Ljusen byts mot en gran med blinkande ljus, kulor och en stjärna i toppen. Till nästa advent kommer ljusen tillbaka av sig själva.
- **Julgranskulor som gungar** till höger, eller en glimmande stjärna.

## Stilren variant

Vill du ha något lugnare finns samma idé i tunna linjer och en enda accentfärg:

<img src="skarmbild-stilren.png" alt="Den stilrena varianten från 3:e advent till God fortsättning" width="520">

| Period | Kortet visar |
|--------|--------------|
| Till och med 4:e advent | Fyra smala ljus och nedräkning till julafton. Ett ljus till tänds varje advent, och de brinner ner. |
| Efter 4:e advent till 30 december | En gran i konturlinjer, med nedräkning fram till julafton och sedan "God jul" |
| 31 december | "Gott nytt år!" med raketer som flyger upp och exploderar |
| 1 januari | "Gott nytt år!" med tindrande stjärnor, och årtalet |
| Från 2 januari | "God fortsättning" med tindrande stjärnor |

Rörelserna är små: lågorna fladdrar svagt, stjärnan i grantoppen glimmar och stjärnorna efter nyårshälsningen tindrar. På nyårsafton flyger raketerna upp och exploderar:

![Raketerna på nyårsafton](skarmbild-raketer.gif)

## Krav

- [button-card](https://github.com/custom-cards/button-card), som installeras via Marketplace (eller HACS på äldre Home Assistant).

## Filer

| Fil | Innehåll |
|-----|----------|
| [`adventsljusstake.yaml`](adventsljusstake.yaml) | Originalkortet, som alltid visas |
| [`adventsljusstake-conditional.yaml`](adventsljusstake-conditional.yaml) | Originalkortet inslaget i ett villkor, så att det bara visas när ljusstakarna är framme |
| [`adventsljusstake-stilren.yaml`](adventsljusstake-stilren.yaml) | Den stilrena varianten, som alltid visas |
| [`adventsljusstake-stilren-conditional.yaml`](adventsljusstake-stilren-conditional.yaml) | Den stilrena varianten inslagen i samma villkor |
| [`input_boolean.yaml`](input_boolean.yaml) | Hjälparen (växeln) som styr villkoret |
| [`knapp.yaml`](knapp.yaml) | En knapp för att slå på och av växeln från dashboarden |

## Installation

Vill du ha den stilrena varianten använder du filerna med `stilren` i namnet i stället. Stegen är desamma.

### Enkel variant: kortet visas alltid

1. Öppna din dashboard och välj **Redigera** → **Lägg till kort** → **Manuellt**.
2. Klistra in innehållet i [`adventsljusstake.yaml`](adventsljusstake.yaml).
3. Spara.

### Med växel: kortet visas bara när ljusstakarna är framme

1. Skapa hjälparen enligt [`input_boolean.yaml`](input_boolean.yaml). Det går antingen i gränssnittet under **Inställningar** → **Enheter & tjänster** → **Hjälpare** → **Skapa hjälpare** → **Växel**, eller i `configuration.yaml`.
2. Lägg till ett manuellt kort med innehållet i [`adventsljusstake-conditional.yaml`](adventsljusstake-conditional.yaml).
3. Lägg gärna till knappen i [`knapp.yaml`](knapp.yaml) på valfri plats, så kan du slå på kortet när ljusstakarna tas fram och stänga av det efter jul.

Växeln kan även användas i dina automationer, till exempel för att bara tända adventsbelysningen när ljusstakarna är uppe.

## Inställningar

Under `variables` högst upp i koden:

| Variabel | Värden | Beskrivning |
|----------|--------|-------------|
| `motiv` | `kulor` / `stjarna` | Julgranskulor eller en stjärna till höger (bara originalkortet) |
| `stor` | `true` / `false` | Stor text eller kompakt läge |
| `datum` | `''` / t.ex. `'2026-12-31T12:00'` | Provtitta på en annan dag. Lämna tomt för dagens datum (bara den stilrena varianten) |

Kortet har svart bakgrund. Vill du ha en annan ändrar du `background` under `styles` → `card`.

## Så räknas datumen ut

- 4:e advent är söndagen före juldagen, och de andra adventssöndagarna ligger en vecka före varandra.
- Ett ljus tänds kl. 00:00 på sin adventssöndag.
- Brinntiden är tiden mellan 1:a och 4:e advent, alltså 21 dygn.
- Granen visas från julafton (24 december) och så länge kortet är framme efter jul. I den stilrena varianten visas den från dagen efter 4:e advent till och med 30 december.
- Kortet uppdateras när `sun.sun` ändras, vilket sker flera gånger i timmen.
