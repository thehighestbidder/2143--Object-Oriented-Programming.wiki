## Classes and Objects

**Definition:**

* **Class:** A blueprint or template that defines the characteristics (attributes) and behaviors (methods) that objects of that class will possess. It's a logical construct that describes the structure and functionality of a type of entity. Think of a class as a cookie cutter – it defines the shape of the cookies you can create.
* **Object (Instance):** A concrete realization or instance of a class. It's a specific entity created based on the class blueprint. Each object has its own set of values for the attributes defined by the class. Continuing the cookie cutter analogy, an object is an individual cookie made using that cutter.

**Explanation:**

The relationship between a class and an object is fundamental to Object-Oriented Programming. A class serves as a blueprint, specifying what data an object can hold and what actions it can perform. Objects are the actual entities that you interact with in your program. You can create multiple distinct objects from a single class, each with its own unique state (the values of its attributes).

**Analogy:**

Imagine you want to build houses. The architectural plan for the house is like a **class**. It specifies the number of rooms, the layout, the materials to be used, etc. Each individual house built from that plan is an **object**. They all share the same basic structure defined by the plan, but each house might have different paint colors, furniture, and occupants.

**Key Concepts:**

* **Attributes (Data Members):** These are the characteristics or properties of an object, defined as variables within the class. In our `Car` example, `color`, `model`, and `speed` would be attributes.
* **Methods (Member Functions):** These are the actions or behaviors that an object can perform, defined as functions within the class. In our `Car` example, `accelerate()`, `brake()`, and `honk()` would be methods.

**Code Examples:**

Here are examples in Python to illustrate the concept of classes and objects:

```python
# Defining a class named 'Car'
class Car:
    # Constructor (used to initialize objects)
    def __init__(self, color, model):
        self.color = color  # Instance variable for color
        self.model = model  # Instance variable for model
        self.speed = 0      # Instance variable for speed, initialized to 0

    # Method to accelerate the car
    def accelerate(self, increment):
        self.speed += increment
        print(f"The {self.color} {self.model} is now going at {self.speed} km/h.")

    # Method to brake the car
    def brake(self, decrement):
        self.speed -= decrement
        if self.speed < 0:
            self.speed = 0
        print(f"The {self.color} {self.model} slowed down to {self.speed} km/h.")

    # Method to display car information
    def display_info(self):
        print(f"Color: {self.color}, Model: {self.model}, Current Speed: {self.speed} km/h")

# Creating objects (instances) of the Car class
car1 = Car("red", "Toyota Camry")
car2 = Car("blue", "Honda Civic")

# Accessing attributes of the objects
print(f"Car 1 color: {car1.color}")
print(f"Car 2 model: {car2.model}")

# Calling methods on the objects
car1.accelerate(20)
car2.accelerate(30)
car1.brake(10)
car1.display_info()
car2.display_info()