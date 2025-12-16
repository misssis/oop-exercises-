# oop-exercises-
inheretance 

https://pynative.com/python-object-oriented-programming-oop-exercise/
Q1  

class Car :
    def __init__(self ,max_speed,mileage):
        self.max_speed= max_speed
        self.mileage = mileage 
 
ferrari = Car(400 ,300)

print(ferrari.max_speed , ferrari.mileage)


q3 


class Vehicle:
    
   def __init__(self, name, max_speed, mileage):
        self.name = name
        self.max_speed = max_speed
        self.mileage = mileage

child_bus= Vehicle('school bus ',100, 45)

print (child_bus.name , child_bus.max_speed , child_bus.mileage)



q4 

class Vehicle:
    def __init__(self, name, max_speed, mileage , capacity  ):
        self.name = name
        self.max_speed = max_speed
        self.mileage = mileage
        
    def seating_capacity(self, capacity):
        return f"The seating capacity of a {self.name} is {capacity} passengers"


class Bus(Vehicle): 
    def seating_capacity(self, capacity=50):
       return super().seating_capacity(capacity=50)


School_bus=Bus('school_bus ',30, 123)
print (School_bus.seating_capacity()

q5 
class Vehicle:
    
    def __init__(self, name, max_speed, mileage ,color ):
        self.name = name
        self.max_speed = max_speed
        self.mileage = mileage
        self .color= color 
class Bus(Vehicle):
    pass
School_bus= Bus ( 'school bus ', 200, 300 , 'white'  )
print (School_bus.name, School_bus.max_speed, School_bus.mileage, School_bus.color ,)

class Car(Vehicle):
    pass
My_car= Car ( ' my car ', 200, 300 , 'white'  )
print (My_car.name, My_car.max_speed, My_car.mileage, My_car.color ,)



q6 

class Vehicle:
    def __init__(self, name, mileage, capacity):
        self.name = name
        self.mileage = mileage
        self.capacity = capacity

    def fare(self):
       fee_price_1 = self.capacity * 100
       fee_price_2 = fee_price_1 /10
       fee_price_3=fee_price_1+ fee_price_2
       return fee_price_3
        

class Bus(Vehicle):
    pass

School_bus = Bus("School Volvo", 12, 50)
print("Total Bus fare is:", School_bus.fare())




q7 


class Vehicle:
    def __init__(self, name, mileage, capacity):
        self.name = name
        self.mileage = mileage
        self.capacity = capacity

class Bus(Vehicle):
    pass

School_bus = Bus("School Volvo", 12, 50)

print(type(School_bus ))



q8 
class Vehicle:
    def __init__(self, name, mileage, capacity):
        self.name = name
        self.mileage = mileage
        self.capacity = capacity

class Bus(Vehicle):
    pass

School_bus = Bus("School Volvo", 12, 50)

print(isinstance(School_bus ,Vehicle ))
q10
class Shape:
    def area(self):
        raise NotImplementedError("Area method must be implemented by subclasses")

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    def area(self): 
       return self.radius*2 *  3.14159

    
class Square(Shape):
    def __init__(self, side):
        self.side = side
    def area(self): 
       return self.side* self.side
# Example of polymorphism
shapes = [Circle(5), Square(7), Circle(3)]

for shape in shapes:
    print(shape.area())  # Output: 78.53975, 49, 28.27431

