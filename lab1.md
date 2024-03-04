# RU description
## Класс Arr_list
### Функции
1. **Конструктор `Arr_list()`**:
    - Тип доступа: `public`
    - Описание: Инициализирует новый экземпляр класса `Arr_list`, устанавливая начальные значения переменных `fuller`, `buffer` и `count`.
2. **Метод `Expand()`**:
    - Тип доступа: `private`
    - Описание: Увеличивает емкость списка вдвое, копируя существующие элементы в новый массив большего размера.
3. **Свойство `Count`**:
    - Тип доступа: `public`
    - Описание: Возвращает текущее количество элементов в списке.
4. **Метод `Add(int item)`**:
    - Тип доступа: `public`
    - Описание: Добавляет новый элемент в конец списка.
5. **Метод `Insert(int pos, int item)`**:
    - Тип доступа: `public`
    - Описание: Вставляет новый элемент в указанную позицию в списке.
6. **Индексатор `this[int index]`**:
    - Тип доступа: `public`
    - Описание: Позволяет получить или установить значение элемента списка по указанному индексу.
7. **Метод `Delete(int pos)`**:
    - Тип доступа: `public`
    - Описание: Удаляет элемент из указанной позиции в списке.
8. **Метод `Clear()`**:
    - Тип доступа: `public`
    - Описание: Очищает список, устанавливая массив `buffer` в исходное состояние с начальной емкостью и обнуляя счетчик `count`.
9. **Метод `Print()`**:
    - Тип доступа: `public`
    - Описание: Печатает содержимое списка, выводя все элементы на консоль.
В целом, все функции класса `Arr_list` имеют доступность `public`, что означает, что они могут быть использованы и вызваны извне класса. Метод `Expand()` является единственным методом с доступностью `private`, что означает, что он доступен только внутри класса и не может быть вызван извне.
### Переменные
1. **`private int[] buffer;`**:
    - Эта переменная представляет массив, который хранит элементы списка. Каждый элемент массива `buffer` соответствует одному элементу списка. Емкость массива `buffer` динамически увеличивается при необходимости, чтобы вместить новые элементы.
2. **`private int count;`**
    - Эта переменная отвечает за отслеживание текущего количества элементов в списке. При добавлении нового элемента `count` увеличивается, а при удалении уменьшается. Позволяет определить текущий размер списка и является основой для многих операций, таких как получение общего числа элементов в списке и обращение к элементам по индексу.
3. **`private int fuller;`**:
    - Эта переменная хранит текущую емкость списка, то есть максимальное количество элементов, которые могут быть хранены в текущем массиве `buffer`. Когда количество элементов в списке достигает `fuller`, массив `buffer` расширяется для увеличения емкости с помощью `Expand`. Значение `fuller` увеличивается в два раза при расширении списка для оптимизации производительности.
Эти переменные вместе обеспечивают базовую структуру и функциональность динамического массива, позволяя добавлять, удалять, вставлять и получать элементы списка. Данные переменные имеют тип `private`, так как нам они требуются только внутри данного класса. Переменные `count` и `fuller` контролируют размер и емкость списка, а массив `buffer` фактически хранит данные элементов.

## Класс Arr_chain_list
## Функции
1. **Конструктор `Arr_chain_list()`**:
    - Тип доступа: `public`
    - Описание: Конструктор класса, инициализирует новый экземпляр класса `Arr_chain_list`, устанавливая начальные значения переменных `head` и `count`.
2. **Свойство `Count`**:
    - Тип доступа: `public`
    - Описание: Свойство, которое возвращает текущее количество элементов в списке.
3. **Метод `NodeFinder(int pos)`**:
    - Тип доступа: `private`
    - Описание: Вспомогательная функция для поиска узла в списке по заданной позиции `pos`. Возвращает узел по указанной позиции или `null`, если позиция выходит за границы списка.
4. **Метод `Add(int item)`**:
    - Тип доступа: `public`
    - Описание: Добавляет новый элемент в конец списка.
5. **Метод `Insert(int pos, int item)`**:
    - Тип доступа: `public`
    - Описание: Вставляет новый элемент в указанную позицию в списке.
6. **Индексатор `this[int index]`**:
    - Тип доступа: `public`
    - Описание: Позволяет получить или установить значение элемента списка по указанному индексу.
7. **Метод `Delete(int pos)`**:
    - Тип доступа: `public`
    - Описание: Удаляет элемент из указанной позиции в списке.
8. **Метод `Clear()`**:
    - Тип доступа: `public`
    - Описание: Очищает список, устанавливая переменную `head` в `null` и переменную `count` в `0`.
9. **Метод `Print()`**:
    - Тип доступа: `public`
    - Описание: Печатает содержимое списка, проходя по всем узлам и выводя их данные на консоль.

