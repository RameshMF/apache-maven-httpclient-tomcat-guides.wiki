## Running a Single Test
To run single test using maven through command line

```
mvn test
```
## Running a Multiple Test
To run multiple tests using maven through command line
```
mvn -Dtest=TestCase1,TestCase2,TestCase3 test
```
Or

And you may use multiple names/patterns, separated by commas:
```
mvn -Dtest=TestSquare,TestCi*le test
```

## Running a Set of Methods in a Single Test Class

As of Surefire 2.7.3, you can also run only a subset of the tests in a test class.

You should use the following syntax:
```
mvn -Dtest=TestCircle#mytest test
```
You can use patterns too
```
mvn -Dtest=TestCircle#test* test
```
Since of Surefire Plugin 2.19 you can select multiple methods (JUnit 4, JUnit 4.7+ and TestNG):
```
mvn -Dtest=TestCircle#testOne+testTwo test
```
Note this feature was available in JUnit 4 provider only since of Surefire Plugin 2.12.1.

