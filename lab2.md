# RU description
## Техническое задание
Расширить `lab1` классом
Base list - абстрактный (родитель) класс, должно быть св-во Count, вмещать в себя
* `int Count {get...}`
* `abstract void add`
* `abstract void insert`
* `abstract void Delete`
* `abstract void Clear`
* `abstract int this [int i] {set ; get; }`
* `void print`
* `void Assign (BaseList source)` - перенос из source данных в BaseList
* `void AssignTo (BaseList dest)` - наоборот
*  `abstract BaseList Clone` - для клонирования данных, например `B = A.Clone()` можно сделать дочерним в др class. Или с раним связыванием, не abstract
* `abstract BaseList EmptyClone`
* `virtual void Sort()`- в chainlist не через индексатор (и с др. разные способы сортировки)
* `bool IsEqual(BaseList)` - схожие элементы

# ENG description
## Technical task
Extend `lab1` with class
Base list - abstract (parent) class, must have a Count property, contain
* `int Count {get...}`
* `abstract void add`
* `abstract void insert`
* `abstract void Delete`
* `abstract void Clear`
* `abstract int this [int i] {set ; get; }`
* `void print`
* `void Assign (BaseList source)` - transfer from source data to BaseList
* `void AssignTo(BaseList dest)` - vice versa
* `abstract BaseList Clone` - for cloning data, for example `B = A.Clone()` can be made a child in another class. Or with early binding, not abstract
* `abstract BaseList EmptyClone`
* `virtual void Sort()` - in chainlist not through the indexer (and other different sorting methods)
* `bool IsEqual(BaseList)` - similar elements