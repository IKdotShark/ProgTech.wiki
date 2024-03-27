# Ru Theory
## lab2
### Наследование:

Наследование в объектно-ориентированном программировании позволяет создавать новый класс на основе уже существующего, наследуя его свойства и методы. В C# ключевое слово `class` используется для создания новых классов.

Наследование - механизм наложения объекта или класса на другой объект или класс.

Пример:
```cs
class Animal {     
	public string Name { get; set; }     
	public void Eat()     {         
		Console.WriteLine("Животное ест");     
	} 
}  
class Dog : Animal {
	public void Bark()     {
	     Console.WriteLine("Собака лает");     
	} 
}
```


### Полиморфизм:

Полиморфизм позволяет объектам различных классов обладать одинаковым интерфейсом, при этом реализация методов может отличаться. В C# полиморфизм достигается с помощью виртуальных и переопределенных методов.

Пример:
```cs
class Animal {     
	public virtual void MakeSound(){
	     Console.WriteLine("Животное издает звук");     
	} 
}  
class Dog : Animal {
	public override void MakeSound(){         
		Console.WriteLine("Собака лает");     
	} 
}  
class Cat : Animal { 
	public override void MakeSound(){         
	Console.WriteLine("Кошка мяукает");     
	} 
}
```


### Методы с ранним/поздним связыванием:

В C# методы по умолчанию связываются во время выполнения (позднее связывание). Однако, при использовании ключевого слова `new` можно выполнить связывание во время компиляции (раннее связывание).

Пример:
```cs
class Animal {     
	public void Method()     {         
		Console.WriteLine("Метод в классе Animal");
	} 
}  
class Dog : Animal {     
	public new void Method()     {         
		Console.WriteLine("Метод в классе Dog");     
	} 
}  
class Program {     
	static void Main(string[] args)     {         
		Animal animal = new Dog();         
		animal.Method(); // Выведет "Метод в классе Animal" (позднее связывание)         
		Dog dog = new Dog();         
		dog.Method(); // Выведет "Метод в классе Dog" (раннее связывание)     
	} 
}

```

### Таблица виртуальных методов:

В C# каждый класс, содержащий виртуальные методы, имеет таблицу виртуальных методов, которая используется для разрешения вызова виртуальных методов во время выполнения программы.

Пример:

```cs
class Animal {
	public virtual void MakeSound()     {   
		Console.WriteLine("Животное издает звук");     
	} 
}  
class Dog : Animal {     
	public override void MakeSound()     {     
		Console.WriteLine("Собака лает");     
	} 
}  
class Cat : Animal {     
	public override void MakeSound()     {         
		Console.WriteLine("Кошка мяукает");     
	} 
}  
class Program {     
	static void Main(string[] args)     {         
		Animal[] animals = new Animal[2];         
		animals[0] = new Dog();         
		animals[1] = new Cat();          
		foreach (var animal in animals)         {   
		animal.MakeSound(); // Выводит звуки каждого животного
		}	    
	} 
}
```

---

# Eng Theory
## lab2
### Inheritance:

Inheritance in object-oriented programming allows you to create a new class based on an existing one, inheriting its properties and methods. In C#, the `class` keyword is used to create new classes.

Inheritance is a mechanism for layering an object or class on another object or class.

Example:
```cs
class Animal {
public string Name { get; set; }
public void Eat() {
Console.WriteLine("Animal is eating");
}
}
class Dog : Animal {
public void Bark() {
Console.WriteLine("The dog is barking");
}
}
```


### Polymorphism:

Polymorphism allows objects of different classes to have the same interface, while the implementation of methods may differ. In C#, polymorphism is achieved using virtual and overridden methods.

Example:
```cs
class Animal {
public virtual void MakeSound(){
Console.WriteLine("Animal makes a sound");
}
}
class Dog : Animal {
public override void MakeSound(){
Console.WriteLine("The dog is barking");
}
}
class Cat : Animal {
public override void MakeSound(){
Console.WriteLine("The cat is meowing");
}
}
```


### Early/late binding methods:

In C#, methods are bound at runtime (late binding) by default. However, if you use the `new` keyword, you can link at compile time (early binding).

Example:
```cs
class Animal {
public void Method() {
Console.WriteLine("Method in class Animal");
}
}
class Dog : Animal {
public new void Method() {
Console.WriteLine("Method in class Dog");
}
}
class Program {
static void Main(string[] args) {
Animal animal = new Dog();
animal.Method(); // Print "Method in class Animal" (late binding)
Dog dog = new Dog();
dog.Method(); // Print "Method in class Dog" (early binding)
}
}

```

### Virtual methods table:

In C#, each class that contains virtual methods has a virtual method table, which is used to allow virtual methods to be called during program execution.

Example:

```cs
class Animal {
public virtual void MakeSound() {
Console.WriteLine("Animal makes a sound");
}
}
class Dog : Animal {
public override void MakeSound() {
Console.WriteLine("The dog is barking");
}
}
class Cat : Animal {
public override void MakeSound() {
Console.WriteLine("The cat is meowing");
}
}
class Program {
static void Main(string[] args) {
Animal[] animals = new Animal[2];
animals[0] = new Dog();
animals[1] = new Cat();
foreach (var animal in animals) {
animal.MakeSound(); // Outputs the sounds of each animal
}
}
}
```