# xreal

Unity-scripts voor de Xreal AR-bril: objecten verplaatsen, draaien en
schalen met knoppen, en een afbeelding van internet laden.

## Wat het doet

Deze repository bevat losse C#-scripts (MonoBehaviour) voor Unity,
waarmee je in een AR-scène met de Xreal-bril objecten kunt bedienen:

- **Verplaatsen** – een object een stukje in een gekozen richting
  schuiven (links, rechts, omhoog, omlaag, vooruit, achteruit).
- **Naar boven** – een object bij elke druk op de knop een stukje omhoog
  verplaatsen.
- **Draaien** – een object per druk een aantal graden draaien om de
  X-, Y- of Z-as, links- of rechtsom.
- **Schalen** – een object per druk groter of kleiner maken (met
  behoud van verhoudingen).
- **Alles tegelijk** – verplaatsing, rotatie en schaal in één keer
  toepassen.
- **Afbeelding laden** – een afbeelding van een URL downloaden en als
  sprite op een `SpriteRenderer` zetten.

De scripts werken met het Unity Input System: je koppelt een
`InputAction` (bijvoorbeeld een knop op de bril of controller) aan het
script en elke keer dat de actie wordt uitgevoerd, gebeurt de
aanpassing.

## Voor wie / waarvoor

Voor iedereen die in Unity een eenvoudige AR-scène voor de Xreal-bril
bouwt en objecten met knoppen wil kunnen verplaatsen, draaien en
schalen — bijvoorbeeld om een stencil of afbeelding op de juiste plek
en in de juiste grootte in beeld te zetten.

## Gebruik

1. Kopieer de `.cs`-bestanden naar de `Assets`-map van je
   Unity-project.
2. Hang een script aan een GameObject in je scène.
3. Sleep in de Inspector de juiste `InputAction` en het doelobject
   (`targetObject` / `sphere`) in de velden van het script.
4. Stel per script de stapgrootte in (bijvoorbeeld `moveAmount`,
   `rotationAmount` of `scaleAmount`) en, waar van toepassing, de
   richting.

Voor `LoadImageFromURL.cs` vul je de `imageUrl` in en sleep je de
`SpriteRenderer` in het daarvoor bedoelde veld; de afbeelding wordt
bij het starten van de scène geladen.

## Bestanden

| Bestand | Wat het doet |
| --- | --- |
| `VerplaatsInRichting.cs` | Verplaatst een object per druk in een gekozen richting (links, rechts, omhoog, omlaag, vooruit, achteruit) |
| `NaarBovenScript.cs` | Verplaatst een object per druk een stukje omhoog |
| `RotatieAanpassen.cs` | Draait een object per druk om een gekozen as en richting |
| `SchaalAanpassen.cs` | Maakt een object per druk groter of kleiner |
| `TransformAanpassen.cs` | Past verplaatsing, rotatie en schaal in één keer toe |
| `LoadImageFromURL.cs` | Downloadt een afbeelding van een URL en zet die op een `SpriteRenderer` |
| `up.png`, `down.png`, `left.png`, `right.png`, `forward.png`, `backward.png` | Pictogrammen voor richtingsknoppen |
| `bigger.png`, `smaller.png` | Pictogrammen voor groter/kleiner-knoppen |
| `rotate-x.png`, `rotate-z.png` | Pictogrammen voor draaiknoppen |

## Let op

Dit is een verzameling losse scripts en pictogrammen, geen compleet
Unity-project: er zit geen scène, geen projectinstelling en geen
Xreal-SDK in de repository. Welke Xreal-bril en welke SDK-versie
gebruikt worden, staat niet in de repo vermeld.
