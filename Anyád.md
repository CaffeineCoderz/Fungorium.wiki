```java
public static void getUserInput() {
    Logger log = Logger.getLogger("TestLogger");
    Tests tests = new Tests();

    while (true) {
        displayTests();
        log.askQ("Enter the test case number (or 50 to exit):", false);

        // Use Logger to get input
        String input = log.askQ("", true);

        // Validate input
        if (!input.matches("\\d+")) {
            log.askQ("Invalid input. Please enter a valid test case number.", false);
            continue;
        }

        int testCase = Integer.parseInt(input);

        if (testCase == 50) {
            log.askQ("Exiting test runner.", false);
            break;
        }

        log.askQ("Running test case: " + testCase, false);

        // Reset and setup before each test
        tests.reset();
        tests.setup();

        // Execute the specific test case
        switch (testCase) {
            case 1:
                tests.growBodyDefTektonSuccess();
                break;
            case 2:
                tests.growThreadOneThreadTektonSuccess();
                break;
            case 3:
                tests.growThreadDefTekton();
                break;
            case 4:
                tests.insectMoveToNewTektonSuccess();
                break;
            case 5:
                tests.sporulateSuccess();
                break;
            case 6:
                tests.disableCutSporeConsumed();
                break;
            case 7:
                tests.slowSporeConsumed();
                break;
            case 8:
                tests.insectCutThreadWhileNoCutAbility();
                break;
            case 9:
                tests.growBodyOnlyThreadTekton();
                break;
            case 10:
                tests.insectCutThread();
                break;
            case 11:
                tests.speedSporeConsumed();
                break;
            case 12:
                tests.insectMoveWhileStunned();
                break;
            case 15:
                tests.growThreadDecomposingTektor();
                break;
            case 16:
                tests.insectMoveSuccess();
                break;
            case 17:
                tests.stunSporeConsumed();
                break;
            case 19:
                tests.sporulateFurther();
                break;
            default:
                log.askQ("Invalid test case number.", false);
                break;
        }
    }
}
```

```
=================Enter the test case number (or 50 to exit):
6
Running test case: 6
Test environment reset.
Fungorium szimuláció elindult!
Tekton initialized: tektonTypes.Tekton@6bc7c054
DecreasingTekton initialized: tektonTypes.DecreasingTekton@7d4991ad
Spores added to Tekton: 3
Insect added to Tekton: false
--> neighbours.add(neighbour)
<-- neighbours.add(neighbour)
Returned: true
 (class java.lang.Boolean)Neighbor Tekton added: 1
Thread and body added to Tekton.
FungusSpecies initialized.
Running test: disableCutSporeConsumed
--> addScore(s.getNutValue())
<-- addScore(s.getNutValue())
No return value--> s.consume(this)
          --> insect.disableCut()
          <-- insect.disableCut()
No return value          --> absorbed()
                    --> myTekton.removeSpore(this)
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "tektonTypes.Tekton.removeSpore(sporeTypes.Spore)" because "this.myTekton" is null     
        at sporeTypes.Spore.absorbed(Spore.java:57)
        at sporeTypes.DisableCutSpore.consume(DisableCutSpore.java:23)
        at insect.Insect.consumeSpore(Insect.java:179)
        at test.Tests.disableCutSporeConsumed(Tests.java:353)
        at test.Tests.getUserInput(Tests.java:173)
        at test.Tests.main(Tests.java:507)
```