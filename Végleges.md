# Ellenőrzés
> [!Note]
> ### Jelmagyarázat: 
> 1. `Sz` - szekvencia alapján jó
> 2. `K` - Konstruktor jó (Statikus diagram alapján) 
> 3. `A` - attribúmok jók (Statikus diagram alapján) 
> 4. `J` - Javadoc kommentek helyesek (Függvény alapján)
> 5. `L` - Jók a logok


> [!Important]
> Test.java
> Tesztesetek:
1. ✅`growBodyDefTektonSuccess` Add Body for species hianya kulonben SZ
2. `growThreadOneThreadTektonSuccess` nem kéne a fungusbodyhoz is hozzáadni a thredeket mint szekvencia diagramm alapján? | illetve hol állítjuk be hogy canGrowThread | és miért van yes esetén is valami?
3. `growThreadDefTekton`
4. `insectMoveToNewTektonSuccess` (Ilyen szekvencia nincs jelenleg)
5. ✅`sporulateSuccess`
6. ✅`disableCutSporeConsumed`SZ(absorbed hiany diagrammon)
7. ✅`slowSporeConsumed` SZ(absorbed hiany diagrammon)
8. `insectCutThreadWhileNoCutAbility`
9. ✅`growBodyOnlyThreadTekton`
10. `insectCutThread`
11. ✅`speedSporeConsumed` SZ(absorbed hiany diagrammon)
12. `insectMoveWhileStunned`
13. `growThreadDecomposingTektor`
14. ✅`insectMoveSuccess`
15. ✅`stunSporeConsumed` SZ(absorbed hiany diagrammon)
16. ✅ SZAKJL `sporulateFurther`
17. ✅ SZAKJL `TektonBreak`


Osztályok:
1.  `Fungusbody` K A J L
2.  ✅ `FungusSpecies` K A J L    
> Mador: GrowTheadben a fungus body beállítás hiányzik később lehet problem lesz
> destoryBody fv: destroyThread törli a messzebbi fungusbodyhoz tartozó threadeket is
3.  ✅ `FungusThread` K A J L
4.  ✅ `Insect` K, L, A, J  
5.  ✅ `InsectEffect` J  
6.  ✅ `Spore` K, L, J, A   
7.  ✅ `DisableCutSpore` K, L, J, A 
8.  ✅ `FastSpore` K, L, J, A 
9.  ✅ `SlowSpore` K, L, J, A 
10. ✅ `StunSpore` K, L, J, A 
11. `Tekton` L
12. ✅ `DecreasingTekton` K, A, J, L
13. ✅ `DecomposingTekton` K, A, J, L
14. ✅ `OneThreadTekton` K, A, J, L
15. ✅ `OnlyThreadTekton` K, A, J, L
16. ✅ `Logger` K, A, J, L
17. `RandomGenerator` (Ezt jelenleg nem használjuk sehol, tekton törésnél és a spórák fajtáinak kiosztásánál lenne jó) Csomos
18. ✅ `Icontrol` J, Sz

