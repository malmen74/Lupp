# Lupp

Ett förstoringsglas för Windows med mässingsram, handtag och en skarp mitt för läsning. Längs kanten simulerar linsen distorsion, oskärpa, färgspridning och ljusreflexer.

## Kom igång

Hämta **Lupp.exe** från [senaste utgåvan](https://github.com/malmen74/Lupp/releases/latest) och öppna filen. Programmet kräver Windows 10 version 2004 eller senare eller Windows 11 med .NET Framework 4.8. Ingen installation av Lupp behövs.

Dra i handtaget med vänster musknapp. Använd scrollhjulet för att förstora texten. Om du vill se fler ord på samma gång håller du ned Ctrl och scrollar uppåt. Då växer linsen kring samma mittpunkt medan texten behåller sin storlek.

| Kontroll | Funktion |
| --- | --- |
| Scrollhjul eller + och − | Ändra förstoringen mellan 1× och 8× |
| Shift + scrollhjul | Zooma ut ända till 0,5× |
| Ctrl + scrollhjul | Ändra luppens storlek mellan 60 och 200 % |
| 0 | Återställ till 2× |
| Ctrl + 0 | Återställ luppens storlek |
| G | Slå av eller på optiska effekter |
| Högerklick | Öppna menyn |
| Rött × på handtaget eller Esc | Avsluta |

Lupp läser skärmområdet i minnet och sparar eller skickar inga skärmbilder. Innehåll som är skyddat mot skärminspelning kan visas som en tom yta.

## Rektangulärt läge

Vrid hylsan nedåt förbi **Bild** till **Ruta**, eller tryck **R**. Flytta rutan genom att dra i bilden eller zoomvärdet. Dra i hörnen för att anpassa bredd och höjd kring mitten. Hela ytan innanför ramen används.

- **Text** eller **Ctrl + C** läser och kopierar texten med OCR.
- **Bild** eller **Ctrl + Shift + C** kopierar bilden i originalupplösning utan ram och panel.
- **Lupp** eller **R** återställer den runda luppen. **×** avslutar programmet.

## Vridreglage och skärmklipp

Håll ned vänster musknapp på den räfflade hylsan och dra tvärs över handtaget. Från mittläget väljer du OCR genom att dra uppåt och skärmklipp genom att dra nedåt. Släpp när önskad text står vid den fasta pilen. Ett klick utan drag återställer vanlig förstoring.

I bildläget visas en gul ram. Dra i hörnen för att passa in motivet. Klicka på **Klipp** eller tryck **Ctrl + C** för att kopiera området i skärmens ursprungliga upplösning, utan linseffekter och ram. Klistra in med **Ctrl + V**. **S** växlar bildläget. Håll ned **Shift** och scrolla nedåt för att få med mer av skärmen.

## Kopiera text med OCR

Vrid reglaget uppåt eller tryck på **O**. Flytta luppen så att texten hamnar i rutan. Dra i ett hörn för att ändra rutans bredd och höjd kring mitten. De optiska effekterna pausas medan du markerar.

Tryck på **Kopiera** eller **Ctrl + C** när luppen har fokus. Vänta på meddelandet **Text kopierad** och klistra in med **Ctrl + V**. Tryck på **O** igen för att återgå till vanlig förstoring. Om ingen text hittas behålls det tidigare urklippet.

Windows läser texten lokalt med ett installerat OCR-språk. Vid problem, kontrollera språkfunktionerna i Windows och prova att få med hela textraden. Öka gärna luppens storlek med Ctrl + scroll och minska förstoringen för att få plats med mer text. Kontrollera alltid siffror och specialtecken efter inklistring.

## Bygg från källkod

Öppna **Lupp.csproj** i Visual Studio 2022 med utvecklingsverktygen för .NET Framework 4.8. Källfilerna **Lupp.cs.txt** och **Ocr.cs.txt** ingår uttryckligen i projektet för att undvika automatisk kompilering i ett överordnat .NET-projekt.

Kör följande i Developer PowerShell för Visual Studio.

```powershell
msbuild Lupp.csproj /p:Configuration=Release
Start-Process .\bin\Release\Lupp.exe -ArgumentList '--test' -Wait -PassThru
Start-Process .\bin\Release\Lupp.exe -ArgumentList '--ocr-test' -Wait -PassThru
Start-Process .\bin\Release\Lupp.exe -ArgumentList '--smoke' -Wait -PassThru
```

Det första testet kontrollerar bildbehandlingen med syntetiska bilder. Det andra testar textigenkänningen med ett installerat OCR-språk. Det tredje öppnar luppen kort på skrivbordet och testar storleksändring, drag och avslutning. Returkod 0 betyder att testet lyckades.
