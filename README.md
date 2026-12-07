# First Python Works

**[Русская версия](#ru)** · **[English version](#en)**

> Архив первых Python-программ и учебных материалов Владимира Моденова: от арифметики и строк до ООП, пакетов, сериализации и продвинутых приёмов.
>
> An archive of Vladimir Modenov's first Python programs and learning materials: from arithmetic and strings to OOP, packages, serialization, and advanced techniques.

**Автор / Author:** Vladimir Modenov

**© Vladimir Modenov, 2022-2026**

---

<a id="ru"></a>

## Русская версия

**Содержание**

1. [О репозитории](#ru-about)
2. [Структура репозитория и папки](#ru-structure)
3. [Требования и быстрый запуск](#ru-quick-start)
4. [17 программ в корневом каталоге](#ru-root-programs)
5. [Учебные ноутбуки](#ru-notebooks)
6. [Python-модули, пакеты и тесты](#ru-modules-tests)
7. [Как устроены и запускаются материалы](#ru-how-it-works)
8. [Известные особенности и ограничения](#ru-limitations)
9. [Среды разработки](#ru-ides)
10. [Авторство](#ru-author)

<a id="ru-about"></a>

### 1. О репозитории

**First Python Works** — это не единое приложение, а личный архив первых программ и конспектов по Python. Здесь собраны независимые консольные скрипты, интерактивные Jupyter-ноутбуки, учебные пакеты и небольшой набор модульных тестов. Материалы показывают постепенное изучение языка: числа и переменные → строки и файлы → коллекции и циклы → функции → исключения → ООП → пакеты → продвинутые темы.

В репозитории находятся:

| Материалы | Количество | Назначение |
| --- | ---: | --- |
| Python-скрипты в корне | 17 | Ранние самостоятельные консольные программы |
| Основные ноутбуки в `PythonCourse-Scripts/` | 45 | Учебные примеры и домашние задания по семи разделам |
| Отдельные ноутбуки в `notebooks/` | 3 | Ранние заметки по булевым значениям, математике и основам |
| Всего исходных `.py` | 25 | 17 корневых скриптов и 8 файлов модулей/тестов |
| Файлы настроек `.idea/` | 5 | Конфигурация проекта PyCharm |
| Файл настроек `.vscode/` | 1 | Настройка предупреждения о limite Git в VS Code |

Нумерация разделов курса начинается с `02`: каталога `01` внутри `PythonCourse-Scripts/` нет. Корневые скрипты и папка `notebooks/` хранятся отдельно от структурированного курса.

Для выполнения примеров достаточно стандартной библиотеки Python. Jupyter нужен только для `.ipynb`; PyCharm и VS Code — необязательные среды разработки. Файлов `requirements.txt`, `pyproject.toml`, `setup.py` и отдельного `LICENSE` в репозитории нет.

<a id="ru-structure"></a>

### 2. Структура репозитория и папки

```text
.
├── 1-Delenie.py … 17-def-try-except.py       # 17 корневых скриптов
├── PythonCourse-Scripts/                     # структурированный учебный курс
│   ├── 02-Python Basics/                     # 9 ноутбуков
│   ├── 03-Collections, loops and logic in Python/  # 12 ноутбуков
│   ├── 04-Functions and Modules/             # 7 ноутбуков
│   ├── 05-Exceptions/                        # 1 ноутбук + тесты FizzBuzz
│   ├── 06-OOP/                               # 8 ноутбуков
│   ├── 07-Modules and Packages/              # 1 ноутбук + 2 демонстрационных пакета
│   ├── 08-Advanced/                          # 7 ноутбуков
│   ├── .ipynb_checkpoints/                   # старые автоматические снимки
│   └── __pycache__/                          # сохранённый байткод Python 3.7
├── notebooks/                                # 3 ранних ноутбука
│   └── .ipynb_checkpoints/                   # автоматические снимки
├── .idea/                                    # настройки PyCharm
├── .vscode/                                  # настройки VS Code
└── README.md
```

#### Корневой каталог

Содержит 17 файлов `.py` с номерами от 1 до 17. Это самостоятельные программы: каждая запускается отдельно, запрашивает данные при необходимости и печатает результат в консоль. Подробный разбор находится в [разделе 4](#ru-root-programs).

#### `PythonCourse-Scripts/`

Основная часть репозитория — учебный курс из семи тематических папок. Внутри находятся как `.ipynb`, так и несколько обычных `.py`-файлов:

| Папка | Содержимое |
| --- | --- |
| `02-Python Basics` | 9 ноутбуков: арифметика, переменные, `bool`/`None`, строки, форматирование, сравнения, файлы, `str` и `bytes` |
| `03-Collections, loops and logic in Python` | 12 ноутбуков: списки, словари, `OrderedDict`, кортежи, `namedtuple`, условия, множества, циклы, list comprehension и две игры |
| `04-Functions and Modules` | 7 ноутбуков: `help()`, встроенные функции, свои функции, `lambda`/`map`/`filter`, области видимости, декораторы и римские числа |
| `05-Exceptions` | Ноутбук об исключениях и подпапка `02-UnitTesting` с реализацией FizzBuzz и тремя тестами |
| `06-OOP` | 8 ноутбуков: классы, атрибуты и методы, свойства, статические члены, наследование, ABC, магические методы и крестики-нолики |
| `07-Modules and Packages` | Ноутбук о `__new__`/`__init__` и два дерева Python-модулей: `MainPackage` и `ModulesDemo` |
| `08-Advanced` | 7 ноутбуков: PDB, `datetime`, Singleton, `pickle`, дополнительные dunder-методы, копирование объектов и `Enum` |

Внутри `05-Exceptions/02-UnitTesting/` находятся `fizz_buzz.py`, `fizz_buzz_tests.py` и каталог `__pycache__`. Внутри `07-Modules and Packages/` находятся:

```text
MainPackage/
├── __init__.py
├── main_script.py
└── SubPackage/
    ├── __init__.py
    └── subscript.py

ModulesDemo/
├── converter.py
└── program.py
```

#### `notebooks/`

Ранние независимые заметки, не входящие в нумерацию курса:

| Файл | Содержимое |
| --- | --- |
| `Bool.ipynb` | Булевы значения, результат сравнения и `type()` |
| `Math.ipynb` | Арифметика, остаток, степень, переменные и полупериметр треугольника |
| `Vovkin.ipynb` | Приветствие, поиск максимума из трёх чисел, управляющие последовательности `\n`, `\r`, `\t`; некоторые ячейки повторяются |

#### `.ipynb_checkpoints/` и `__pycache__/`

`.ipynb_checkpoints/` — служебные папки Jupyter с автоматическими снимками ноутбуков. В репозитории сохранены 63 файла `*-checkpoint.ipynb` и один служебный файл `.ipynb-checkpoint`. В верхней папке снимков есть старые названия, которых нет среди основных материалов курса, например заметки про XML, JSON и `FirstPythonTest`. Эти снимки не являются отдельным учебным разделом и не гарантируют соответствие текущей версии ноутбука.

`__pycache__/` содержит скомпилированный байткод с суффиксом `cpython-37`. Он сохранён в Git, но не нужен для чтения или запуска исходников и не переносится между версиями Python. Основными материалами следует считать `.py` и `.ipynb`, а не кеши и контрольные точки.

#### `.idea/` и `.vscode/`

| Файл | Назначение |
| --- | --- |
| `.idea/Python.iml` | Описание Python-модуля; выбран Python 3.10, папка `venv` исключена из индекса |
| `.idea/misc.xml` | Указание Project SDK `Python 3.10 (Python)` |
| `.idea/modules.xml` | Подключение модуля `Python.iml` |
| `.idea/vcs.xml` | Настройка интеграции проекта с Git |
| `.idea/inspectionProfiles/profiles_settings.xml` | Отключение проектного inspection-профиля; используются стандартные настройки |
| `.vscode/settings.json` | `git.ignoreLimitWarning: true` — отключение предупреждения о большом числе файлов в Git |

<a id="ru-quick-start"></a>

### 3. Требования и быстрый запуск

#### Версия Python

Метаданные ноутбуков сохранялись в Python **3.7.1–3.7.6**, а настройки PyCharm указывают на **Python 3.10**. Поэтому материалы исторически относятся к Python 3.7, но большинство примеров можно запускать и в более новых версиях Python 3. Совместимость со всеми будущими версиями не заявляется; вывод, оформление календаря и некоторые детали поведения могут отличаться.

Для запуска нужен установленный `python`. Проверить версию можно так:

```bash
python --version
```

#### Зависимости

| Что запускается | Что нужно |
| --- | --- |
| Корневые `.py` | Python; только стандартная библиотека |
| `fizz_buzz.py` и тесты | Python; `unittest` входит в стандартную библиотеку |
| Демонстрационные модули | Python; только стандартная библиотека |
| `.ipynb` | Jupyter Notebook или JupyterLab, либо поддержка ноутбуков в IDE |

Отдельный файл зависимостей не требуется. Если Jupyter ещё не установлен, его можно установить отдельно:

```bash
python -m pip install jupyterlab
```

Эта команда не устанавливает сам репозиторий и не добавляет внешние библиотеки в примеры.

#### Получение кода

```bash
git clone https://github.com/modenov/First-Python-Works.git
cd First-Python-Works
```

#### Запуск корневых программ

Запускайте файлы из корня репозитория. Кавычки важны для имён с пробелами, дефисами и скобками:

```bash
python "1-Delenie.py"
python "3-f(x).py"
python "5-Credit.py"
python "10-Calendar.py"
python "16-Game-guess-a-numer.py"
python "17-def-try-except.py"
```

Программы не принимают аргументы командной строки: все необходимые данные они запрашивают через `input()`. После ввода каждого числа нажимайте Enter.

#### Запуск тестов

```bash
python -m unittest discover -s "PythonCourse-Scripts/05-Exceptions/02-UnitTesting" -p "*_tests.py" -v
```

Ожидаемый результат — три успешных теста: `test_fizz`, `test_buzz`, `test_fizzbuzz`.

#### Запуск ноутбуков

Из корня репозитория:

```bash
jupyter lab
```

В открывшемся интерфейсе выберите нужный `.ipynb`. Ячейки выполняются последовательно комбинацией **Shift+Enter**; при этом сохраняется состояние переменных между ячейками. Альтернативная команда — `jupyter notebook`.

#### Импорт модуля конвертера

`ModulesDemo/program.py` в текущем виде содержит ошибку: строка `import converter` закомментирована, но `converter` используется. Сам модуль можно импортировать, перейдя в его каталог:

```bash
cd "PythonCourse-Scripts/07-Modules and Packages/ModulesDemo"
python -c "import converter; print(converter.to_inches(10))"
```

Результат — приблизительно `3.93701`, поскольку 10 см умножаются на коэффициент перевода в дюймы.

<a id="ru-root-programs"></a>

### 4. 17 программ в корневом каталоге

Все программы ниже — синхронные консольные примеры. Если указано «без ввода», скрипт сразу выполняет демонстрационные действия. Имена файлов сохранены в оригинальном написании.

| Файл | Что делает и как работает |
| --- | --- |
| [`1-Delenie.py`](<1-Delenie.py>) | Запрашивает два целых числа и находит частное. Если делитель не равен нулю, печатает результат `a / b`; при нуле сообщает, что ответа нет. Некорректный ввод не обрабатывается. |
| [`2-Summa.py`](<2-Summa.py>) | Вычисляет сумму и произведение цифр трёхзначного числа. Разделяет число на сотни, десятки и единицы через `//` и `%`, затем печатает обе величины. Первый приглашающий `input()` сразу перезаписывается и фактически не используется; проверка трёхзначности отсутствует. |
| [`3-f(x).py`](<3-f(x).py>) | Вычисляет кусочно-заданную функцию: `2*x - 10` при `x > 0`, `0` при `x == 0`, `2*abs(x) - 1` при `x < 0`. |
| [`4-What-is-bigger.py`](<4-What-is-bigger.py>) | Запрашивает три целых числа и находит максимум. Начинает с первого числа и последовательно сравнивает его со вторым и третьим. |
| [`5-Credit.py`](<5-Credit.py>) | Считает итоговую сумму простого процента: `P + P / 100 * rate * years`. Печатает результат в рублях. Это не расчёт аннуитетного платежа, не капитализация процентов и не график погашения. |
| [`6-strings.py`](<6-strings.py>) | Демонстрирует строки без пользовательского ввода: `len`, положительную и отрицательную индексацию, срезы с шагом, разворот, повторение, `upper`, `lower`, `split`, конкатенацию, `.format()` и форматирование дробного числа. |
| [`7-String-Separate.py`](<7-String-Separate.py>) | Разделяет строку `12;10;8;10` по `;`, а полное имя — по пробелу. Печатает списки строк и их тип. Числовые элементы не преобразуются в `int`; вызов `sys.getfilesystemencoding()` выполняется, но результат не используется. |
| [`8-Input.py`](<8-Input.py>) | Запрашивает имя, возраст, город и прощание. Выводит ответ через `.format()` и f-строку, затем проверяет прощание только для вариантов `пока`, `Пока`, `ПОКА`. Диалог содержит грубые и оскорбительные выражения. |
| [`9-Math.py`](<9-Math.py>) | Запрашивает число с плавающей точкой и сравнивает округление: `round()`, `math.floor()` и `math.ceil()`. |
| [`10-Calendar.py`](<10-Calendar.py>) | Запрашивает год и месяц, преобразует ввод в `int` и печатает календарь через `calendar.month()`. Название месяца зависит от локали; неверные значения вызывают исключение. |
| [`11-if-else-elif.py`](<11-if-else-elif.py>) | Сравнивает два целых числа через `if`/`elif`/`else`, сообщает, какое больше, или что они равны. Для целых чисел заключительный `else` недостижим: три проверки покрывают все случаи. |
| [`12-Set.py`](<12-Set.py>) | Создаёт множество, показывает его тип, размер и добавление элемента, затем преобразует список с дубликатами в `set`. Иллюстрирует удаление повторов; порядок вывода множества не гарантирован. |
| [`13-for.py`](<13-for.py>) | Запрашивает верхнюю границу и перебирает `range(1, a + 1)`, определяя чётность через `% 2`. Затем обходит список кортежей `(имя, возраст)` с распаковкой. |
| [`14-while.py`](<14-while.py>) | Демонстрирует цикл `while`: печатает `x` от 0 до 9 и увеличивает его на 1 на каждой итерации. |
| [`15-rows.py`](<15-rows.py>) | Запрашивает количество строк и печатает треугольник из звёздочек: 1, 2, 3 и т. д. Приглашение к вводу на английском, как и комментарий в файле. |
| [`16-Game-guess-a-numer.py`](<16-Game-guess-a-numer.py>) | Игра «Угадай число»: `random.randint(1, 50)` загадывает число, у пользователя есть 6 попыток. После каждой попытки программа сообщает «мало», «много» или поздравляет; при успехе или исчерпании попыток цикл завершается. |
| [`17-def-try-except.py`](<17-def-try-except.py>) | Запрашивает делимое и делитель, вызывает функцию `divide()` с `try`/`except ZeroDivisionError`. При корректном делении возвращает частное; при нуле печатает сообщение с нецензурной лексикой и неявно возвращает `None`. |

<a id="ru-notebooks"></a>

### 5. Учебные ноутбуки

#### 5.1. Папка `notebooks/`

| Ноутбук | Темы и работа кода |
| --- | --- |
| `Bool.ipynb` | Сравнение `2 == 2`, сохранение результата в переменную и вывод её типа. Показывает, что логическое выражение возвращает `bool`. |
| `Math.ipynb` | `round`, проверка чётности через `%`, возведение в степень, присваивание переменных и вычисление полупериметра `(a + b + c) / 2`. |
| `Vovkin.ipynb` | Печать приветствий, ввод трёх чисел и поиск максимума, создание строк с `\n`, `\r` и `\t`. Часть ячеек намеренно или случайно продублирована. |

#### 5.2. `02-Python Basics` — 9 ноутбуков

| Ноутбук | Темы и работа кода |
| --- | --- |
| `01-Numbers and Simple Math.ipynb` | Сложение, вычитание, деление, умножение, остаток, степень, приоритет операций и скобки. Отдельно показаны большие степени `2**32` и `2**64`. |
| `02-Variables.ipynb` | Создание и переназначение переменных, арифметика, `type()`, целые/дробные числа и строки. Содержит закомментированное несовместимое сложение и вычисление площади треугольника по формуле Герона через `math.sqrt`. |
| `03-Bool and None.ipynb` | `True`, `False`, сравнения, тип `bool`, переменная `are_equal`, присваивание `None` и комментарий о проверке соединения с базой данных. |
| `04-Basics of Strings.ipynb` | Кавычки, экранирование, raw-строки, `str()`, индексация, срезы, неизменяемость строк, конкатенация, повторение, `%` и `.format()`. |
| `05-String Functions.ipynb` | `len`, `count`, `capitalize`, `upper`, `lower`, проверки регистра, `find` с границами, `isalnum`, `isalpha`, `isspace`, `strip`, `startswith`, `endswith`, `split` и `partition`. |
| `06-Formatting Strings.ipynb` | Автоматические, позиционные и именованные поля `.format()`, точность дробных чисел и f-строки. |
| `07-Comparison Operators.ipynb` | Операторы `<`, `<=`, `>`, `>=`, `==`, `!=`, сравнение строк без учёта регистра, цепочки сравнений, `and`, `or`, `not` и практический пример проверки прав доступа. |
| `08-Files Basics.ipynb` | Создание `sample.txt` через магическую команду Jupyter `%%writefile`, `open`, `read`, `readlines`, `seek`, `close`, менеджер контекста `with`, режимы `r`, `w`, `a`, `r+`, `w+`. Есть жёстко заданный Windows-путь, который нужно заменить. |
| `09-str and bytes.ipynb` | ASCII/Unicode, `ord`/`chr`, кодирование в ASCII/UTF-8/UTF-16, различие `str` и `bytes`, индексация, `bytearray`, `decode`, двоичная запись и чтение `C:\tmp\btest.bin`. |

#### 5.3. `03-Collections, loops and logic in Python` — 12 ноутбуков

| Ноутбук | Темы и работа кода |
| --- | --- |
| `01-List Basics.ipynb` | Создание списков, индексация и срезы, конкатенация, изменение элементов, `append`, `pop`, `sort`, `sorted`, `reverse`, `insert`, `index`, `count`, `copy`, `clear`. Сохранены ошибки от промежуточных вариантов кода. |
| `02-Dictionary Basics.ipynb` | Словари шахматистов, два способа создания, доступ по ключу, `get`, добавление, обновление, `del`, `keys`, `values`, `items`, копирование, циклы, `pop`, `popitem`, `setdefault`. |
| `03-dict vs OrderedDict - demo.ipynb` | Сравнение равенства словарей с разным порядком вставки и поведения `OrderedDict`, где порядок участвует в сравнении. |
| `04-Tuples.ipynb` | Кортеж как неизменяемая последовательность, длина, индексация, сравнение со списком и попытка изменить элемент, приводящая к `TypeError`. |
| `05-namedtuple.ipynb` | Обычные кортежи и `collections.namedtuple`; именованные поля `name`, `age`, `rating` вместо доступа только по индексу. |
| `06-If Elif Else.ipynb` | Условные операторы и выбор ветки по введённому названию вымышленной расы. |
| `07-Sets.ipynb` | Множества и устранение дубликатов, `add`, `in`, `issubset`, `issuperset`, `isdisjoint`, объединение, пересечение, разность, симметрическая разность, `update`, `remove`, `discard`, `pop`, `clear`. |
| `08-For Loops.ipynb` | Обход списков, `range`, `enumerate`, строк и словарей, распаковка кортежей, вложенные циклы и поиск пар чисел с нулевой суммой. |
| `09-List Comprehension.ipynb` | Создание списков вместо циклов `append`, фильтрация, преобразование сантиметров в дюймы, условные выражения и генерация пар с нулевой суммой. |
| `10-While Loop.ipynb` | `while`, `while ... else`, `break`, `continue` и `pass` на числовых примерах. |
| `11-HW-Guess Number.ipynb` | Домашнее задание «Угадай число»: случайное число 1–50 и не более 6 попыток. Аналогично корневому скрипту №16, но с английскими сообщениями. |
| `12-Game In Sticks.ipynb` | Игра для двух игроков за одним экраном: сначала 10 палочек, за ход можно взять 1–3, взявший последнюю проигрывает. Показаны два варианта — единый цикл и вариант с вспомогательными функциями. |

#### 5.4. `04-Functions and Modules` — 7 ноутбуков

| Ноутбук | Темы и работа кода |
| --- | --- |
| `01-Methods - Help.ipynb` | Использование `help()` и документации методов списка; вызов `append()` без аргумента демонстрирует `TypeError`. |
| `02-Python Built-In Functions.ipynb` | `abs`, `max`, `min`, `pow`, `round`, `sum`, `hex`, `oct`, `bin`, `all`, `any`, `zip`, `dict`, `input`, `ord`, `chr`; идеи короткого замыкания при работе с итерируемыми объектами. |
| `03-Methods Intro.ipynb` | Объявление функций, аргументы по умолчанию, разница между `print` и `return`, палиндром, расчёт налогов, `*args` и `**kwargs`. |
| `04-Lambdas. Map and Filter.ipynb` | Передача функций как аргументов, ленивые `map` и `filter`, преобразование и фильтрация последовательностей, `lambda`. Ячейка с многострочной `lambda` намеренно приводит к `SyntaxError`. |
| `05-Nested Functions and Scope.ipynb` | Вложенные функции, поиск имён по правилу LEGB, локальные и глобальные переменные, `global` и рекомендация реже использовать глобальное состояние. |
| `06-Decorators.ipynb` | Функции как объекты, замыкания, декоратор `log_decorator`, синтаксис `@` и декоратор измерения времени через `timeit` и `time.sleep`. |
| `07-Roman Numerals.ipynb` | `parse_roman()` проходит по символам римского числа: если меньшая цифра стоит перед большей, она вычитается, иначе прибавляется. Проверяются числа I, IV, IX, XIV, XCIV и другие. Валидация строки не выполняется. |

#### 5.5. `05-Exceptions` — 1 ноутбук и модульные тесты

| Материал | Темы и работа кода |
| --- | --- |
| `01-Errors and Exceptions Handling.ipynb` | `try`/`except`/`else`/`finally`, деление на ноль, преобразование пользовательского ввода, чтение файла и повторный запрос числа. Примеры местами незавершены и содержат жёстко заданные Windows-пути. |
| `02-UnitTesting/fizz_buzz.py` | Функция `get_reply(number)`: делимость на 3 и 5 → `FizzBuzz`, только на 3 → `Fizz`, только на 5 → `Buzz`, иначе пустая строка. |
| `02-UnitTesting/fizz_buzz_tests.py` | Три теста `unittest`: 6 → `Fizz`, 10 → `Buzz`, 15 → `FizzBuzz`. |

#### 5.6. `06-OOP` — 8 ноутбуков

| Ноутбук | Темы и работа кода |
| --- | --- |
| `01-Class Basics.ipynb` | Класс `Character`, создание экземпляра, `__init__`, `self`, атрибуты `race`, `damage`, `armor`, значения по умолчанию и именованные аргументы. |
| `02-Attributes and Methods.ipynb` | Общие атрибуты класса `max_speed` и `dead_health`, здоровье персонажа, методы `hit`, `is_dead`, `set_speed`. Последний метод содержит ошибку работы с глобальной переменной. |
| `03-Constants, Protected & Private Attributes, Properties.ipynb` | Соглашения об именовании, `__race` и name mangling, `_health`, свойства `@property`, read-only атрибуты и setter `current_speed`, ограничивающий скорость диапазоном 0–100. |
| `04-Static Attributes.ipynb` | Отличие атрибута экземпляра от атрибута класса, `classmethod` и `staticmethod` на примере `Date`, полиморфизм в `DateTime`, преобразование `str`/`bytes` в `StrConverter`. |
| `05-Inheritance and Polymorphism.ipynb` | Базовый `Shape`, наследники `Rectangle` и `Triangle`, переопределение методов, площадь и периметр, полиморфный вызов `draw()` и вариант абстрактного класса через `NotImplementedError`. |
| `06-Abstract Classes - ABC.ipynb` | `ABC` и `@abstractmethod`, запрет создания `Shape`, реализация методов в `Triangle`, вызов `super()` в `drag()`. |
| `07-Dunder or Magic Methods.ipynb` | Знакомство с `__init__`, `__len__`, `__str__`, `__del__` и другими специальными методами; вызов `len()` для объекта без `__len__` приводит к ошибке. |
| `08-HW-Crosses and Noughts.ipynb` | Домашнее задание «Крестики-нолики»: поле из 9 элементов, вывод поля, 8 выигрышных комбинаций, определение победителя и поочерёдный ввод ходов X и O. |

#### 5.7. `07-Modules and Packages` — 1 ноутбук и два дерева модулей

| Материал | Темы и работа кода |
| --- | --- |
| `__new__ and __init__.ipynb` | Создание объекта, отличие этапа создания в `__new__` от инициализации в `__init__`, сохранение единственного экземпляра в `_instance`. |

`MainPackage/main_script.py` определяет `hello_main()`, а `MainPackage/SubPackage/subscript.py` — `hello_subscript()`. Функция `hello_indeed()` вложена в `hello_subscript()` и не является отдельной функцией модуля. Оба `__init__.py` пусты и служат маркерами пакетов. Готовой программы, которая вызывает эти функции, нет.

`ModulesDemo/converter.py` содержит три функции перевода: сантиметры в дюймы, километры в мили и градусы Цельсия в градусы Фаренгейта. `ModulesDemo/program.py` должен был продемонстрировать импорт и вызов `to_inches(10)`, но в сохранённой версии строка импорта закомментирована, поэтому файл падает с `NameError`.

#### 5.8. `08-Advanced` — 7 ноутбуков

| Ноутбук | Темы и работа кода |
| --- | --- |
| `01-Debug with PDB.ipynb` | `import pdb` и две точки `pdb.set_trace()`, после чего выполнение останавливается для интерактивной отладки. Приведена шпаргалка по командам отладчика. |
| `02-datetime.ipynb` | `date`, `time`, `datetime`, `timedelta`, текущие дата и время, `replace`, разбор через `strptime`, форматирование через `strftime`, локали и приблизительный расчёт возраста. |
| `03-Singleton Design Pattern.ipynb` | Повторяет пример из раздела про пакеты: `__new__` возвращает один и тот же объект, поэтому изменение `race` видно через обе ссылки. |
| `04-Pickling - Demo.ipynb` | Сериализация объекта `Character` в `C:\tmp\game_state1.bin` через `pickle.dump`, обнуление ссылки и восстановление через `pickle.load`; `__setstate__` задаёт значения атрибутов. |
| `05-Additional Dunder Methods.ipynb` | Различие `repr()` и `str()`, собственные `__repr__`, `__str__`, `__eq__` и восстановление экземпляра через `eval(repr(c))`. |
| `06-copy and deepcopy.ipynb` | Поверхностное копирование вложенных списков, `copy.copy`, `copy.deepcopy`, собственные `__copy__` и `__deepcopy__` для класса `Line`. |
| `07-Enum.ipynb` | `Enum`, `IntEnum`, `IntFlag`, доступ по имени и значению, сравнение и битовые комбинации цветов. Ячейка с `Planet` оформлена как интерактивная консольная расшифровка с `>>>`, а не как обычный исполняемый Python-код. |

<a id="ru-modules-tests"></a>

### 6. Python-модули, пакеты и тесты

Помимо корневых скриптов и ноутбуков, в репозитории есть 8 обычных `.py`-файлов:

| Файл | Роль |
| --- | --- |
| `PythonCourse-Scripts/05-Exceptions/02-UnitTesting/fizz_buzz.py` | Реализация правила FizzBuzz |
| `PythonCourse-Scripts/05-Exceptions/02-UnitTesting/fizz_buzz_tests.py` | Три модульных теста |
| `PythonCourse-Scripts/07-Modules and Packages/MainPackage/__init__.py` | Пустой маркер пакета |
| `PythonCourse-Scripts/07-Modules and Packages/MainPackage/main_script.py` | Функция `hello_main()` |
| `PythonCourse-Scripts/07-Modules and Packages/MainPackage/SubPackage/__init__.py` | Пустой маркер вложенного пакета |
| `PythonCourse-Scripts/07-Modules and Packages/MainPackage/SubPackage/subscript.py` | Функция `hello_subscript()` и вложенная `hello_indeed()` |
| `PythonCourse-Scripts/07-Modules and Packages/ModulesDemo/converter.py` | Три функции преобразования единиц и температуры |
| `PythonCourse-Scripts/07-Modules and Packages/ModulesDemo/program.py` | Незавершённый пример импорта конвертера |

Алгоритм FizzBuzz проверяет сначала совместную делимость на 3 и 5, затем делимость на 3 и на 5. Порядок важен: если сначала вернуть `Fizz` или `Buzz`, число 15 не будет классифицировано как `FizzBuzz`.

Конвертер использует приближённые коэффициенты `0.393701` дюйма на сантиметр и `0.621371` мили на километр. Для температуры применяется формула `F = C * 9 / 5 + 32`. Ни одна из этих функций не выполняет ввод-вывод: они только возвращают значение.

<a id="ru-how-it-works"></a>

### 7. Как устроены и запускаются материалы

#### Консольные скрипты

Каждый корневой `.py` исполняется интерпретатором сверху вниз. Переменные находятся в модульной области, ввод и вывод выполняются через `input()`/`print()`. Программы не сохраняют пользовательские данные между запусками, не используют аргументы командной строки и не образуют единый проект с общей точкой входа.

#### Ноутбуки

`.ipynb` — это JSON-документ с ячейками двух основных типов:

- **markdown** — пояснения, списки и правила;
- **code** — исходный код, сохранённые результаты и номер выполнения.

Ячейки одного ноутбука используют общее состояние ядра. Поэтому простой пример можно разбить на определение класса в одной ячейке и создание экземпляра в следующей. Однако некоторые учебные ячейки намеренно содержат ошибки, а переменные переопределяются по ходу объяснения. Запуск всего ноутбука сверху вниз не всегда воспроизводит сохранённый вывод.

Магические команды, например `%%writefile`, работают в Jupyter/IPython, но не являются обычным синхтаксисом Python для запуска через `python file.py`. Интерактивный `input()` также ожидает ввод в консоли ядра.

#### Файлы и побочные эффекты

Примеры с файлами создают или изменяют данные в текущем рабочем каталоге либо по указанному абсолютному пути. Перед запуском учитывайте:

- `08-Files Basics.ipynb` создаёт `sample.txt` и `abracadabra.txt`;
- `09-str and bytes.ipynb` использует `C:\tmp\btest.bin`;
- `01-Errors and Exceptions Handling.ipynb` обращается к `C:\tmp\abracadabra.txt`;
- `04-Pickling - Demo.ipynb` использует `C:\tmp\game_state1.bin`.

На Linux/macOS эти Windows-пути нужно заменить на локальные, например через `pathlib.Path`. Имя файла, открытого программой, не обязательно совпадает с именем ноутбука: ориентируйтесь на код ячейки.

<a id="ru-limitations"></a>

### 8. Известные особенности и ограничения

Репозиторий является учебным архивом, а не production-пакетом. При чтении и запуске полезно помнить следующее:

1. **Неполная валидация ввода.** Большинство корневых программ сразу вызывает `int(input())` или `float(input())`. Строка вместо числа вызывает `ValueError`; деление на ноль обработано только в отдельных примерах.
2. **Сохранённые ошибки — часть обучения.** В ноутбуках остались `TypeError`, `ValueError`, `KeyError`, `AttributeError`, `SyntaxError` и `NotImplementedError`. Они часто нужны, чтобы показать границу поведения объекта или незавершённый этап примера.
3. **Не все примеры закончены.** `program.py` использует неимпортированный `converter`; некоторые ячейки про исключения и свойства требуют ручной доработки.
4. **Старые пути и локали.** Несколько примеров рассчитаны на Windows и `C:\...`. Календарь и форматирование дат зависят от локали.
5. **Ошибки в учебных фрагментах.** В игре «Палочки» функция `switch_player_turn(turn)` использует глобальную `player_turn`, а не параметр `turn`. В `Triangle.area()` из ноутбука про ABC используется `math` без импорта. В декораторе времени результат обёрнутой функции не возвращается.
6. **Игры упрощены.** «Угадай число» не обрабатывает нечисловой ввод. В крестики-нолики не проверяются занятость клетки, диапазон индекса и ничья; ходы вводятся числами от 0 до 8.
7. **`pickle` требует доверия к данным.** Не загружайте pickle-файлы из недоверенных источников: десериализация может выполнять код.
8. **Тестовое покрытие небольшое.** Автоматические тесты есть только для FizzBuzz и проверяют три положительных случая, но не пустую строку, ноль, отрицательные числа и границы.
9. **Кеши не являются исходниками.** Сохранённые `.pyc` относятся к Python 3.7. Контрольные точки Jupyter могут содержать устаревшие версии и дополнительные старые темы.
10. **Некоторые диалоги содержат ненормативную лексику.** Это ранние развлекательные примеры, а не рекомендуемый стиль пользовательского интерфейса.
11. **Нет системы сборки и CI.** Репозиторий не устанавливается через `pip`, не содержит манифеста пакета и автоматического конвейера проверки всех ноутбуков.

<a id="ru-ides"></a>

### 9. Среды разработки

По информации из исходного README автор использовал:

- **PyCharm Community Edition** — в `.idea/` сохранён Python SDK 3.10;
- **Visual Studio Code** — в `.vscode/` сохранена только настройка `git.ignoreLimitWarning`.

Это не обязательные инструменты. JupyterLab/Jupyter Notebook подходят для интерактивных материалов, а корневые скрипты можно запускать в любом редакторе с терминалом. `.idea/` и `.vscode/` не влияют на выполнение Python-кода.

<a id="ru-author"></a>

### 10. Авторство

- **Автор:** Vladimir Modenov (Владимир Моденов)
- **Период:** 2022-2026
- **Название:** First Python Works

**© Vladimir Modenov, 2022-2026.**

Репозиторий объединяет первые программы и учебные заметки автора. Указание авторства не заменяет отдельный файл лицензии: в репозитории он отсутствует, поэтому условия использования должны согласовываться с правообладателем.

---

<a id="en"></a>

## English version

**Table of contents**

1. [About the repository](#en-about)
2. [Repository structure and folders](#en-structure)
3. [Requirements and quick start](#en-quick-start)
4. [The 17 root-level programs](#en-root-programs)
5. [Learning notebooks](#en-notebooks)
6. [Python modules, packages, and tests](#en-modules-tests)
7. [How the materials are organized and run](#en-how-it-works)
8. [Known quirks and limitations](#en-limitations)
9. [Development environments](#en-ides)
10. [Authorship and attribution](#en-author)

<a id="en-about"></a>

### 1. About the repository

**First Python Works** is not a single application. It is a personal archive of early Python programs and study notes. The repository contains independent console scripts, interactive Jupyter notebooks, educational packages, and a small test suite. The materials follow a learning progression: numbers and variables → strings and files → collections and loops → functions → exceptions → OOP → packages → advanced topics.

The repository includes:

| Material | Count | Purpose |
| --- | ---: | --- |
| Python scripts in the repository root | 17 | Early standalone console programs |
| Main notebooks in `PythonCourse-Scripts/` | 45 | Examples and homework across seven course sections |
| Standalone notebooks in `notebooks/` | 3 | Early notes on booleans, arithmetic, and basics |
| Total Python source files | 25 | 17 root scripts and 8 module/test files |
| `.idea/` configuration files | 5 | PyCharm project configuration |
| `.vscode/` configuration file | 1 | VS Code Git limit-warning setting |

Course section numbering starts at `02`; there is no `01` directory inside `PythonCourse-Scripts/`. The root scripts and the `notebooks/` directory are stored separately from the structured course.

All examples use the Python standard library. Jupyter is needed only for `.ipynb` files, while PyCharm and VS Code are optional development environments. The repository has no `requirements.txt`, `pyproject.toml`, `setup.py`, or standalone `LICENSE` file.

<a id="en-structure"></a>

### 2. Repository structure and folders

```text
.
├── 1-Delenie.py … 17-def-try-except.py       # 17 root-level scripts
├── PythonCourse-Scripts/                     # structured learning course
│   ├── 02-Python Basics/                     # 9 notebooks
│   ├── 03-Collections, loops and logic in Python/  # 12 notebooks
│   ├── 04-Functions and Modules/             # 7 notebooks
│   ├── 05-Exceptions/                        # 1 notebook + FizzBuzz tests
│   ├── 06-OOP/                               # 8 notebooks
│   ├── 07-Modules and Packages/              # 1 notebook + 2 module trees
│   ├── 08-Advanced/                          # 7 notebooks
│   ├── .ipynb_checkpoints/                   # legacy automatic snapshots
│   └── __pycache__/                          # saved Python 3.7 bytecode
├── notebooks/                                # 3 early notebooks
│   └── .ipynb_checkpoints/                   # automatic snapshots
├── .idea/                                    # PyCharm settings
├── .vscode/                                  # VS Code settings
└── README.md
```

#### Repository root

The root contains 17 `.py` files numbered 1 through 17. Each is a standalone program: it runs independently, asks for input when necessary, and prints its result to the console. See [section 4](#en-root-programs) for a detailed walkthrough.

#### `PythonCourse-Scripts/`

This is the main part of the repository: a seven-section learning course. It contains both `.ipynb` notebooks and a few regular `.py` files.

| Folder | Contents |
| --- | --- |
| `02-Python Basics` | 9 notebooks: arithmetic, variables, `bool`/`None`, strings, formatting, comparisons, files, `str`, and `bytes` |
| `03-Collections, loops and logic in Python` | 12 notebooks: lists, dictionaries, `OrderedDict`, tuples, `namedtuple`, conditionals, sets, loops, list comprehensions, and two games |
| `04-Functions and Modules` | 7 notebooks: `help()`, built-in functions, custom functions, `lambda`/`map`/`filter`, scope, decorators, and Roman numerals |
| `05-Exceptions` | An exceptions notebook and the `02-UnitTesting` subfolder containing FizzBuzz and three tests |
| `06-OOP` | 8 notebooks: classes, attributes and methods, properties, static members, inheritance, ABCs, magic methods, and tic-tac-toe |
| `07-Modules and Packages` | A `__new__`/`__init__` notebook and two Python module trees: `MainPackage` and `ModulesDemo` |
| `08-Advanced` | 7 notebooks: PDB, `datetime`, Singleton, `pickle`, additional dunder methods, copying, and `Enum` |

`05-Exceptions/02-UnitTesting/` contains `fizz_buzz.py`, `fizz_buzz_tests.py`, and `__pycache__/`. `07-Modules and Packages/` contains:

```text
MainPackage/
├── __init__.py
├── main_script.py
└── SubPackage/
    ├── __init__.py
    └── subscript.py

ModulesDemo/
├── converter.py
└── program.py
```

#### `notebooks/`

These are early standalone notes outside the course numbering:

| File | Contents |
| --- | --- |
| `Bool.ipynb` | Boolean values, a comparison result, and `type()` |
| `Math.ipynb` | Arithmetic, modulo, exponentiation, variables, and a triangle's semiperimeter |
| `Vovkin.ipynb` | Greetings, finding the largest of three numbers, and `\n`, `\r`, and `\t` escape sequences; some cells are duplicated |

#### `.ipynb_checkpoints/` and `__pycache__/`

`.ipynb_checkpoints/` directories are Jupyter's automatic notebook snapshots. The repository preserves 63 `*-checkpoint.ipynb` files and one `.ipynb-checkpoint` marker file. The top-level snapshot folder includes legacy names that are not part of the current course, such as notes on XML, JSON, and `FirstPythonTest`. These snapshots are not a separate course section and may not match the current notebooks.

`__pycache__/` contains compiled bytecode with the `cpython-37` suffix. It is checked into Git, but it is neither required to read or run the sources nor portable across Python versions. The `.py` and `.ipynb` files are the primary materials; caches and checkpoints are not.

#### `.idea/` and `.vscode/`

| File | Purpose |
| --- | --- |
| `.idea/Python.iml` | Python module definition; selects Python 3.10 and excludes `venv` from indexing |
| `.idea/misc.xml` | Sets the Project SDK to `Python 3.10 (Python)` |
| `.idea/modules.xml` | Registers the `Python.iml` module |
| `.idea/vcs.xml` | Configures Git integration |
| `.idea/inspectionProfiles/profiles_settings.xml` | Disables a project-specific inspection profile in favor of standard settings |
| `.vscode/settings.json` | Sets `git.ignoreLimitWarning` to `true` to suppress warnings about many Git files |

<a id="en-quick-start"></a>

### 3. Requirements and quick start

#### Python version

Notebook metadata was saved with Python **3.7.1–3.7.6**, while the PyCharm configuration points to **Python 3.10**. The materials therefore originate from the Python 3.7 era, but most examples also run on newer Python 3 releases. Compatibility with every future version is not guaranteed; output, calendar presentation, and some behavioral details may differ.

An installed `python` command is required. Check the version with:

```bash
python --version
```

#### Dependencies

| What you run | What you need |
| --- | --- |
| Root `.py` scripts | Python and its standard library only |
| `fizz_buzz.py` and its tests | Python; `unittest` is part of the standard library |
| Demonstration modules | Python and its standard library only |
| `.ipynb` notebooks | Jupyter Notebook or JupyterLab, or notebook support in an IDE |

There is no dependency manifest to install. If Jupyter is not installed yet, install it separately:

```bash
python -m pip install jupyterlab
```

This command does not install the repository itself and does not add third-party libraries to the examples.

#### Get the code

```bash
git clone https://github.com/modenov/First-Python-Works.git
cd First-Python-Works
```

#### Run root-level programs

Run the files from the repository root. Quotes are important for names containing spaces, hyphens, and parentheses:

```bash
python "1-Delenie.py"
python "3-f(x).py"
python "5-Credit.py"
python "10-Calendar.py"
python "16-Game-guess-a-numer.py"
python "17-def-try-except.py"
```

The programs do not accept command-line arguments: they request data through `input()` instead. Press Enter after each entered value.

#### Run the tests

```bash
python -m unittest discover -s "PythonCourse-Scripts/05-Exceptions/02-UnitTesting" -p "*_tests.py" -v
```

The expected result is three passing tests: `test_fizz`, `test_buzz`, and `test_fizzbuzz`.

#### Run the notebooks

From the repository root:

```bash
jupyter lab
```

Select the desired `.ipynb` file in the interface. Execute cells in order with **Shift+Enter**; variables remain available between cells. The alternative command is `jupyter notebook`.

#### Import the converter module

`ModulesDemo/program.py` currently contains an error: the `import converter` line is commented out, yet `converter` is used. The module itself can be imported after changing into its directory:

```bash
cd "PythonCourse-Scripts/07-Modules and Packages/ModulesDemo"
python -c "import converter; print(converter.to_inches(10))"
```

The result is approximately `3.93701`, because 10 centimeters are multiplied by the centimeters-to-inches factor.

<a id="en-root-programs"></a>

### 4. The 17 root-level programs

All programs below are synchronous console examples. Where the description says “no input,” the script immediately runs its demonstration. Original filenames are preserved.

| File | Behavior and algorithm |
| --- | --- |
| [`1-Delenie.py`](<1-Delenie.py>) | Requests two integers and calculates their quotient. If the divisor is nonzero, it prints `a / b`; otherwise it reports that there is no answer. Invalid input is not handled. |
| [`2-Summa.py`](<2-Summa.py>) | Calculates the sum and product of the digits of a three-digit number. It extracts hundreds, tens, and units with `//` and `%`, then prints both results. The first prompt is immediately overwritten and has no effect; three-digit validation is absent. |
| [`3-f(x).py`](<3-f(x).py>) | Evaluates a piecewise function: `2*x - 10` when `x > 0`, `0` when `x == 0`, and `2*abs(x) - 1` when `x < 0`. |
| [`4-What-is-bigger.py`](<4-What-is-bigger.py>) | Requests three integers and finds the largest. It starts with the first number and compares it with the second and third in sequence. |
| [`5-Credit.py`](<5-Credit.py>) | Calculates simple interest: `P + P / 100 * rate * years`, then prints the total in rubles. It is not an annuity calculation, compound interest model, or repayment schedule. |
| [`6-strings.py`](<6-strings.py>) | Demonstrates strings without user input: `len`, positive and negative indexing, stepped slices, reversal, repetition, `upper`, `lower`, `split`, concatenation, `.format()`, and floating-point formatting. |
| [`7-String-Separate.py`](<7-String-Separate.py>) | Splits `12;10;8;10` on `;` and a full name on spaces. It prints lists of strings and their type. Numeric items are not converted to `int`; `sys.getfilesystemencoding()` is called but its result is unused. |
| [`8-Input.py`](<8-Input.py>) | Requests a name, age, city, and farewell. It formats the response with `.format()` and an f-string, then accepts only `пока`, `Пока`, or `ПОКА` as valid farewells. The dialogue contains profanity and insults. |
| [`9-Math.py`](<9-Math.py>) | Requests a floating-point number and compares `round()`, `math.floor()`, and `math.ceil()`. |
| [`10-Calendar.py`](<10-Calendar.py>) | Requests a year and month, converts them to `int`, and prints a calendar with `calendar.month()`. The month name depends on the locale; invalid values raise an exception. |
| [`11-if-else-elif.py`](<11-if-else-elif.py>) | Compares two integers using `if`/`elif`/`else`, reporting which is larger or that they are equal. For integers, the final `else` is unreachable because the three conditions cover every case. |
| [`12-Set.py`](<12-Set.py>) | Creates a set, displays its type and size, adds an element, and converts a list containing duplicates into a `set`. This demonstrates deduplication; set display order is not guaranteed. |
| [`13-for.py`](<13-for.py>) | Requests an upper bound and iterates over `range(1, a + 1)`, testing parity with `% 2`. It then traverses a list of `(name, age)` tuples using unpacking. |
| [`14-while.py`](<14-while.py>) | Demonstrates a `while` loop that prints `x` from 0 through 9 and increments it by one per iteration. |
| [`15-rows.py`](<15-rows.py>) | Requests a row count and prints a star triangle with 1, 2, 3, and so on stars. Its input prompt is in English, as is the file comment. |
| [`16-Game-guess-a-numer.py`](<16-Game-guess-a-numer.py>) | A guess-the-number game: `random.randint(1, 50)` chooses a number and the player has 6 attempts. Each guess is reported as low, high, or correct; the loop stops on success or after the last attempt. |
| [`17-def-try-except.py`](<17-def-try-except.py>) | Requests a dividend and divisor, then calls `divide()` with `try`/`except ZeroDivisionError`. Valid division returns the quotient; division by zero prints a profane message and implicitly returns `None`. |

<a id="en-notebooks"></a>

### 5. Learning notebooks

#### 5.1. The `notebooks/` folder

| Notebook | Topics and code behavior |
| --- | --- |
| `Bool.ipynb` | Evaluates `2 == 2`, stores the result, and displays its type, showing that a comparison returns `bool`. |
| `Math.ipynb` | Covers `round`, evenness checks with `%`, exponentiation, variable assignment, and semiperimeter `(a + b + c) / 2`. |
| `Vovkin.ipynb` | Prints greetings, reads three numbers to find their maximum, and creates strings with `\n`, `\r`, and `\t`. Some cells are intentionally or accidentally duplicated. |

#### 5.2. `02-Python Basics` — 9 notebooks

| Notebook | Topics and code behavior |
| --- | --- |
| `01-Numbers and Simple Math.ipynb` | Addition, subtraction, division, multiplication, modulo, exponentiation, operator precedence, and parentheses. It also shows `2**32` and `2**64`. |
| `02-Variables.ipynb` | Variable creation and reassignment, arithmetic, `type()`, integers, floats, and strings. It includes a commented incompatible addition and Heron's formula through `math.sqrt`. |
| `03-Bool and None.ipynb` | `True`, `False`, comparisons, the `bool` type, an `are_equal` variable, `None`, and a commented database-connection check. |
| `04-Basics of Strings.ipynb` | Quotes, escaping, raw strings, `str()`, indexing, slicing, string immutability, concatenation, repetition, `%`, and `.format()`. |
| `05-String Functions.ipynb` | `len`, `count`, `capitalize`, `upper`, `lower`, case checks, bounded `find`, `isalnum`, `isalpha`, `isspace`, `strip`, `startswith`, `endswith`, `split`, and `partition`. |
| `06-Formatting Strings.ipynb` | Automatic, positional, and named `.format()` fields, floating-point precision, and f-strings. |
| `07-Comparison Operators.ipynb` | `<`, `<=`, `>`, `>=`, `==`, `!=`, case-insensitive string comparison, comparison chaining, `and`, `or`, `not`, and an access-control example. |
| `08-Files Basics.ipynb` | Creates `sample.txt` with Jupyter's `%%writefile` magic and demonstrates `open`, `read`, `readlines`, `seek`, `close`, `with`, and the `r`, `w`, `a`, `r+`, and `w+` modes. A hard-coded Windows path must be replaced. |
| `09-str and bytes.ipynb` | ASCII/Unicode, `ord`/`chr`, ASCII/UTF-8/UTF-16 encoding, `str` versus `bytes`, indexing, `bytearray`, `decode`, and binary I/O using `C:\tmp\btest.bin`. |

#### 5.3. `03-Collections, loops and logic in Python` — 12 notebooks

| Notebook | Topics and code behavior |
| --- | --- |
| `01-List Basics.ipynb` | List creation, indexing, slicing, concatenation, element assignment, `append`, `pop`, `sort`, `sorted`, `reverse`, `insert`, `index`, `count`, `copy`, and `clear`. Saved errors come from intermediate versions of the code. |
| `02-Dictionary Basics.ipynb` | Chess-player dictionaries, two construction styles, key lookup, `get`, insertion, updates, `del`, `keys`, `values`, `items`, copying, loops, `pop`, `popitem`, and `setdefault`. |
| `03-dict vs OrderedDict - demo.ipynb` | Compares equality for dictionaries built in different insertion orders and for `OrderedDict`, where order affects equality. |
| `04-Tuples.ipynb` | Tuples as immutable sequences, length, indexing, comparison with lists, and an element assignment that raises `TypeError`. |
| `05-namedtuple.ipynb` | Ordinary tuples and `collections.namedtuple`, using named fields `name`, `age`, and `rating` instead of index-only access. |
| `06-If Elif Else.ipynb` | Conditional statements and branch selection based on an entered fictional race name. |
| `07-Sets.ipynb` | Sets and deduplication, `add`, `in`, `issubset`, `issuperset`, `isdisjoint`, union, intersection, difference, symmetric difference, `update`, `remove`, `discard`, `pop`, and `clear`. |
| `08-For Loops.ipynb` | Iteration over lists, `range`, `enumerate`, strings, and dictionaries; tuple unpacking; nested loops; and finding pairs whose sum is zero. |
| `09-List Comprehension.ipynb` | Building lists instead of using `append` loops, filtering, centimeter-to-inch conversion, conditional expressions, and zero-sum pair generation. |
| `10-While Loop.ipynb` | `while`, `while ... else`, `break`, `continue`, and `pass` with numeric examples. |
| `11-HW-Guess Number.ipynb` | Guess-the-number homework: a random integer from 1 to 50 and at most 6 attempts. It parallels root script 16 but uses English messages. |
| `12-Game In Sticks.ipynb` | A two-player, shared-screen game starting with 10 sticks. Players take 1–3 per turn, and the player who takes the last stick loses. Two versions are shown: one loop and a refactored version with helper functions. |

#### 5.4. `04-Functions and Modules` — 7 notebooks

| Notebook | Topics and code behavior |
| --- | --- |
| `01-Methods - Help.ipynb` | Uses `help()` and list-method documentation; calling `append()` without an argument demonstrates `TypeError`. |
| `02-Python Built-In Functions.ipynb` | `abs`, `max`, `min`, `pow`, `round`, `sum`, `hex`, `oct`, `bin`, `all`, `any`, `zip`, `dict`, `input`, `ord`, and `chr`, including short-circuiting ideas. |
| `03-Methods Intro.ipynb` | Function definitions, default arguments, `print` versus `return`, palindrome detection, tax calculations, `*args`, and `**kwargs`. |
| `04-Lambdas. Map and Filter.ipynb` | Functions as arguments, lazy `map` and `filter`, sequence transformation and filtering, and `lambda`. A multi-statement lambda intentionally raises `SyntaxError`. |
| `05-Nested Functions and Scope.ipynb` | Nested functions, LEGB name resolution, local and global variables, `global`, and advice to minimize global state. |
| `06-Decorators.ipynb` | Functions as objects, closures, `log_decorator`, the `@` syntax, and a timing decorator using `timeit` and `time.sleep`. |
| `07-Roman Numerals.ipynb` | `parse_roman()` scans Roman numerals, subtracting a smaller value before a larger one and adding it otherwise. Examples include I, IV, IX, XIV, and XCIV. Input validation is absent. |

#### 5.5. `05-Exceptions` — 1 notebook and unit tests

| Material | Topics and code behavior |
| --- | --- |
| `01-Errors and Exceptions Handling.ipynb` | `try`/`except`/`else`/`finally`, division by zero, user-input conversion, file reading, and repeated numeric input. Some examples are incomplete and use hard-coded Windows paths. |
| `02-UnitTesting/fizz_buzz.py` | `get_reply(number)`: divisible by both 3 and 5 → `FizzBuzz`, only by 3 → `Fizz`, only by 5 → `Buzz`, otherwise an empty string. |
| `02-UnitTesting/fizz_buzz_tests.py` | Three `unittest` cases: 6 → `Fizz`, 10 → `Buzz`, and 15 → `FizzBuzz`. |

#### 5.6. `06-OOP` — 8 notebooks

| Notebook | Topics and code behavior |
| --- | --- |
| `01-Class Basics.ipynb` | The `Character` class, instantiation, `__init__`, `self`, the `race`, `damage`, and `armor` attributes, defaults, and keyword arguments. |
| `02-Attributes and Methods.ipynb` | Shared class attributes `max_speed` and `dead_health`, character health, and the `hit`, `is_dead`, and `set_speed` methods. The last method contains a global-variable error. |
| `03-Constants, Protected & Private Attributes, Properties.ipynb` | Naming conventions, `__race` and name mangling, `_health`, `@property`, read-only attributes, and a `current_speed` setter constrained to 0–100. |
| `04-Static Attributes.ipynb` | Instance versus class attributes, `classmethod` and `staticmethod` with `Date`, polymorphism in `DateTime`, and `str`/`bytes` conversion in `StrConverter`. |
| `05-Inheritance and Polymorphism.ipynb` | Base `Shape`, `Rectangle` and `Triangle` subclasses, method overriding, area and perimeter, polymorphic `draw()` calls, and an abstract-class variant using `NotImplementedError`. |
| `06-Abstract Classes - ABC.ipynb` | `ABC` and `@abstractmethod`, preventing direct `Shape` instantiation, implementing methods in `Triangle`, and `super()` in `drag()`. |
| `07-Dunder or Magic Methods.ipynb` | Introduces `__init__`, `__len__`, `__str__`, `__del__`, and other special methods; calling `len()` without `__len__` raises an error. |
| `08-HW-Crosses and Noughts.ipynb` | Tic-tac-toe homework: a 9-element board, board rendering, 8 winning combinations, winner detection, and alternating X/O moves. |

#### 5.7. `07-Modules and Packages` — 1 notebook and two module trees

| Material | Topics and code behavior |
| --- | --- |
| `__new__ and __init__.ipynb` | Object creation, the distinction between allocation in `__new__` and initialization in `__init__`, and storing a single instance in `_instance`. |

`MainPackage/main_script.py` defines `hello_main()`, while `MainPackage/SubPackage/subscript.py` defines `hello_subscript()`. `hello_indeed()` is nested inside `hello_subscript()` and is not a separate module-level function. Both `__init__.py` files are empty package markers. There is no ready-made entry point that calls these functions.

`ModulesDemo/converter.py` provides three conversions: centimeters to inches, kilometers to miles, and Celsius to Fahrenheit. `ModulesDemo/program.py` was intended to demonstrate importing and calling `to_inches(10)`, but its import line is commented out in the saved version, so the file fails with `NameError`.

#### 5.8. `08-Advanced` — 7 notebooks

| Notebook | Topics and code behavior |
| --- | --- |
| `01-Debug with PDB.ipynb` | Imports `pdb` and places two `pdb.set_trace()` calls, pausing execution for interactive debugging. A debugger-command cheat sheet is included. |
| `02-datetime.ipynb` | `date`, `time`, `datetime`, `timedelta`, current values, `replace`, `strptime`, `strftime`, locales, and approximate age calculation. |
| `03-Singleton Design Pattern.ipynb` | Repeats the package-section example: `__new__` returns the same object, so changing `race` is visible through both references. |
| `04-Pickling - Demo.ipynb` | Serializes a `Character` to `C:\tmp\game_state1.bin` with `pickle.dump`, clears the reference, and restores it with `pickle.load`; `__setstate__` supplies attribute values. |
| `05-Additional Dunder Methods.ipynb` | Differences between `repr()` and `str()`, custom `__repr__`, `__str__`, and `__eq__`, and recreating an instance with `eval(repr(c))`. |
| `06-copy and deepcopy.ipynb` | Shallow copying of nested lists, `copy.copy`, `copy.deepcopy`, and custom `__copy__`/`__deepcopy__` methods for `Line`. |
| `07-Enum.ipynb` | `Enum`, `IntEnum`, `IntFlag`, lookup by name and value, comparisons, and bitwise color combinations. The `Planet` cell is an interactive transcript with `>>>`, not ordinary executable Python source. |

<a id="en-modules-tests"></a>

### 6. Python modules, packages, and tests

Besides the root scripts and notebooks, the repository contains 8 regular `.py` files:

| File | Role |
| --- | --- |
| `PythonCourse-Scripts/05-Exceptions/02-UnitTesting/fizz_buzz.py` | FizzBuzz implementation |
| `PythonCourse-Scripts/05-Exceptions/02-UnitTesting/fizz_buzz_tests.py` | Three unit tests |
| `PythonCourse-Scripts/07-Modules and Packages/MainPackage/__init__.py` | Empty package marker |
| `PythonCourse-Scripts/07-Modules and Packages/MainPackage/main_script.py` | `hello_main()` function |
| `PythonCourse-Scripts/07-Modules and Packages/MainPackage/SubPackage/__init__.py` | Empty subpackage marker |
| `PythonCourse-Scripts/07-Modules and Packages/MainPackage/SubPackage/subscript.py` | `hello_subscript()` and nested `hello_indeed()` |
| `PythonCourse-Scripts/07-Modules and Packages/ModulesDemo/converter.py` | Three unit and temperature conversion functions |
| `PythonCourse-Scripts/07-Modules and Packages/ModulesDemo/program.py` | Incomplete converter-import example |

The FizzBuzz algorithm first checks divisibility by both 3 and 5, then by 3 alone, then by 5 alone. The order matters: checking `Fizz` or `Buzz` first would misclassify 15 instead of returning `FizzBuzz`.

The converter uses approximate factors of `0.393701` inches per centimeter and `0.621371` miles per kilometer. Temperature conversion uses `F = C * 9 / 5 + 32`. These functions perform no input or output; they only return values.

<a id="en-how-it-works"></a>

### 7. How the materials are organized and run

#### Console scripts

Each root `.py` file is executed by the interpreter from top to bottom. Variables live at module scope, and input/output uses `input()`/`print()`. The programs do not persist user data between runs, do not parse command-line arguments, and do not form a single project with a shared entry point.

#### Notebooks

An `.ipynb` file is a JSON document containing two main cell types:

- **markdown** — explanations, lists, and rules;
- **code** — source code, saved output, and an execution count.

Cells in one notebook share kernel state. A class can therefore be defined in one cell and instantiated in the next. However, some teaching cells intentionally contain errors, and variables are redefined as explanations progress. Running an entire notebook from top to bottom does not always reproduce the saved output.

Magics such as `%%writefile` work in Jupyter/IPython but are not ordinary Python syntax for `python file.py`. Interactive `input()` likewise expects input through the notebook kernel's console.

#### Files and side effects

File examples create or modify data in the current working directory or at an explicit absolute path. Before running them, note that:

- `08-Files Basics.ipynb` creates `sample.txt` and `abracadabra.txt`;
- `09-str and bytes.ipynb` uses `C:\tmp\btest.bin`;
- `01-Errors and Exceptions Handling.ipynb` accesses `C:\tmp\abracadabra.txt`;
- `04-Pickling - Demo.ipynb` uses `C:\tmp\game_state1.bin`.

On Linux/macOS, replace these Windows paths with local paths, for example through `pathlib.Path`. The file opened by a notebook cell is not necessarily named after the notebook; always check the cell code.

<a id="en-limitations"></a>

### 8. Known quirks and limitations

This repository is an educational archive, not a production package. Keep the following in mind:

1. **Incomplete input validation.** Most root programs call `int(input())` or `float(input())` directly. Text instead of a number raises `ValueError`; division by zero is handled only in selected examples.
2. **Saved errors are part of the lessons.** Notebooks retain `TypeError`, `ValueError`, `KeyError`, `AttributeError`, `SyntaxError`, and `NotImplementedError`. They often demonstrate an object's boundary behavior or an unfinished stage of an example.
3. **Some examples are unfinished.** `program.py` uses an unimported `converter`, and some exception/property cells require manual completion.
4. **Legacy paths and locales.** Several examples assume Windows and `C:\...`. Calendar output and date formatting depend on the locale.
5. **Mistakes inside teaching fragments.** In the sticks game, `switch_player_turn(turn)` reads the global `player_turn` instead of its parameter. `Triangle.area()` in the ABC notebook uses `math` without importing it. The timing decorator does not return the wrapped function's result.
6. **The games are simplified.** Guess-the-number does not handle nonnumeric input. Tic-tac-toe does not validate occupied cells, index ranges, or draws; moves are entered as integers from 0 to 8.
7. **`pickle` requires trusted data.** Never load pickle files from untrusted sources: deserialization can execute code.
8. **Test coverage is small.** Automated tests exist only for FizzBuzz and cover three positive cases, not the empty-string case, zero, negative numbers, or boundaries.
9. **Caches are not source files.** Saved `.pyc` files target Python 3.7. Jupyter checkpoints may contain outdated versions and additional legacy topics.
10. **Some dialogues contain profanity.** These are early entertainment examples, not recommended user-interface style.
11. **There is no build system or CI.** The repository is not installable through `pip`, has no package manifest, and does not automatically validate every notebook.

<a id="en-ides"></a>

### 9. Development environments

According to the original README, the author used:

- **PyCharm Community Edition** — `.idea/` records Python SDK 3.10;
- **Visual Studio Code** — `.vscode/` records only `git.ignoreLimitWarning`.

These tools are optional. JupyterLab/Jupyter Notebook suit the interactive materials, while root scripts can run in any editor with a terminal. The `.idea/` and `.vscode/` files do not affect Python execution.

<a id="en-author"></a>

### 10. Authorship and attribution

- **Author:** Vladimir Modenov
- **Period:** 2022-2026
- **Title:** First Python Works

**© Vladimir Modenov, 2022-2026.**

The repository brings together the author's first programs and learning notes. Attribution does not replace a license file: none is included, so usage terms should be agreed with the copyright holder.
