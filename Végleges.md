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
1. `growBodyDefTektonSuccess` spore absortion kellene a removespore helyett, Add Body for species hianya
2. `growThreadOneThreadTektonSuccess`
3. `growThreadDefTekton`
4. `insectMoveToNewTektonSuccess`
5. `sporulateSuccess`
6. ✅`disableCutSporeConsumed`SZ(absorbed hiany)
7. ✅`slowSporeConsumed` SZ(absorbed hiany)
8. `insectCutThreadWhileNoCutAbility`
9. `growBodyOnlyThreadTekton`
10. `insectCutThread`
11. ✅`speedSporeConsumed` SZ(absorbed hiany)
12. `insectMoveWhileStunned`
13. `growThreadDecomposingTektor`
14. ✅`insectMoveSuccess`
15. ✅`stunSporeConsumed` SZ(absorbed hiany)
16. ✅ SZAKJL `sporulateFurther`
17. ✅ SZAKJL `TektonBreak`


Osztályok:
1.  `Fungusbody` K A J L
2.  ✅ `FungusSpecies` K A J L    
> Mador: GrowTheadben a fungus body beállítás hiányzik később lehet problem lesz
> Absorbed problem: growBody függvényben a spora törlésnél nem az absorbedot hívjuk meg hanem a removesporet
```
for (Integer i = 0; i < atleast; i++) {
                log.stepIn("thread.getTekton().removeSpore()");
                thread.getTekton().removeSpore();
                log.stepOut("thread.getTekton().removeSpore()", null);
            }
```
> destoryBody fv: destroyThread törli a messzebbi fungusbodyhoz tartozó threadeket is
3.  `FungusThread` 
4.  ✅ `Insect` K, L, A, J  Csomos
5.  ✅ `InsectEffect` (L)  Csomos
6.  `Spore` Csomos
7.  `DisableCutSpore` Csomos
8.  `FastSpore` Csomos
9.  `SlowSpore` Csomos
10. `StunSpore` Csomos
11. `Tekton` L
12. `DecreasingTekton` L Mador
13. `DecomposingTekton` K, J L  Mador
14. ✅ `OneThreadTekton` K, A, J, L
15. ✅ `OnlyThreadTekton` K, A, J, L
16. ✅ `Logger` K, A, J, L
17. `RandomGenerator`
18. ✅ `Icontrol` J, Sz

