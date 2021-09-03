## How to run the test and show jaCoCo report (in command line)
1. change to the directory where build.gradle is
2. run `gradle test` to run every test file in the project.
3. run `gradle jacocoTestReport` to generate the code coverage report (find the report in ..\build\reports\jacoco\test\html\index.html)

## Report
![Imgur](https://i.imgur.com/2DptNFU.jpg)

The test coverage is 100% for every class except `Main.java`