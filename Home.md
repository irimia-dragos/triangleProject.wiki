Triangle project is just a small command line application. It takes 3 parameter inputs. Validates them and outputs the type of triangle they will form. The focus was on the defined problem, thats why there is no GUI, just a simple command line validation and a class which gets the job done.

Inputs are validated in the entry point of in the system. The input parameters are thus validated in the outer most layer of the application. The lower business layer, the triangle class, will only have one responsibility.

The project is aimed designed for simplicity. One common pitfall of the modern project lies in 
overengineering the solution. Maybe having a builder pattern implemented in place would have helped with adding new shapes. 


For such a small project there is only one typed exception being thrown, the TriangleInitializationError. This will only happen if the passed parameters from command line do not pass the triangle class validations. If there will be a future requirement to add future shapes, this could easily be included in the new shape object.

The triangle types are define using the enum package. So there is no ambiguity in what type the _getType_ will return. This also could help internationalizing the project down the stream, as a internationalization key would be easily added in the enum itself.

In this project we keep the unit test simple and quick. The jUnit framework does it's job. If this was a bigger challenge, we could also have more complex type of tests, like integrations tests or real functional tests in order to cover business requirements. 
The projects suits itself to java JMH `http://openjdk.java.net/projects/code-tools/jmh/` testing. We can easily see the performance of the _getType_ method. All tree types of triangles will have roughly the same performance.

Project build by maven. I got it started using maven simple java archetype. We can easily refactor it into submodules. 

The project leverage github build infrastructure for open source projects. In a real project, this will end up in the in house build farm.

