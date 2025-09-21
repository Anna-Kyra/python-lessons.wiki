# Python tutorial notes
Tutorial: https://www.youtube.com/watch?v=rfscVS0vtbw

## Variables & Data types
Je kan ook boolean en numbers gebruiken. Je hoeft niks ervoor te zetten

## Working with strings
`\n` is een soort van break

`\"` en `\'` geven een quotation mark in je tekst dat je print
`\\` werkt ook.

```python
phrase = "Giraffe Academy"
print(phrase.lower())
```
> Je kan je variabelen functions toevoegen. ben dee function maak je de tekst lowercase

```python
phrase = "Giraffe Academy"
print(phrase.isupper())
```
> Je kan ook checken of er een function op de var zit of dat het allemaal uppercase zijn bv. Dit geeft een boolean output

```python
phrase = "Giraffe Academy"
print(phrase.upper().isupper())
```
> Je kan ze ook combineren. Hierdoor is de output True. Geeft alleen de laatste function

```python
phrase = "Giraffe Academy"
print(len(phrase))
```
> `len()`is basically de length function. Geeft ook de spaties weer

```python
phrase = "Giraffe Academy"
print(phrase[0])
```
> In python werkt hetzelfde wellke je wilt hebben

```python
phrase = "Giraffe Academy"
print(phrase.index("a"))
```
> De index function laat zien waar de eerste staat. Dus de output is bij deze 3

```python
phrase = "Giraffe Academy"
print(phrase.replace("Giraffe", "Elephant"))
```
> Je kan replace gebruiken om dingen te replacen

## Working with numbers
kan ook decimalen numbers en negative numbers gebruiken

modulo is gewoon %

```python
my_num = 5
print(str(my_num) + ' hello world')
```
> Je kan ook een number naar een string maken, anders krijg je een error als je het combineert met een string.

```python
my_num = -5
print(abs(my_num))
```
> absolute number

```python
my_num = 5
print(pow(my_num, 2))
```
> Zo heb je de power function

```python
print(max(my_num, 2))
```
> Max is wat hoger is, min is welk getal lager is

```python
print(round(3.2))
```
> Round a number, floor is naar beneden afronden, ceil is naar boven afronden

```python
from math import *
```
> Om meer dingen te done moet je alles van math importen

```python
my_num = 5
print(sqrt(25))
```
> Is de wortel van een getal

## Getting input from users
```python
name = input('enter your name: ')

print("Hello " + name + '!')
```

> Je kan inputs in variabelen storen. De input is automatisch werkent door de python app

```python
name = input('enter your name: ')
age = input('enter your age: ')

print("Hello " + name + '! You are ' + age )
```
> Je kan ook meerdere inputs hebben en die wroden na elkaar laten zien

## Building a basic calculator
```python
num1 = input("Enter a number: ")
num2 = input("Enter another number: ")

result = int(num1) + int(num2)
print(result)
```
> Moet de nummers in int() veranderen anders krijg je automatisch een string, float is hetzelfde maar dan met decimals. Dan krijg je geen error

## Lists
```python
friends = ['Kevin', 'Karen', 'Jim']
```
> Array is hetzelfde in pyhton als JS

```python
friends = ['Kevin', 'Karen', 'Jim']

print(friends[0])
```
> Kan index weerggeven als je -1 doet ga je terug naar Jim

```python
friends = ['Kevin', 'Karen', 'Jim']

print(friends[1:])
```
> Hiermee wordt de 0 index overgeslagen
```python
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']

print(friends[1:3])
```
> je kan ook een max aangeven, hierbij isde output ook karen en Jim

```python
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']
friends[1] = 'Mike'
print(friends[1:3])
```
> Je kan variabelen ook hernoemen op deze manier

## List function
```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']
friends.extend(lucky_numbers)
print(friends)
```
> De extends function combines 2 verschillende lists

```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']
friends.append("Creed")
print(friends)
```
> Append zorgt ervoor dat je een  item aan een list toevoegd achter aan de list

```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']
friends.insert(1, "Creed")
print(friends)
```
> Insert is zelfde als append, maar insert het nieuwe item tussen in de list

```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']
friends.remove( "Jim")
print(friends)
```
> Remove, removed het item

```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']
friends.clear()
print(friends)
```
> Clear delete de list wat erin zit

```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']
friends.pop()
print(friends)
```
> Pop is het tegenovergestelde van append, het verwijderd de laatste

```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Jim', 'Oscar', 'Toby']

print(friends.count('Jim'))
```
> count geeft aan hoeveel er in de array staat

```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']
friends.sort()
print(friends)
```
> Sorteerd naar alfabetische order, geld ook bij numbers

```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']
lucky_numbers.reverse()
print(lucky_numbers)
```
> Reverse is reverse order

```python
lucky_numbers = [4, 8, 15, 16, 23, 42]
friends = ['Kevin', 'Karen', 'Jim', 'Oscar', 'Toby']

friends2 = friends.copy()
print(friends2)
```
> copy kopieert een list

## Tuples
een tuple is basically in const, je kan ze niet veranderen

```python
coordinates = (4, 5)
print(coordinates[0])
```
> Zo log je een tuple

