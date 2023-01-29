1. Plik** Program.cs** jest podstawowym plikiem w którym znajduje się główna pętla programu. Wyświetla on zapytanie z to czy mamy się zalogować jako klient czy właściciel. Znajduje się tam odniesienie do **UserAction** który pozwala na wpisanie jakieś wartości. Wartości które oczekujemy to 0 lub 1 w innym przypadku wypisze błąd i poprosi o ponowne wpisanie.

2. W program.cs znajduje się “IF” który sprawdza co wybraliśmy i jeśli wybraliśmy 0 ( w tym przypadku uruchomi panel klienta przechodząc do pliku **Customer.c**s ) czy wybraliśmy 1 ( w tym przypadku uruchomi panel właściciela przechodząc do pliku **Owner.cs** ). 

3. Plik **Customer.cs** wyświetla podstawowy panel wyboru dla klienta z następującym wyborem:
  	
*  `Console.WriteLine("Hello customer! What would you like to do?");`

*  `Console.WriteLine("1. Show assortment in category Electronics.");`

*  `Console.WriteLine("2. Show the assortment in the Food category.");`

*  `Console.WriteLine("3. Go to payment");`

*  `Console.WriteLine("4. Edit your shopping list");`

*  `Console.WriteLine("5. Exit the store");`

*  `Console.WriteLine("9. Change the role to shop owner")`

3. **Plik Owner.cs** wyświetla podstawowy panel wyboru dla klienta z następującym wyborem: 

* `Console.WriteLine("Welcome to your store! What would you like to do?");`

* `Console.WriteLine("1. Edit assortment.");`

* `Console.WriteLine("2. Check your bills");`

* `Console.WriteLine("3. Exit the store.");`

* `Console.WriteLine("9. Change role to shop customer");`





























Nasz kod jest ekwiwalentem wody święconej 

https://www.youtube.com/watch?v=gfkTfcpWqAY&ab_channel=ProgrammingwithMosh

https://www.youtube.com/watch?v=-ETZ0nOCU14&ab_channel=MikeDane

https://learn.microsoft.com/pl-pl/dotnet/csharp/language-reference/builtin-types/enum

https://learn.microsoft.com/pl-pl/dotnet/csharp/language-reference/keywords/interface

https://www.w3schools.com/cs/cs_classes.php

https://learn.microsoft.com/pl-pl/dotnet/csharp/language-reference/keywords/class