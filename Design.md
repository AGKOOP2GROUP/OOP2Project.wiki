# **PROJECT DESIGN**

## Design patterns:
### 1. Strategy 
**Usage:**

In this project, the strategy pattern was used to perform the parsing of CSV, XML and JSON input files. It was implemented as: 
* Interface: ParserInterface.java
* Context: ParserContext.java
* Concrete Implementations: XMLParser.java, JSONParser.java, CSVParser.java

The system uses the ParserContext to set the concrete strategy that the user requested and it defines the parse() function. This function then calls on the parseFile() function within the concrete strategy chosen. Then, the input file is parsed and the collected data is stored. 

**Justification:**

The strategy design pattern is ideal for this requirement of the project because:
* it allows the parsing algorithm to vary independently from the users.
* it defines a family of algorithms (parser types), encapsulates each one and makes them interchangeable, thereby allowing adherence to the Dependency Inversion Principle. 
* it allows adherence to the Open/Closed Principle as more strategies can be added without having to change the existing code. 

### 2. Template

### 3. Observer

## SOLID Application
### Single Responsibility Principle:
The Single Responsibility Principle states that a class should only have one reason to change, that is, one responsibility. In this project, adherence to SRP is demonstrated in each class, for example, the parser classes are only responsible for parsing input files, the QuestionItem class only handles question items and the gameplay class is only responsible for running rounds of the game. 

### Open/Close Principle:
The open/close principle says that software entities should be open for extension but closed for modification. In this system, this principle can be observed in the form of the reporting system. 
# REPLACE THIS WITH REPORTING system
There is an interface that contains a parse() method, which is then implemented and defined by concrete parsing classes. To extend this functionality, for instance by means of adding another parsing method for a different file type, the existing code does not need to be changed but a new class that implements the parser interface can simply be added. 

### Liskov Substitution Principle:
The Liskov Substitution Principle states that objects of a superclass should be replaceable with objects of its subclasses without breaking the application. This means that objects of subclasses must behave in the same way as objects of their superclass. This is seen in the use of the strategy pattern to implement the file parsing logic. Any concrete parser will behave in the same way as the parser interface if their objects are substituted. This is because the concrete parsers simply define the behaviour that is contained in the interface as an abstract method.  

### Interface Segregation Principle:
# TO FINISH


