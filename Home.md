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

## lab3
### События `events`
В языке программирования являются механизмом, позволяющим объектам сообщать другим объектам о возникновении какого-либо события. Они используются для реализации модели оповещения или уведомления в программе.

Вот основные компоненты ивентов:
* Источник события (Event Source): Это объект, который генерирует событие. Например, это может быть кнопка на форме, таймер, сетевой сокет, и т.д.
* Событие (Event): Это сигнал, который генерируется объектом-источником для уведомления других объектов о том, что что-то произошло. Например, событие "Click" может быть сгенерировано кнопкой при нажатии на нее.
* Подписчик (Event Subscriber): Это объект, который желает получать уведомления о происходящих событиях. Он подписывается на событие объекта-источника.
* Обработчик события (Event Handler): Это метод, который вызывается при возникновении события. Обработчик определяет реакцию на событие.
Ивенты используются для разделения ответственности в программе и обеспечения модульности. Они позволяют объектам взаимодействовать между собой без явного знания о друг друге, что повышает гибкость и переиспользуемость кода.

```cs
Base_list<char> array = new Arr_list<char>();

// Подписываемся на событие добавления элемента
array.ItemAdded += (sender, e) =>
{
    Console.WriteLine($"Item added: {e.Action}");
};

// Добавляем элемент в список
array.Add('A'); // Это вызовет событие ItemAdded и выведет сообщение "Item added: Item Added"
```
### Делигаты
Делегаты в C# представляют собой тип данных, который представляет ссылку на метод. Они используются для передачи методов как параметров другим методам или для создания коллекций методов. Делегаты позволяют реализовать такие концепции, как обратные вызовы, события и лямбда-выражения.

`ListChangedEventHandler`:
Это делегат, который определяет сигнатуру методов-обработчиков для событий изменения списка.
В нашем коде он используется для определения методов, которые будут вызываться при возникновении событий, таких как добавление, вставка, удаление и очистка элементов списка.
```cs
// Определение делегата для обработки событий изменения списка
public delegate void ListChangedEventHandler(object sender, ActionEventArgs e);

// В классе Base_list<T> объявлены события, которые используют этот делегат
public event ListChangedEventHandler ItemAdded;
public event ListChangedEventHandler ItemInserted;
public event ListChangedEventHandler ItemDeleted;
public event ListChangedEventHandler ListCleared;
```
Эти события используют делегат `ListChangedEventHandler`, который определяет методы-обработчики, которые будут вызываться при возникновении событий. Например, метод `OnItemAdded` внутри класса `Base_list<T>` вызывает делегат `ItemAdded`, уведомляя другие объекты о том, что произошло добавление элемента в список.

### Исключения `exceptions` 
В языке программирования служат для обработки ошибок и нештатных ситуаций в программе. Когда во время выполнения программы возникает ошибка или неожиданное условие, такое как деление на ноль, доступ к несуществующему файлу или неверный формат данных, исключение создается и передается в код, который его обрабатывает. Исключения позволяют программе корректно реагировать на ошибки и обеспечивают более надежное выполнение программы.

В C# исключения представлены классами из пространства имен `System.Exception`. Этот класс является базовым для всех исключений в .NET Framework. Обычно исключения делятся на два основных типа:

* Предопределенные исключения: Это стандартные исключения, предоставляемые .NET Framework, такие как `NullReferenceException`, `DivideByZeroException`, `FileNotFoundException` и т. д. Эти исключения обычно возникают при выполнении определенных операций и обработаны в соответствующих областях кода.
* Пользовательские исключения: Это исключения, которые создаются и используются вами в вашем коде для обработки конкретных сценариев ошибок или нештатных ситуаций.

В вашем коде есть использование пользовательских исключений:
* `BadIndexException`:
> Это пользовательское исключение, которое используется для обработки ошибок, связанных с недопустимыми индексами в коллекциях данных. 
Например, если попытаться удалить элемент с индексом, выходящим за пределы границ списка, будет сгенерировано исключение `BadIndexException`.

* `BadFileException`:
> Это пользовательское исключение, которое используется для обработки ошибок, связанных с работой с файлами. Например, если при загрузке данных из файла возникнет ошибка из-за неверного формата файла или отсутствия файла, будет сгенерировано исключение `BadFileException`.
При попытке доступа к недопустимым индексам массива или при работе с файлами. Обработка исключений позволяет вашей программе гибко реагировать на ошибки и вести себя правильно в нештатных ситуациях.

```cs
// Пользовательское исключение для обработки ошибок, связанных с недопустимыми индексами в коллекциях данных
public class BadIndexException : Exception
{
    public BadIndexException() : base("exception")
    {
    }
}       

// Пользовательское исключение для обработки ошибок, связанных с работой с файлами
public class BadFileException : Exception
{
    public BadFileException() : base("exception")
    {
    }
}
```
Примеры использования:
1. Генерация исключения BadIndexException при попытке доступа к недопустимому индексу в методе Delete класса Arr_list<T>:
```cs
public override void Delete(int pos)
{
    if (pos < 0 || pos >= count)
    {
        throw new BadIndexException();
    }

    // код удаления элемента из списка
}
```
2. Генерация исключения BadFileException при возникновении ошибки при работе с файлом в методе LoadFromFile класса Base_list<T>:
```cs
public void LoadFromFile(string fileName)
{
    try
    {
        Clear();
        using (StreamReader reader = new StreamReader(fileName))
        {
            string line;
            while ((line = reader.ReadLine()) != null)
            {
                if (line.Trim() == "")
                {
                    T item = (T)Convert.ChangeType(line, typeof(T));
                    Add(item);
                }
            }
        }
    }
    catch (BadFileException)
    {
        ExceptionCounter.ArrayExceptionCounterIncrement();
        return;
    }
}
```
### Интерфейсы

