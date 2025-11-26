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
