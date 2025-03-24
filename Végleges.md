# Ellenőrzés
> [!Note]
> ### Jelmagyarázat: 
> 1. `Sz` - szekvencia alapján jó
> 2. `K` - Konstruktor jó (Statikus diagram alapján) 
> 3. `A` - attribúmok jók (Statikus diagram alapján) 
> 4. `F` - függvények jók (Statikus diagram alapján meg van e mind)
> 5. `J` - Javadoc kommentek helyesek (Függvény alapján)
> 6. `L` - Jók a logok

Tesztesetek:
1. `growBodyDefTektonSuccess`
2. `growThreadOneThreadTektonSuccess`
3. `growThreadDefTekton`
4. `insectMoveToNewTektonSuccess`
5. `sporulateSuccess`
6. `disableCutSporeConsumed`
7. `slowSporeConsumed`
8. `insectCutThreadWhileNoCutAbility`
9. `growBodyOnlyThreadTekton`
10. `insectCutThread`
11. `speedSporeConsumed`
12. `insectMoveWhileStunned`
13. `growThreadDecomposingTektor`
14. `insectMoveSuccess`
15. `stunSporeConsumed`
16. `sporulateFurther`
17. `TektonBreak`


Osztályok:
1.  `Fungusbody` L
2.  `FungusSpecies`
3.  `FungusThread`
4.  `Insect`
5.  `InsectEffect`
6.  `Spore`
7.  `DisableCutSpore`
8.  `FastSpore`
9.  `SlowSpore`
10. `StunSpore`
11. `Tekton` L
12. `DecreasingTekton` L 
13. `DecomposingTekton` L 
14. `OneThreadTekton` L 
15. `OnlyThreadTekton` L
16. ✅ `Logger` Sz, K, A, F, J, L
17. `RandomGenerator`


> [!Important]
> Test.java
>