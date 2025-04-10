# Miket kell megcsinálni:

> **CommandProcessor **osztály gpt-vel elkezdtem de még finomítgatni kell
> **MultiplyInsect **osztály (változtatások miatt)
> **FeedThread **osztály (változtatások miatt)

> **compile**.sh változás: commands osztály compileolása, többi automatán  történik
> **test**.sh változtatás: commands osztály compileolása, többi automatán  történik

> statikus diagram kibővítése és javítása
> Új szekvenciák
  1. Rovarosztódás
  2. Fonal életben tartó tekton működése
  3. Grow thread javítása (új fajta megoldás miatt)
  4. Elrágott fonal nem pusztul el azonnal(Fonaltípus függő idő--> Híd fonál pusztuljon el egyből, tektonon lévő maradjon X körig életben)
  5. Fonal bénult rovart eszik
  6. Tekton törés átdolgozás(Rovar meghal nem át rakódik)
  7. Insect move javítás (Levezetni, hogy hogyan dönti el, hogy melyik tektonra lép. Pl híd átkelés)
>Új Metódusok összegyűjtése, Változó metódusok leírása
>Interfész leírása: Input Output alapú tesztelés
>Parancsok megalkotása
>Kimenet és Bemenet formátum
>Összes Use-Case összegyűjtése
> Tesztelési Terv
>Tesztelést támogató segéd- és fordítóprogramok specifikálása


### Ezeket csak itthagyom

```java
sporeNames = tekton.getSpores().stream()
                    .map(spore -> {
                        String sporeName = createdObjects.entrySet().stream()
                                .filter(entry -> entry.getValue() == spore)
                                .map(Map.Entry::getKey)
                                .findFirst()
                                .orElse("N/A");
                        String sporeType = spore.getClass().getSimpleName();
                        return sporeType + "(" + sporeName + ")";
                    })
                    .toList()
                    .toString();


public void processSporulateCommand(String[] parts) {
    String name = parts[1];

    if (!createdObjects.containsKey(name)) {
        System.out.println("Hiba: Nem létezik ilyen nevű objektum: " + name);
        return;
    }

    Object obj = createdObjects.get(name);
    if (obj instanceof FungusBody) {
        FungusBody body = (FungusBody) obj;
        body.sporulate();

        // Hozzáadjuk a spórákat a createdObjects-hez
        int sporeIndex = 1;
        for (Spore spore : body.getSpores()) {
            String sporeName = name + "_spore" + sporeIndex++;
            createdObjects.put(sporeName, spore);
            System.out.println("Spóra létrehozva: " + sporeName);
        }
    } else {
        System.out.println("Hiba: Nem lehet sporulálni ezt az objektumot: " + name);
    }
}

```