Функции вместе обеспечивают базовую функциональность работы с односвязным списком: добавление, удаление, вставка, получение элементов и очистка списка.
### Переменные
1. **`private Node head;`**:
    - Эта переменная представляет начало цепочечного списка. Она указывает на первый узел списка. Если список пустой, `head` имеет значение `null`.
2. **`private int count;`**:
    - Эта переменная отвечает за отслеживание текущего количества элементов в списке. При добавлении нового элемента значение `count` увеличивается, при удалении уменьшается. Она используется для определения текущего размера списка и контроля операций с элементами.
3. **Вложенный класс `Node`**:
    - Этот класс представляет узел цепочечного списка. Он содержит две переменные:
        - `public int Data { get; set; }`: Хранит данные узла.
        - `public Node Next { get; set; }`: Указывает на следующий узел в списке.
Эти переменные вместе представляют базовую структуру цепочечного списка: `head` указывает на начало списка, `count` отслеживает количество элементов в списке, а класс `Node` используется для создания узлов списка и хранения данных в каждом узле. Переменные `Node` и `count` имеют тип доступа private, так как используются только внутри класса, так же как и вложенный класс Node.
## Main
Этот код представляет простую программу, которая демонстрирует использование классов `Arr_list` и `Arr_chain_list` для работы с двумя типами списков: массивом и односвязным списком. Вот пошаговое описание кода:
1. **Импортирование пространства имен `System`**:
    - `using System;`: Это директива using, которая позволяет использовать типы и методы из пространства имен `System`, включая типы для работы с консолью и генерацией случайных чисел.
2. **Описание пространства имен `lab1`**:
    - `namespace lab1`: Этот блок кода определяет пространство имен `lab1`, в котором содержатся определения классов `Arr_list`, `Arr_chain_list` и `Program`.
3. **Определение класса `Program`**:
    - `class Program`: Этот класс содержит метод `Main`, который является точкой входа в приложение.
4. **Метод `Main(string[] args)`**:
    - `private static void Main(string[] args)`: Это метод, который выполняется при запуске приложения. Имеет приватный тип доступа. Так как используется только в `class program`.  
    - В методе `Main` создаются экземпляры классов `Arr_list` и `Arr_chain_list` для работы с массивом и односвязным списком соответственно.
5. **Цикл для случайной генерации операций над списками**:
    - `for (int i = 0; i < 500; i++)`: Этот цикл выполняется 500 раз, генерируя случайные операции над списками.
    - `Random rnd = new Random();`: Создается экземпляр класса `Random`, который используется для генерации случайных чисел.
    - Внутри цикла генерируются случайные числа для выбора операции (`operation`), элемента (`item`) и позиции (`pos`) в списке.
6. **Выполнение операций над списками**:
    - В зависимости от случайного числа `operation` выполняется одна из пяти операций: добавление элемента, удаление элемента, вставка элемента, очистка списка или установка значения элемента по индексу. Для каждой операции выполняются соответствующие действия как для массива, так и для цепочечного списка.
7. **Вывод содержимого списков на консоль**:
    - После выполнения всех операций содержимое массива и цепочечного списка выводится на консоль с помощью методов `Print()` классов `Arr_list` и `Arr_chain_list` соответственно.

---

# ENG description
## Class Arr_list
### Features
1. **Constructor `Arr_list()`**:
     - Access type: `public`
     - Description: Initializes a new instance of the `Arr_list` class, setting the initial values of the `fuller`, `buffer` and `count` variables.
2. **Method `Expand()`**:
     - Access type: `private`
     - Description: Doubles the capacity of a list by copying existing elements into a new, larger array.
3. **Property `Count`**:
     - Access type: `public`
     - Description: Returns the current number of elements in the list.
4. **Method `Add(int item)**:
     - Access type: `public`
     - Description: Adds a new element to the end of the list.
5. **Method `Insert(int pos, int item)**:
     - Access type: `public`
     - Description: Inserts a new element at the specified position in the list.
6. **Indexer `this[int index]`**:
     - Access type: `public`
     - Description: Allows you to get or set the value of a list element at the specified index.