### `Icomparable`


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
##lab3
### Events `events`
In a programming language, they are a mechanism that allows objects to notify other objects about the occurrence of an event. They are used to implement the alert or notification model in a program.

Here are the main components of the events:
* Event Source: This is the object that generates the event. For example, this could be a button on a form, a timer, a network socket, etc.
* Event: This is a signal that is generated by a source object to notify other objects that something has happened. For example, a "Click" event can be generated by a button when it is clicked.
* Event Subscriber: This is an object that wishes to receive notifications about events that occur. It subscribes to the event of the source object.
* Event Handler: This is a method that is called when an event occurs. The handler defines the response to the event.
Events are used to separate responsibilities within a program and provide modularity. They allow objects to interact with each other without explicit knowledge of each other, which increases the flexibility and reusability of the code.

```cs
Base_list<char> array = new Arr_list<char>();

// Subscribe to the element adding event
array.ItemAdded += (sender, e) =>
{
     Console.WriteLine($"Item added: {e.Action}");
};

// Add an element to the list
array.Add('A'); // This will fire the ItemAdded event and display the message "Item added: Item Added"
```
### Delegates
Delegates in C# are a data type that represents a reference to a method. They are used to pass methods as parameters to other methods or to create collections of methods. Delegates allow you to implement concepts such as callbacks, events, and lambda expressions.

`ListChangedEventHandler`:
This is a delegate that defines the signature of handler methods for list change events.
Our code uses it to define methods that will be called when events occur, such as adding, inserting, deleting, and clearing list items.
```cs
// Define a delegate to handle list change events
public delegate void ListChangedEventHandler(object sender, ActionEventArgs e);

// The Base_list<T> class declares events that use this delegate
public event ListChangedEventHandler ItemAdded;
public event ListChangedEventHandler ItemInserted;
public event ListChangedEventHandler ItemDeleted;
public event ListChangedEventHandler ListCleared;
```
These events use a `ListChangedEventHandler` delegate, which defines handler methods that will be called when the events occur. For example, the `OnItemAdded` method inside the `Base_list<T>` class calls the `ItemAdded` delegate, notifying other objects that an item has been added to the list.
### Exceptions `exceptions`
In a programming language, they are used to handle errors and abnormal situations in the program. When an error or unexpected condition occurs during program execution, such as division by zero, access to a non-existent file, or an invalid data format, an exception is thrown and passed to the code that handles it. Exceptions allow a program to respond correctly to errors and provide more reliable program execution.

In C#, exceptions are represented by classes in the `System.Exception` namespace. This class is the base class for all exceptions in the .NET Framework. Typically exceptions fall into two main types:

* Predefined exceptions: These are standard exceptions provided by the .NET Framework, such as `NullReferenceException`, `DivideByZeroException`, `FileNotFoundException`, etc. These exceptions are typically thrown when certain operations are performed and are handled in appropriate areas of the code.
* Custom exceptions: These are exceptions that you create and use in your code to handle specific error or abnormal scenarios.

There is a use of custom exceptions in your code:
* `BadIndexException`:
> This is a custom exception that is used to handle errors related to invalid indexes in data collections.
For example, if you try to delete an element with an index that is outside the bounds of the list, a `BadIndexException` exception will be thrown.

* `BadFileException`:
> This is a custom exception that is used to handle file-related errors. For example, if loading data from a file encounters an error due to an invalid file format or a missing file, a `BadFileException` exception will be thrown.
When trying to access invalid array indexes or when working with files. Exception handling allows your program to flexibly respond to errors and behave correctly in abnormal situations.

```cs
// Custom exception to handle errors related to invalid indexes in data collections
public class BadIndexException : Exception
{
     public BadIndexException() : base("exception")
     {
     }
}

// Custom exception for handling errors related to working with files
public class BadFileException : Exception
{
     public BadFileException() : base("exception")
     {
     }
}
```
Examples of using:
1. Throwing a BadIndexException when trying to access an invalid index in the Delete method of the Arr_list<T> class:
```cs
public override void Delete(int pos)
{
     if (pos < 0 || pos >= count)
     {
         throw new BadIndexException();
     }

     // code for removing an element from the list
}
```
2. Generating a BadFileException when an error occurs when working with a file in the LoadFromFile method of the Base_list<T> class:
```cs
public void LoadFromFile(string fileName)
{
     try
     {
         Clear();
         using (StreamReader reader = new StreamReader(fileName))
         {
             string line;
             while ((line = reader.ReadLine()) != null)
             {
                 if (line.Trim() == "")
                 {
                     T item = (T)Convert.ChangeType(line, typeof(T));
                     Add(item);
                 }
             }
         }
     }
     catch(BadFileException)
     {
         ExceptionCounter.ArrayExceptionCounterIncrement();
         return;
     }
}
```
### Interfaces

### `Icomparable`