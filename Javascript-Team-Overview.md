## Goals

The goal of this team is to enable working with JSchema specified JSON documents in javascript.  The idea is that given the following 

    { "name" : "@string", "age" : "@int" }

You should be able to generate code that allows you do do the following:

    var p = Person.parse( jsonData )

    console.log( "Name: " + p.name )
    console.log( "Age: " + p.age )
  
    p.age = 40

    console.log( "Updated JSON :" + p.toJSON() )

Additionally, this team will be responsible for a tool that takes an existing JSON document and infers a JSON Schema for it.

So, given this JSON document:

    { "name" : "Carson", "age" : 39 }

The tool should produce the following JSchema:

    { "name" : "@string", "age" : "@int" }

### Requirements

* The code generator will be written in javascript (so it can be hosted online)
* It should handle all the aspects of the JSchema implementation
* You should use the native JSON.parse()

### Demo

The next step, once this is done, is to integrate these tools into the jschema.org website.  We will need UI that takes a JSON document and turns it into a JSchema, and then offers to generate that JSchema into a target language (either Javascript or Java, initially.)

This UI should use the localStorage API to save code for people, and offer to email the generated code and schemas as well.