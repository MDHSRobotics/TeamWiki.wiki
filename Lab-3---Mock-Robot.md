[Home](Home) / [References](References) / [Introduction to Programming - Part 1](Introduction to Programming - Part 1)

# Lab 3 - Mock Robot

#### Objective
In this lab, you will use Java's Object Oriented capabilities to simulate the FRC framework

### Key Concepts
* Java class files
* Abstract class
* Inheritance
* Encapsulation
* Objects
* Methods
* Container

### Overview
In this lab, you will create a system that simulates the FRC system and models the FRC robot.  You will create a class called Game.  This will be the runtime container.  It will randomly instantiate 2 robots.  After the robots are initialized, the game will proceed by asking each robot who they are and to say something.  

   1. Use the [tutorialspoint online editor](http://www.tutorialspoint.com/compile_java_online.php)
      It will load with the famous Hello World example already filled in
   2. In the file menu on the left, right click on the HelloWorld.java file and rename it Game.java
   3. Change the class name from HelloWorld to Game.  Change the string to `"Game starting ..."`Your file content should look like the following:
```java
public class Game{

     public static void main(String []args){
        System.out.println("Game starting ...");
     }
}
```
