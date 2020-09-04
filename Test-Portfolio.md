# Testing framework in use
* Cypress (https://www.cypress.io/)
* Jest (https://jestjs.io/en/)

Which framework to use depends mostly on what is being tested, as the frameworks have different strengths and weaknesses, for example true e2e tests can only be written using Cypress, whereas the overhead in running a Cypress test would make the framework unsuitable for traditional Unit tests.

# Test classification

One of the advantages of automated tests is to provide the developer with feedback regarding the possibility of regression bugs caused by the code change. Ideally the feedback loop should be kept as short as possible.  However, some tests require an extensive amount of set-up (e.g. all Cypress tests), resulting in a prolonged execution time, negatively impacting developer productivity. Evidently a balance need to be found between feedback time and developer productivity.  To this end we divide our tests into 2 main categories:
1. Slow Tests - these will run during the nightly build
2. Fast Tests - these will run during development and continuous build

What is fast & what is slow? It is difficult to give an exact number for the speed for an individual test, and there are several factors influencing this.  For one the test framework used.
Tests executed by the Cypress framework are ALWAYS slow.  Jest tests can be either.
Another factor influencing test speed is whether architectural boundaries are crossed during the execution of the test.  With this I mean:
1. Accessing the filesystem
2. Accessing the DB
3. Accessing the network
Tests where this happens are most likely slow tests.These boundaries, however could be mocked, thus increasing execution speed and making the test fast.

As a general heuristic, the entire test suite of Fast tests (2) should run through in the seconds range, whereas the Slow test suite can take up to several minutes. Obviously this also depends on the size of the test suite, as well as the speed of the individual tests. When the developer team is of the opinion that the fast tests take too long, an alternative set-up can be discussed.

# Test structure
1. Setup: Put the overall test system in the state needed to run the test.
2. Execution: Trigger/drive the system to perform the target behavior and capture all output, such as return values and output parameters. This step is usually very simple.
3. Validation: Ensure the results of the test are correct. These results may include explicit outputs captured during execution or state changes in the system.
4. Cleanup: Restore the overall test system to the pre-test state. This restoration permits another test to execute immediately after this one.

# When to write tests
* When implementing a story ticket, start out with writing a fast Unit test.  Cover the happy path as well as edge cases. If a story covers a more complicated UI interaction, write a Cypress e2e test.
* When implementing a bug ticket, try to write a test first that covers the bug.  Then fix it.
* When implementing refactoring tickets. try and make sure that the core to be refactored is covered by tests.

# Things to test
1. Use-cases: proper e2e Tests (Using Cypress, therefore SLOW)
* https://docs.cypress.io/guides/references/best-practices.html
2. Functional logic (mostly Jest - traditional Unit tests, most likely FAST)
* Prefer state testing over interaction testing
* Aim for full branch coverage
* Test happy path and edge cases (for each branch) 
3. Communication across architectural boundaries (Jest & Cypress - lets call these integration tests - SLOW)
4. The Presentation layer. Using cypress and/or snapshot testing (i.e. DOM structure 6 attributes. Can be either SLOW or FAST)

Note that there may be some overlap in these (i.e. e2e Tests generally test 3 & 4 as well). A developer should aim to cover most cases using FAST (Unit/snapshot) tests. If a SLOW test spots an error and there's no FAST test failing, you need to write a FAST test if possible.

# Some things to avoid when writing tests
1. Having test cases depend on system state manipulated from previously executed test cases (i.e., you should always start a unit test from a known and pre-configured state).
2. Testing implementation details.
3. Testing third-party libraries or components.
