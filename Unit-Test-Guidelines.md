### Source Code Separation
   - Keep test classes separate from the main source code.
      - For logic related test, place them in the "app\src\test\java\com\example\sleep_application" (test) directory.
      - For UI interaction behaviour test, place them in the "app\src\androidTest\java\com\example\sleep_application" (androidTest) directory.
   - This separation ensures that test code doesn't accidentally run in the production environment.

### Package Naming Convention
   - Match the package of the test class with the package of the source class.

### Test Case Naming
   - Choose descriptive and meaningful test names.
   - A test name should convey the action being tested and the expected outcome.
   - Avoid vague names, be detail with expected result.

### Test Behavior and Expectations
   - Focus on testing the behavior of individual units of code.
   - Verify whether the expected output of a method matches the actual one.
   - Check if function calls made inside the method occur the desired number of times.
   - Avoid testing code that is not part of the method under test.


# Generate unit test template in Android Studio

### Gradle dependencies
You need these inside the gradle file (build.gradle.kts) dependencies, otherwise it could not run the fragments.\
``androidTestImplementation("androidx.test:core:1.5.0") // Core library``\
``androidTestImplementation("androidx.test:runner:1.5.2") // AndroidJUnitRunner and JUnit Rules``\
``androidTestImplementation("androidx.test:rules:1.5.0")``\
``androidTestImplementation("androidx.test.espresso:espresso-core:3.5.1") // Espresso dependencies``\
``androidTestImplementation("androidx.test.espresso:espresso-intents:3.5.1")``\
``androidTestImplementation("androidx.test.ext:junit:1.1.5")``\
``debugImplementation("androidx.fragment:fragment-testing:1.6.2")``\
``testImplementation("junit:junit:4.13.2")``

1. Right click on the method/class you want to test
2. Select Generate -> Test.
3. Make sure the generated test file is in the correct folder.
4. Import correct Unit test library, refer to sample unit test SleepTrackingFragmentTest.java file.
5. Setup fragment for testing, write logic for testing.
6. Assert the values.
7. Run the test.