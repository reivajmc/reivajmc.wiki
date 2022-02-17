# SCALA
---

[Type Inference](Type Inference)

Type Inference

---
## String Interpolation

```scala
var bookName = "practical Spark" println("The Book name is" + bookName)
```

### s Interpolator

allows the user to use the reference variables to append the data directly

```scala
val x = 10 
val y =15
println(s"The sum of $x and $y is ${x+y}")
```

### f Interpolator

Scala offers a new mechanism to create strings from your data. Using the interpolator f to the string literal allows the user to create the formatted string and embed variable references directly in processed string literals. 

```scala
var bookPrice = 100
val bookName = "Practical Spark"
println(f"The price of $bookName is $bookPrice")
println(f"The price of $bookName is $bookPrice%1.1f")
```

### raw Interpolator 

```scala
println(raw"The id is $bookId. \n The book name is $bookName")
```

---
## Pattern Matching

A successful match returns a value associated with the case.

```scala
chapterNo match { 
  case 1 => "Scala Features" 
  case 2 => "Spark core" 
  case 3 => "Spark Streaming" 
  case _ => "Chapter not defined"
}

```

---
## Class Object

### Definir una Clase

```scala 
class SparkBook { |
  val bookId = 101
  val bookName = "Practical Spark"
  val bookAuthor = "Dharanitharan G"
  def printBookDetails(){
    println(s"The $bookName is written by $bookAuthor")
    } 
}
```

### Crear un objeto

```scala
val book = new SparkBook()
book.printBookDetails()
```

---
## Companion Classes and Objects

An object with the same name as a class is called a companion object and the class is called a companion class.


---
## Case Classes

Case classes are like the regular classes that are very useful for modeling immutable data and are useful in pattern matching

```scala
case class <class_name> ( <variable 1>:<data_type>, <variable n>: <data_type> )
```
```scala
case class ApressBooks( 
    bookId:Int, 
    bookName:String,
    bookAuthor:String
    )

val book1 = ApressBooks(101,"Spark Practical","Nombre Autor")
println(s" The book ${book1.bookName} is written by ${book1.bookAutor}")
``` 


The case classes can be instantiated (object creation) without using the new keyword. All the case classes have an apply method by default that takes care of object creation.

---
## Pattern Matching on Case Classes

```scala
abstract class Books 

case class ApressBooks(
                      bookID:Int, bookName:String, publisher:String
                      ) extends Books 
                      
case class SpringerBooks(
                      bookID:Int, bookName:String, publisher:String
                      ) extends Books 
                      
def showBookDetails(book:Books) = {book match { 
                                       case SpringerBooks(id,name,publisher) => s"The book ${name} is published by ${publisher}"
                                       case ApressBooks(id,name,publisher) => s"The book ${name} is published by ${publisher}"
                                       }
                                  }
showBookdetails(ApressBooks(1,"Antennas","Balanis"))

showBookdetails(SpringerBooks(2,"Probability","Papoullis"))
```

The abstract class and extends keyword are like the same in Java. It is used here to represent the different book types (i.e., apress Books & Springer Books as generic books), which makes the showBookDetails function able to accept any type of book as a parameter