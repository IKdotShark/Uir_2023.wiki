# Ru description
Сделать программу поиска в записной книжке по имени и номеру телефона, при этом, свзяав с этим взаимотношения людей.

## Схема данных. 

<p aligan=Center>

![diagram](https://media.discordapp.net/attachments/1180577726848041000/1180579095571083364/image.png?ex=657deef6&is=656b79f6&hm=e7312240afa717c9abcc1a8069cea2ac595f85a4415c9b6dacc8d5a20b353a1e&=&format=webp&quality=lossless&width=900&height=676)

</p> 


## Работа программы, ее использование
1. Запустить программу.
2. Ввести по какому принципу мы будем искать, где на ввод 1 это по имени, 2 по номеру телефона, в ином случае программа выведет что вы ввели не верные данные.
3. Посмотреть что нашло в случае если такого нет, то выведет сообщение: о том что таковой пользователь не найден.

## Принцип и описание функций программы
В этой части мы разберем, что и как работает и за что оно отвечает.

```
class User:
    def __init__(self, name, profession, phone_number, friends=[]):
        self.name = name
        self.profession = profession
        self.phone_number = phone_number
        self.friends = friends

    def add_friend(self, friend):
        self.friends.append(friend)

    def __str__(self):
        return f"{self.name} ({self.profession}): {self.phone_number}, friends: {', '.join(self.friends)}"

```

### Конструктор класса `__init__`:
* `def __init__(self, name, profession, phone_number, friends=[])`: Определение конструктора класса. Этот метод вызывается при создании нового объекта класса. `self` - это ссылка на сам объект, а `name`, `profession`, `phone_number` и `friends` - это параметры, которые передаются при создании объекта.

### Метод `add_friend`:
* `def add_friend(self, friend)`: Определение метода add_friend, который добавляет друга к списку друзей объекта.
* `self.friends.append(friend)`: Добавление друга к списку друзей текущего объекта.

Сделано для расширения возможностей в будущем, если потребуется.

### Метод `__str__`:
* `def __str__(self)`: Определение метода `__str__`, который возвращает строковое представление объекта, используемое при вызове функции `str()`.
* `return f"{self.name} ({self.profession}): {self.phone_number}, friends: {', '.join(self.friends)}"`: Возвращается строка, содержащая информацию об имени, профессии, номере телефона и списке друзей объекта. Метод `join` используется для объединения элементов списка friends в строку, разделенную запятой.

---

### Функция `find_users_by_name(users, name)`
`found_users` - это список пользователей, у которых имя совпадает с заданным `name`. Использует генератор списка, чтобы создать новый список `found_users`, содержащий все элементы из `users`, у которых имя пользователя в нижнем регистре совпадает с искомым именем, также в нижнем регистре.

### Функция `find_user_by_phone`
Путем перебора находит совпадение данных сравнивая номера пользователей. Если совпадение найдено, функция сразу возвращает этого пользователя. Если цикл завершается, а совпадение нет, возвращается None.

### Main часть программы
* `users = [...]` - статическая инициализация пользовательских данных
* После у пользователя спрашивают по какому принципу у нас поиск и в дальнейшем поиск и вывод данных этих пользователей.

# Eng description
Make a program to search in the address book by name and phone number, while establishing relationships between people.

## Data Schema.
<p aligan=Center>

![diagram](https://media.discordapp.net/attachments/1180577726848041000/1180579095571083364/image.png?ex=657deef6&is=656b79f6&hm=e7312240afa717c9abcc1a8069cea2ac595f85a4415c9b6dacc8d5a20b353a1e&=&format=webp&quality=lossless&width=900&height=676)

</p> 

## Program Operation, Usage
1. Run the program.
2. Enter the principle by which we will search, where 1 on input is by name, 2 by phone number; otherwise, the program will output that you entered incorrect data.
3. See what it found; in case there is none, it will display a message that the user is not found.

## Principle and Description of Program Functions
In this part, we will discuss what and how it works and what it is responsible for.

```
class User:
    def __init__(self, name, profession, phone_number, friends=[]):
        self.name = name
        self.profession = profession
        self.phone_number = phone_number
        self.friends = friends

    def add_friend(self, friend):
        self.friends.append(friend)

    def __str__(self):
        return f"{self.name} ({self.profession}): {self.phone_number}, friends: {', '.join(self.friends)}"
```

### Class Constructor `__init__`:
* `def __init__(self, name, profession, phone_number, friends=[])`: Definition of the class constructor. This method is called when creating a new object of the class. self is a reference to the object `itself`, and `name`, `profession`, `phone_number`, and friends are parameters passed when creating the object.

### `add_friend` Method:
* `def add_friend(self, friend)`: Definition of the add_friend method, which adds a friend to the object's list of friends.
* `self.friends.append(friend)`: Adding a friend to the list of friends of the current object.
This is done to extend capabilities in the future if needed.

### `__str__` Method:
* `def __str__(self)`: Definition of the `__str__` method, which returns a string representation of the object, used when calling the `str()` function.
* `return f"{self.name} ({self.profession}): {self.phone_number}`, friends: `{', '.join(self.friends)}"`: A string is returned containing information about the name, profession, phone number, and list of friends of the object. The join method is used to concatenate elements of the friends list into a string separated by commas.

---

### `find_users_by_name(users, name)` Function
`found_users` is a list of users whose names match the specified name. It uses a list comprehension to create a new list found_users containing all elements from users whose lowercase user name matches the lowercase searched name.

### `find_user_by_phone` Function
Iterates through the list, finding a match by comparing user phone numbers. If a match is found, the function immediately returns that user. If the loop completes without a match, None is returned.

### Main Part of the Program
`users = [...]` - static initialization of user data
After asking the user on which principle our search is based, the program proceeds with the search and display of the data of these users.
