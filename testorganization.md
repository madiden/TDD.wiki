# Tests Organization  
The xUnit Standard of unit test organization is __Test Suite, Test Fixture, Test Case__ respectively. The .NET equivalent of these parts are:  

|xUnit Category|.NET Equivalent (NUnit)|
|:---          |:---                   |
|Test Suite    |Assembly or namespace  |
|Test Fixture  |Class or Object Graph  |
|Test Case     |Test Method + Assertion|


# Validations on a Test Theme  
|                           |Establish Initial Context|Interact with SUT (System Under Test)|Check The Results|
|---                        |:---                     |:---                                 |:---             |
|**User Story Structure**   |Given                    |When                                 |Then|
|**AAA**                    |Arrange|Act|Assert |
|**Context Specification**  |Set Context|Because of|It Should|