7. **Method `Delete(int pos)**:
     - Access type: `public`
     - Description: Removes an element from the specified position in the list.
8. **Method `Clear()`**:
     - Access type: `public`
     - Description: Clears the list, setting the `buffer` array to its initial state with its initial capacity and resetting the `count` counter to zero.
9. **Print() method**:
     - Access type: `public`
     - Description: Prints the contents of the list, outputting all items to the console.
In general, all functions of the `Arr_list` class have `public` accessibility, which means that they can be used and called from outside the class. The `Expand()` method is the only method with `private` accessibility, which means that it is only accessible within the class and cannot be called from outside.
### Variables
1. **`private int[] buffer;`**:
     - This variable represents an array that stores the elements of the list. Each element of the `buffer` array corresponds to one element of the list. The capacity of the `buffer` array dynamically increases as needed to accommodate new elements.
2. **`private int count;`**
     - This variable is responsible for keeping track of the current number of elements in the list. When adding a new element, `count` increases, and when removing it decreases. Allows you to determine the current size of a list and is the basis for many operations, such as getting the total number of elements in a list and accessing elements by index.
3. **`private int fuller;`**:
     - This variable stores the current capacity of the list, that is, the maximum number of elements that can be stored in the current `buffer` array. When the number of elements in the list reaches `fuller`, the `buffer` array is expanded to increase capacity using `Expand`. The value of `fuller` is doubled as the list expands to optimize performance.
These variables together provide the basic structure and functionality of a dynamic array, allowing you to add, remove, insert, and retrieve list elements. These variables are of type `private`, since we only need them within this class. The `count` and `fuller` variables control the size and capacity of the list, and the `buffer` array actually stores the element data.

## Class Arr_chain_list
## Functions
1. **Constructor `Arr_chain_list()`**:
     - Access type: `public`
     - Description: The class constructor initializes a new instance of the `Arr_chain_list` class, setting the initial values of the `head` and `count` variables.
2. **Property `Count**:
     - Access type: `public`
     - Description: A property that returns the current number of elements in the list.
3. **Method `NodeFinder(int pos)**:
     - Access type: `private`
     - Description: Auxiliary function for searching for a node in the list at a given position `pos`. Returns the node at the specified position, or `null` if the position is outside the bounds of the list.
4. **Method `Add(int item)**:
     - Access type: `public`
     - Description: Adds a new element to the end of the list.
5. **Method `Insert(int pos, int item)**:
     - Access type: `public`
     - Description: Inserts a new element at the specified position in the list.
6. **Indexer `this[int index]`**:
     - Access type: `public`
     - Description: Allows you to get or set the value of a list element at the specified index.
7. **Method `Delete(int pos)**:
     - Access type: `public`
     - Description: Removes an element from the specified position in the list.
8. **Method `Clear()`**:
     - Access type: `public`
     - Description: Clears the list by setting the `head` variable to `null` and the `count` variable to `0`.
9. **Print() method**:
     - Access type: `public`
     - Description: Prints the contents of the list, going through all the nodes and outputting their data to the console.

The functions together provide the basic functionality of working with a singly linked list: adding, deleting, inserting, getting elements, and clearing the list.
### Variables
1. **`private Node head;`**:
     - This variable represents the beginning of the chained list. It points to the first node in the list. If the list is empty, `head` has the value `null`.
2. **`private int count;`**:
     - This variable is responsible for keeping track of the current number of elements in the list. When a new element is added, the `count` value increases, and when it is removed, it decreases. It is used to determine the current size of the list and control operations with elements.
3. **Nested class `Node`**:
     - This class represents a chained list node. It contains two variables:
         - `public int Data { get; set; }`: Stores node data.
         - `public Node Next { get; set; }`: Points to the next node in the list.
These variables together represent the basic structure of a chained list: `head` points to the beginning of the list, `count` keeps track of the number of elements in the list, and the `Node` class is used to create list nodes and store data in each node. The `Node` and `count` variables have private access type, since they are used only inside the class, just like the nested class Node.
## Main
This code is a simple program that demonstrates the use of the `Arr_list` and `Arr_chain_list` classes to work with two types of lists: an array and a singly linked list. Here's a step-by-step description of the code:
1. **Importing the `System` namespace**:
     - `using System;`: This is a using directive that allows you to use types and methods from the `System` namespace, including types for working with the console and generating random numbers.
2. **Description of the `lab1` namespace**:
     - `namespace lab1`: This block of code defines the namespace `lab1`, which contains the class definitions `Arr_list`, `Arr_chain_list` and `Program`.
3. **Definition of the `Program` class**:
     - `class Program`: This class contains the `Main` method, which is the entry point to the application.
4. **Method `Main(string[] args)**:
     - `private static void Main(string[] args)`: This is a method that is executed when the application starts. Has a private access type. Since it is used only in `class program`.
     - In the `Main` method, instances of the `Arr_list` and `Arr_chain_list` classes are created to work with an array and a singly linked list, respectively.
5. **Loop for randomly generating operations on lists**:
     - `for (int i = 0; i < 500; i++)`: This loop is executed 500 times, generating random operations on lists.
     - `Random rnd = new Random();`: An instance of the `Random` class is created, which is used to generate random numbers.
     - Random numbers are generated inside the loop to select the operation (`operation`), element (`item`) and position (`pos`) in the list.
6. **Performing operations on lists**:
     - Depending on the random number `operation`, one of five operations is performed: adding an element, removing an element, inserting an element, clearing a list, or setting the value of an element by index. For each operation, the corresponding actions are performed on both the array and the chained list.
7. **Output the contents of lists to the console**:
     - After all operations are completed, the contents of the array and chained list are output to the console using the `Print()` methods of the `Arr_list` and `Arr_chain_list` classes, respectively.