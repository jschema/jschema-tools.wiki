## Goals

The goal of this team is to enable working with JSchema specified JSON documents in java.  The idea is that given the following 

    { "name" : "@string", "age" : "@int" }

You should be able to generate code that allows you do do the following:

    Person p = Person.parse( jsonData )

    System.out.println( "Name: " + p.getName() )
    System.out.println( "Age: " + p.getAge() )
  
    p.setAge( 40 )

    System.out.println( "Updated JSON :" + p.toJSON() )

### Requirements

* The code generator will be written in javascript (so it can be hosted online)
* It should handle all the aspects of the JSchema implementation
* The JSON parser we created can be used internally
* It should include a method for issuing an HTTP GET against a URL and parsing that into the given object

### Demo

The next step, once this is done, is to create a simple web application on Heroku and use this code generator to get quotes from the Yahoo.

Links:

* http://stackoverflow.com/questions/17245498/get-stock-quotes-from-yahoo-finance-in-json-format-using-a-javascript
* https://sparktutorials.github.io/2015/08/24/spark-heroku.html

