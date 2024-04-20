# Ru description
## Техническое задание
1. Списки параметризованные классы `BaseList<t>`
	* `Where (t): IComparable`
2. Сохранение в внешний файл
	* `SaveToFile(string FileName)`
3. Вывод данных из файла
	* `LoadFromFile(string FileName)`
4. Классы исключений ВНЕ BASE_LIST, ARR_LIST AND ETC. ON TESTING ONLY
	* `BadIndexException`
	* `BadFileException`
5. `event ... change`
	* делигаты коллекция хранения ссылок своего рода колокольчик изменений
6. `== != +` по типу первого аргумента
	* `==` list из схожих аргументов
	* `!=` не повторяющиеся аргументы
	* `+` Слияние списков
7. `for each` в интерфейсе `IEnumerable` инструменты списки можно перебирать через for each, перемотка на начало, возврат кол-ва элементов, вывод i-ого элемента, не используя `yield`


# Eng description
## Technical task
1. Lists parameterized classes `BaseList<t>`
	* `Where (t): IComparable`
2. Saving to an external file
	* `SaveToFile(string FileName)`
3. Outputting data from a file
	* `LoadFromFile(string FileName)`
4. Exception classes OUTSIDE BASE_LIST, ARR_LIST AND ETC. ON TESTING ONLY
	* `BadIndexException`
	* `BadFileException`
5. `event...change`
	* delegates are a collection of reference storage, a kind of change bell
6. `== != +` according to the type of the first argument
	* `==` list of similar arguments
	* `!=` non-repeating arguments
	* `+` Merging lists
7. `for each` in the `IEnumerable` interface tools, lists can be iterated through for each, rewind to the beginning, return the number of elements, display the i-th element without using `yield`