```python
coordinates = [(4, 5), (6, 7)]
print(coordinates[0])
```
> Je kan ook een list van tuples maken

## Functions
```python
def say_hi(): {
    print("Hello World!")
}

say_hi()
```
> Basically kinda zelfde als JS met functions aanroepen. Curly brackets is supported, maar hoeft niet

```python
def say_hi(name):
    print("Hello World! " + name)

say_hi('Mike')
```
> Net als JS kan je ook een event erop gooien

```python
def say_hi(name, age):
    print("Hello " + name.capitalize() + ", You are " + age)

say_hi("Mike", "23")
say_hi("jo", "23")
```
> Je kan ook meerdere events plaatsen

## Return statements
```python
def cube(num):
    return num * num * num

print(cube(3))
```
> Moet return gebruiken om iets te krijgen

## If statements
```python
is_male = True

if is_male:
    print("male")
else:
    print("not male")
```
> Zo schrijf je een if, else statement in python

```python
is_male = True
is_tall = True

if is_male or is_tall:
    print("You man or tall or both")
else:
    print("not male nor tall")
```
> or is dat 1 van de if waar moet zijn

```python
is_male = True
is_tall = True

if is_male and is_tall:
    print("You tall man")
else:
    print("not male or tall")
```
> And is dat ze allebij juist zijn

```python
is_male = True
is_tall = False

if is_male and is_tall:
    print("You tall man")
elif is_male and not is_tall:
    print("You short man")
else:
    print("not male or tall")
is_male = True
is_tall = False

if is_male and is_tall:
    print("You tall man")
elif is_male and not is_tall:
    print("You short man")
else:
    print("not male or tall")
```
> Elif is else if doe je op deze manier

## If statements & comparisons
```python
def max_number(number1, number2, number3):
    if number1 >= number2 and number1 >= number3:
        return number1
    elif number2 >= number1 and number2 >= number3:
        return number2
    else:
        return number3

print(max_number(300, 4, 50))
```
> Dit is een voorbeeld van een comparison. Je kan net als in JS >=, = <=, etc. gebruiken

> Je kan ook een string gebruiken, maar dan met een ==, omdat die dan ook ziet dat het een string is ofcourse

## Building a better calculator
```python
number1 = float(input("Enter first number: ")) # Met float erachter kan je het antwoord meteen naar een float veranderen
operator = input("Enter operator: ")
number2 = float(input("Enter second number: "))

if operator == "+":
    print(number1 + number2)
elif operator == "-":
    print(number1 - number2)
elif operator == "/":
    print(number1 / number2)
elif operator == "*":
    print(number1 * number2)
else:
    print("Invalid operator") # Basically de error
```

## Dictionaries
Een program maken om afkortingen volledig uit te kunnen schrijven.

```python
monthConvertions = {
    "Jan": "January",
    "Feb": "February",
    "Mar": "March"
}
```
> Alle keys (binnen curly brackets) moeten origineel zijn, beetje ID's maar geen classes

```python
monthConvertions = {
    "Jan": "January",
    "Feb": "February",
    "Mar": "March"
}

print(monthConvertions["Jan"])
```
> Als je de key print krijg je de volle naam te ien

```python
monthConvertions = {
    "Jan": "January",
    "Feb": "February",
    "Mar": "March"
}

print(monthConvertions.get("adg", "Not a valid key"))
```
> Je kan ook de .get function gebruiken. Als een key invalid is kan je daarnaast een devault value geven

## While loop
```python
i = 1

while i <= 10:
    print(i)
    i += 1

print("Done with loop")
```
> Zo doe je de basicc while loop in python

```python
for(let i = 0; i < 100; i++){}
```
> Dit is hoe je dit kan doen in JS, maar je kan geen ; gebruiken in Python op deze manier

## Building a guessing game
```python
secret_word = "giraffe"
guess = ""
guess_count = 0
guess_limit = 3
out_of_guesses = False

while guess != secret_word and not(out_of_guesses): # Als de user die secret word niet heeft geraden gaat het nog een keer door de function
    if guess_count < guess_limit:
        guess = input("Enter guess: ")
        guess_count += 1
    else:
        out_of_guesses = True

if out_of_guesses: #Je hoeft geen === True op te schrijven, hij is standaard true
    print("You lose!!")
else:
    print("You win!")

```

## for loops
```python
for letter in "Giraffe Academy":
    print(letter)
```
> Loops door de letters

```python
friends = ["Jim", "Karen", "Kevin"]
for friend in friends:
    print(friend)
```
> For loop met een array
```python
for index in range(10):
    print(index)
```
> print range van 0 tot 9

```python
for index in range(3, 10):
    print(index)
```
> Kan ook rang van 3 tot 9 doen bijvoorbeeld

```python
friends = ["Jim", "Karen", "Kevin"]

for index in range(len(friends)):
    print(index)
```
> De lenght function is geschreven als len()

```python
friends = ["Jim", "Karen", "Kevin"]

for index in range(2):
    print(friends[index])
```
> Zo kan je de range van de array doen

```python
for index in range(10):
    if index == 0:
        print("first")
    else:
        print("not first")
```
> Een if statement binnen een for loop
