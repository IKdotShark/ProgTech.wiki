# Rus description
## Описание
Данная программа выполняет исследование случайных величин и псевдослучайных чисел. Программа генерирует большой массив псевдослучайных чисел, определяет количество повторений первых пяти чисел, вычисляет математическое ожидание и дисперсию массива, а также формирует дискретную случайную величину с заданными значениями и вероятностями.

## Импортируемые модули
random: используется для генерации псевдослучайных чисел.
numpy: используется для вычисления математического ожидания, дисперсии и работы с дискретной случайной величиной.

## Функции
* main()

## Главная функция, которая выполняет следующие задачи:
Генерация большого массива псевдослучайных чисел.
Поиск повторяющихся последовательностей из первых пяти чисел.
Вычисление математического ожидания и дисперсии массива псевдослучайных чисел.
Создание и исследование дискретной случайной величины с заданными значениями и вероятностями.
## Локальные переменные
* n (int): Количество сгенерированных чисел. Значение: 1,000,000.
* random_numbers (list of float): Массив псевдослучайных чисел.
* sequence_to_find (list of float): Первые пять чисел из массива random_numbers, которые используются для поиска повторяющихся последовательностей.
* count (int): Количество повторений последовательности sequence_to_find в массиве random_numbers.
* mean (float): Математическое ожидание массива random_numbers.
* variance (float): Дисперсия массива random_numbers.
* values (list of int): Значения для дискретной случайной величины. Значения: [1, 2, 3, 4, 5].
* probabilities (list of float): Вероятности для дискретной случайной величины. Значения: [0.2, 0.2, 0.2, 0.2, 0.2].
* discrete_random_variable (int): Сгенерированное значение дискретной случайной величины.
* num_samples (int): Количество сгенерированных значений для оценки вероятностей. Значение: 10,000.
* samples (numpy.ndarray): Массив сгенерированных значений дискретной случайной величины.
* unique (numpy.ndarray): Уникальные значения из массива samples.
* counts (numpy.ndarray): Количество появлений каждого уникального значения из массива samples.
* probability_dict (dict): Словарь, содержащий вероятности для каждого значения дискретной случайной величины.

# Eng description
## Description
This program performs the study of random variables and pseudo-random numbers. The program generates a large array of pseudo-random numbers, determines the number of repetitions of the first five numbers, calculates the mathematical expectation and variance of the array, and also generates a discrete random variable with specified values and probabilities.

## Imported modules
random: used to generate pseudo-random numbers.
numpy: Used to calculate expectation, variance, and work with discrete random variables.

## Functions
* main()

## Main function that performs the following tasks:
Generating a large array of pseudorandom numbers.
Finding repeating sequences of the first five numbers.
Calculation of mathematical expectation and variance of an array of pseudorandom numbers.
Creation and study of a discrete random variable with given values and probabilities.
## Local variables
* n (int): Number of numbers generated. Value: 1,000,000.
* random_numbers (list of float): An array of pseudo-random numbers.
* sequence_to_find (list of float): The first five numbers from the random_numbers array, which are used to find repeating sequences.
* count (int): The number of repetitions of sequence_to_find in the random_numbers array.
* mean (float): The expected value of the random_numbers array.
* variance (float): Variance of the random_numbers array.
* values (list of int): Values for a discrete random variable. Values: [1, 2, 3, 4, 5].
* probabilities (list of float): Probabilities for a discrete random variable. Values: [0.2, 0.2, 0.2, 0.2, 0.2].
* discrete_random_variable (int): The generated discrete random variable value.
* num_samples (int): Number of generated values for estimating probabilities. Value: 10,000.
* samples (numpy.ndarray): An array of generated discrete random variable values.
* unique (numpy.ndarray): Unique values from the samples array.
* counts (numpy.ndarray): The number of occurrences of each unique value from the samples array.
* probability_dict (dict): A dictionary containing the probabilities for each value of a discrete random variable.
