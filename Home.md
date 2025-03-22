# Szabályok

## Branchek

### Release branch:
Ez a healthy branch, amin a kódnak futnia kéne és a build folyamat mindenképp lekéne fusson, ez nem mindig sikerül de igyekezzünk rá.
Merge: `Release branchről nem mergelünk semerre`

### Main branch:
Itt totál széteshet a kód, de jobb lenne ha még menne és gyors debugg, lényegében fejlesztői branch ahonnan mindenki pull-ol.
Pull requesben Merge: `Release branch <- Main`

### <Saját> branch 
Itt fejlesztesz majd ha sikerül, nagyrészt legalábbis, azt minél többször pushold, mert a többiek is akkor tudnak jól fejleszteni.
Pull requesben Merge: `Main <- <Saját> branch`

