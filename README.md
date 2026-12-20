# Module 6 - Python Programs

This README brings together five object-oriented Python programs covering abstraction, encapsulation, inheritance, operator overloading, and polymorphism.

## Contents

1. [Abstraction](#1-abstraction)
2. [Encapsulation](#2-encapsulation)
3. [Method Overriding](#3-method-overriding)
4. [Operator Overloading](#4-operator-overloading)
5. [Polymorphism](#5-polymorphism)

---

## 1. Abstraction

### Aim

To define an abstract `Shape` class with an abstract `calculate_area()` method and implement it in `Rectangle` and `Circle`.

### Procedure

1. Import `ABC` and `abstractmethod`.
2. Define the abstract `Shape` class and its abstract method.
3. Implement `calculate_area()` in `Rectangle` and `Circle`.
4. Create instances and print their areas.

### Program

```python
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass


class Rectangle(Shape):
    def __init__(self, length=5, breadth=4):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth


class Circle(Shape):
    def __init__(self, radius=3):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius ** 2


print("Rectangle area:", Rectangle().calculate_area())
print("Circle area:", Circle().calculate_area())
```

### Output

```text
Rectangle area: 20
Circle area: 28.274333882308138
```

### Result

The program executes successfully and produces the expected output.

---

## 2. Encapsulation

### Aim

To demonstrate encapsulation with private `__length` and `__breadth` members in a `Rectangle` class.

### Procedure

1. Define a `Rectangle` class with private attributes.
2. Initialize the attributes in `__init__()`.
3. Define a method that prints the private values from within the class.
4. Create an object and call the method.

### Program

```python
class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


rectangle = Rectangle(10, 5)
rectangle.display()
```

### Output

```text
Length: 10
Breadth: 5
```

### Result

The program executes successfully and produces the expected output.

---

## 3. Method Overriding

### Aim

To demonstrate inheritance and method overriding with a `Fish` parent class and a `Shark` child class.

### Procedure

1. Define a `Fish` class with a `type()` method.
2. Define a `Shark` subclass that overrides `type()`.
3. Create one object of each class.
4. Call `type()` on both objects.

### Program

```python
class Fish:
    def type(self):
        print("fish")


class Shark(Fish):
    def type(self):
        print("shark")


obj_goldfish = Fish()
obj_hammerhead = Shark()

for animal in (obj_goldfish, obj_hammerhead):
    animal.type()
```

### Output

```text
fish
shark
```

### Result

The program executes successfully and produces the expected output.

---

## 4. Operator Overloading

### Aim

To overload the less-than (`<`) operator for objects of a custom class.

### Procedure

1. Define class `A` and initialize each object with a value.
2. Implement `__lt__()` to compare the values of two objects.
3. Create `ob1` and `ob2`.
4. Compare the objects with `<` and print the result.

### Program

```python
class A:
    def __init__(self, value):
        self.a = value

    def __lt__(self, other):
        if self.a < other.a:
            return "ob1 is less than ob2"
        return "ob2 is less than ob1"


ob1 = A(2)
ob2 = A(3)
print(ob1 < ob2)
```

### Output

```text
ob1 is less than ob2
```

### Result

The program executes successfully and produces the expected output.

---

## 5. Polymorphism

### Aim

To demonstrate polymorphism using `Beans` and `Mango` classes with a generic function that calls each object's methods.

### Procedure

1. Define `Beans` with `type()` and `color()` methods.
2. Define `Mango` with matching methods that provide its own values.
3. Define a generic function that calls both methods on an object.
4. Pass instances of both classes to the function.

### Program

```python
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")


class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")


def func(obj):
    obj.type()
    obj.color()


func(Beans())
func(Mango())
```

### Output

```text
Vegetable
Green
Fruit
Yellow
```

### Result

The program executes successfully and produces the expected output.
