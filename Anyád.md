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
