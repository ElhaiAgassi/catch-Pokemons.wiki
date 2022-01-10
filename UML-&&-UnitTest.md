# UML
![alt](https://www.plantuml.com/plantuml/png/TLHDJnmz3BxFhzZZ-whYKCvL1HGLKQdLIhJdo2Hc9yma6JcPBLlWlzTnilF1qilQZ-tOZpzcBs82IgFh6zr3Z9jhUqCmjC_DsSO7Wv4bcfr8fviFcxsAzW_-zp-hEAixJ0hwNkq5PSrw9UzKU50vqUG8OphrI0AdIv0n4Z21AOZGXJsUu19SadoBmKi339KY74WfzhqsjJtnNVQxa1lSPS3IsCSk9W9MhN-GbzRRfDH4JI85zG6CUg3Wr2EN4bC49f72mj06IXYJ6Y2LLxf5tLc_KoJmvzsscD4df6smFWbUCvusKjXbnf7qWhVJXJ7_4jEAB0SOihW-QI9y3NHRgeo3WSHa1EIOs4AQnhqzSaujtZdU63Uock2lsyp4yOAVgZna2K-2MGeUUZWWiN8FkjjH6BrXi0qTtdDELYzZcmss0zsEh7rfWHnuWvGdgA4lZDn1pS0G_EOKO4QAaq7slu2mGvzcE7195_mYG8w6PsXmjbsDAHs3QFJBXhy3jxWjMPxPdPTwNhDMYXc9UeKnNKxr7IJT2e7pcPIuurKWDAMyZGcyncL9TxW1XtdCqxqUTPR7ZbW5IVPssQBAZKQaFP8O-HLJYQkQF_8NNezymLlt29GxNjqX1mkb3cM_8TSFO-BVM_-FhwqopQyC962nXtv4bkamu9IbN3LJuMHvuJhF3UbjMxFd8-FtAyf0SZrhvchh0d50D5Fj-q0LTUjwx-U_au4-lrQeUylr61RxvjFBsTdBvsfkYX3ZOf5Bw_AscYca-Ee_yLjpkOtJuFeNrjHdOfQTDUL5CSXyLfQXLbzIAHx-qfiBz6Pq_Ly0)

# UnitTesting
>A unit test is a way of testing a unit - the smallest piece of code that can be logically isolated in a system. In most programming languages, that is a function, a subroutine, a method or property. ... Modern versions of unit testing can be found in frameworks like JUnit, or testing tools like TestComplete.

* TestDiGraph
 >In testing this unit we would like to check if each of the functions in the above class is indeed working as expected
 
* Example:
 ```py
    def __init__(self, methodName: str = ...) -> None:
        super().__init__(methodName=methodName)
        self.graph = DiGraph()
        for id in range(4):
            self.graph.add_node(id)

    def test_v_size(self):
        print("\nTest v_size")
        print("----------------------------")
        self.assertEqual(self.graph.v_size(), 4)
        self.graph.add_node(6)
        self.assertEqual(self.graph.v_size(), 5)
 ```   
>In this example we build a graph with 4 codes and perform a test on the function v_size() and expect to get truth that the function has indeed returned the expected value

>We will then get another vertex and perform the test again, which means that now the function will return true if the entered vertex increased the number of vertices in the graph