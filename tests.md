# What is a test?
A procedure intended to establish the quality, performance, or reliability of something, especially before it is taken into widespread use. Thus a test comprises:

* Satisfies the requirements.
* Responds correctly to all input 
    * Do not focus on happy paths
* Acceptable performance

## Different Types of Testing
**Unit Testing**
   Each of the units (classes, functions) verifies each of the units is behaving properly in isloation. They are extremeley fast. They are usually part of inner cycle of development.

**Integration Testing**
   Verifies composition of units behaving properly together. They tend to be slower since multiple parts of the test needed to be set up. It is not common to include this tests in Continuous Integration Cycle.

**Acceptance Testing**
  Verifies the software from the user's point of view.

A good testing strategy takes all kinds of tests into consideration. There is no common answer to address the correct balance between each kinds of tests.

## Test styles
### Black Box testing

Considers the unit that is being tested as opaque box. We are not interested in the inner mechanics of the system that is being tested, We send different sets of inputs and validate outputs. 

- It has the advantage of less brittle code since independent from what runs inside the black box, we can validate the behaviour of the component.
- It has the disadvantage of the difficulty of standing uo the test if there are many dependencies within the tested components' design.

### White Box Testing

We can treat the inner working without no barrier. We can inject fake dependency for test purposes to stand the test up quickly which makes white box testing very powerful. But the test codes will be brittle with the change of the inner mechanics of the component.

### Testing Quadrants  

![Test Quadrants](https://github.com/madiden/TDD/blob/master/test_quadrants.png)
