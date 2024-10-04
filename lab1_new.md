# Ru description
## 1. **Класс Main**
Файл `Main.java` содержит главный класс программы — `Main`, который служит точкой входа для запуска программы:

- **Метод main**:
    - Создается экземпляр класса `Parser`, который отвечает за парсинг XML-файла с книгами.
    - Вызов метода `parse()` с именем файла (`random_structure_9.xml`), который необходимо обработать. Этот метод считывает XML и создает объекты книг.
    - После этого для каждой книги из списка книг, возвращенного методом `getBooks()`, вызывается метод `toString()`, выводя информацию о книге в консоль.
```java
public class Main {
    public static void main(String[] args) {
        Parser parser = new Parser();
        parser.parse("random_structure_9.xml");

        for (Book book : parser.getBooks()) {
            System.out.println(book.toString());
        }
    }
}
```
## 2. **Класс Parser**
Файл `Parser.java` содержит основную логику программы, которая занимается разбором XML-файла.

- **Parser**:
    - Это основной класс для обработки XML-файла, который содержит список объектов типа `Book`. Он использует метод `parse()` для чтения данных.
    - **Метод `parse(String filePath)`**:
        - Открывает файл по указанному пути, считывает его построчно и использует `switch-case`, чтобы определить тип элемента XML, а затем создает соответствующие объекты.
        - Например, если встречается тег `<book>`, создается новый объект `Book`. Если встречается тег `<author>`, присваивается значение автору книги.
        - При завершении книги (по тегу `</book>`), объект `Book` добавляется в список `books`.
```java
class Parser {
    private List<Book> books = new ArrayList<>();

    public void parse(String filePath) {
        try (BufferedReader br = new BufferedReader(new FileReader(filePath))) {
            String line;
            Book currentBook = null;
            Publisher currentPublisher = null;
            Address currentAddress = null;
            Price currentPrice = null;
            String awards = null;

            while ((line = br.readLine()) != null) {
                line = line.trim();

                switch (getElementType(line)) {
                    case "book":
                        String id = line.replaceAll(".*id=\"|\">", "").trim();
                        currentBook = new Book(id, "", "", 0, "", null, "", null, "", "", "");
                        break;
                    // прочие case для других элементов XML
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

```
**Метод `getElementType(String line)`**:
- Определяет, какой элемент XML передан в строке, возвращая соответствующий ключ, например `"title"`, `"author"`, `"publisher"` и т.д.
## 3. **Другие классы**
Для описания книги и ее составляющих в программе используются вспомогательные классы:
- **Класс `Book`**:
    - Содержит поля для хранения данных о книге: `title`, `author`, `year`, `genre`, `price`, `format`, `publisher`, `translator`, `isbn`, и `awards`.
    - Реализует метод `toString()`, который возвращает строковое представление книги, отображая все ее поля.
- **Класс `Publisher`**:
    - Описывает издателя книги. Содержит поля `name` (название издательства) и `address` (адрес издательства). Адрес реализован в виде отдельного класса.
- **Класс `Address`**:
    - Содержит информацию о городе и стране издателя.
- **Класс `Price`**:
    - Описывает цену книги. Содержит валюту (`currency`) и сумму (`amount`).
## 4. **Общее описание программы**
- Программа предназначена для парсинга XML-файла со списком книг. Каждый элемент книги включает множество полей (название, автор, издатель, цена и т.д.). Программа читает XML и формирует объекты книг, которые затем выводятся на экран. ​
## 5. Выводимое на экран с XML-файлом `random_structure_9.xml`
```Console
------------------------------
Book:
	id: 1
	title: Java Programming
	author: Jane Austen
	year: 2005
	genre: Science
	price: 85.54 USD
	publisher: 
	 - name: Modern Publishing 
	 - address: 
	 -- city: London 
	 -- country: UK
	translator: George Orwell
------------------------------
Book:
	id: 2
	title: Pride and Prejudice
	author: John Doe
	year: 2010
	genre: History
	price: 66.26 EUR
	publisher: 
	 - name: Classic Books 
	 - address: 
	 -- city: London 
	 -- country: Germany
	translator: Jane Austen
	isbn: 978-9-943053558
------------------------------
Book:
	id: 3
	title: Effective Java
	author: Isaac Asimov
	year: 1992
	genre: Programming
	price: 11.41 USD
	format: Audiobook
	translator: George Orwell
	isbn: 978-0-924604160
	awards: Critics' Choice
```
# Eng description
## 1. **Main Class**
The `Main.java` file contains the main class of the program — `Main`, which serves as the entry point for running the program:

- **Main Method**:
- An instance of the `Parser` class is created, which is responsible for parsing the XML file with books.
- Calling the `parse()` method with the name of the file (`random_structure_9.xml`) that needs to be processed. This method reads the XML and creates book objects.
- After that, for each book from the list of books returned by the `getBooks()` method, the `toString()` method is called, displaying information about the book in the console.
```java
public class Main {
    public static void main(String[] args) {
        Parser parser = new Parser();
        parser.parse("random_structure_9.xml");

        for (Book book : parser.getBooks()) {
            System.out.println(book.toString());
        }
    }
}
```
## 2. **Parser Class**
The `Parser.java` file contains the main logic of the program that parses the XML file.

- **Parser**:
- This is the main class for processing an XML file that contains a list of `Book` objects. It uses the `parse()` method to read the data.
- **`parse(String filePath)`** method:
- Opens the file at the specified path, reads it line by line, and uses `switch-case` to determine the type of the XML element, and then creates objects accordingly.
- For example, if the `<book>` tag is encountered, a new `Book` object is created. If the `<author>` tag is encountered, the value is assigned to the author of the book.
- When a book is completed (using the `</book>` tag), the `Book` object is added to the `books` list.
```java
class Parser {
    private List<Book> books = new ArrayList<>();

    public void parse(String filePath) {
        try (BufferedReader br = new BufferedReader(new FileReader(filePath))) {
            String line;
            Book currentBook = null;
            Publisher currentPublisher = null;
            Address currentAddress = null;
            Price currentPrice = null;
            String awards = null;

            while ((line = br.readLine()) != null) {
                line = line.trim();

                switch (getElementType(line)) {
                    case "book":
                        String id = line.replaceAll(".*id=\"|\">", "").trim();
                        currentBook = new Book(id, "", "", 0, "", null, "", null, "", "", "");
                        break;
                    // other case for all elements of XML
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    } 
```
**Method `getElementType(String line)`**:
- Determines which XML element is passed in the line, returning the corresponding key, such as `"title"`, `"author"`, `"publisher"`, etc.
## 3. **Other classes**
To describe a book and its components, the program uses auxiliary classes:
- **Class `Book`**:
- Contains fields for storing data about the book: `title`, `author`, `year`, `genre`, `price`, `format`, `publisher`, `translator`, `isbn`, and `awards`.
- Implements the `toString()` method, which returns a string representation of the book, displaying all its fields.
- **`Publisher`` class**:
- Describes the publisher of the book. Contains the `name` (publisher name) and `address` (publisher address) fields. The address is implemented as a separate class.
- **`Address`` class**:
- Contains information about the city and country of the publisher.
- **`Price`` class**:
- Describes the price of the book. Contains the currency (`currency`) and the amount (`amount`).
## 4. **General description of the program**
- The program is designed to parse an XML file with a list of books. Each book element includes many fields (title, author, publisher, price, etc.). The program reads the XML and forms book objects, which are then displayed on the screen.​ 
## 5. Displayed on the screen with the XML file `random_structure_9.xml`
 ```Console
------------------------------
Book:
	id: 1
	title: Java Programming
	author: Jane Austen
	year: 2005
	genre: Science
	price: 85.54 USD
	publisher: 
	 - name: Modern Publishing 
	 - address: 
	 -- city: London 
	 -- country: UK
	translator: George Orwell
------------------------------
Book:
	id: 2
	title: Pride and Prejudice
	author: John Doe
	year: 2010
	genre: History
	price: 66.26 EUR
	publisher: 
	 - name: Classic Books 
	 - address: 
	 -- city: London 
	 -- country: Germany
	translator: Jane Austen
	isbn: 978-9-943053558
------------------------------
Book:
	id: 3
	title: Effective Java
	author: Isaac Asimov
	year: 1992
	genre: Programming
	price: 11.41 USD
	format: Audiobook
	translator: George Orwell
	isbn: 978-0-924604160
	awards: Critics' Choice
```