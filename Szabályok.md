## Alapok
> [!TIP]
> Fejlesztés előtt nézd meg hogy nem e jött új commit, mert ha mergelve van akkor elösszőr `git pull` és utánna kezdj el fejleszteni.

> [!Warning]
> Ha nem tudod miért úgy van a kód, nem érted a conflicban mi törént, miért úgy van írva, akkor előbb `KÉRDEZZ!`. Másik is dolgozott vele, lehet a funkció már kész van.

## Branchek

### Release branch:

> [!IMPORTANT]
> Ez a healthy branch, amin a kódnak futnia kéne és a build folyamat mindenképp lekéne fusson, ez nem mindig sikerül de igyekezzünk rá. <br />
> Merge: `Release branchről nem mergelünk semerre`

### Main branch:
> [!NOTE]  
> Itt totál széteshet a kód, de jobb lenne ha még menne és gyors debugg, lényegében fejlesztői branch ahonnan mindenki pull-ol.<br />
> Pull requesben Merge: `Release branch <- Main`

### <Saját> branch 
> [!NOTE]  
> Itt fejlesztesz majd ha sikerül, nagyrészt legalábbis, azt minél többször pushold, mert a többiek is akkor tudnak jól fejleszteni.<br />
> Pull requesben Merge: `Main <- <Saját> branch`

## Közérdekű infók:
> [!Note]
> Nincs JUnit használat a programban, a teszteket saját kezűleg írjuk.