1. Plik** Program.cs** jest podstawowym plikiem w którym znajduje się główna pętla programu. Wyświetla on zapytanie z to czy mamy się zalogować jako klient czy właściciel. Znajduje się tam odniesienie do **UserAction** który pozwala na wpisanie jakieś wartości. Wartości które oczekujemy to 0 lub 1 w innym przypadku wypisze błąd i poprosi o ponowne wpisanie.

2. W program.cs znajduje się “IF” który sprawdza co wybraliśmy i jeśli wybraliśmy 0 ( w tym przypadku uruchomi panel klienta przechodząc do pliku **Customer.c**s ) czy wybraliśmy 1 ( w tym przypadku uruchomi panel właściciela przechodząc do pliku **Owner.cs** ). 

3.1. Plik **Customer.cs** wyświetla podstawowy panel wyboru dla klienta z następującym wyborem:
  	
*  `Console.WriteLine("Hello customer! What would you like to do?");`

*  `Console.WriteLine("1. Show assortment in category Electronics.");`

*  `Console.WriteLine("2. Show the assortment in the Food category.");`

*  `Console.WriteLine("3. Go to payment");`

*  `Console.WriteLine("4. Edit your shopping list");`

*  `Console.WriteLine("5. Exit the store");`

*  `Console.WriteLine("9. Change the role to shop owner")`

3.2. **Plik Owner.cs** wyświetla podstawowy panel wyboru dla klienta z następującym wyborem: 

* `Console.WriteLine("Welcome to your store! What would you like to do?");`

* `Console.WriteLine("1. Edit assortment.");`

* `Console.WriteLine("2. Check your bills");`

* `Console.WriteLine("3. Exit the store.");`

* `Console.WriteLine("9. Change role to shop customer");`


4. Budowa Programu:

4.1. Extensions w środku znajduje się tylko plik **ItemsExtensions.cs** w którym znajdują się wszystkie produkty z naszego sklepu, jest podzielony na dwa najważniejsze segmenty. 


4.2. Pierwszy zawiera instancję kategorii **"ElectronicCategory"** z nazwą **"items.Electronic"**, w którym jest lista "Products" utworzona z klas **"Models.Product"**, zawierająca elementy typu** "ComputerProduct"** oraz **"HeadphoneProduct"**. Lista zawiera przykładowe produkty zdefiniowane za pomocą konstruktorów klas podrzędnych i parametrów, takich jak nazwa produktu, cena, typ komputera lub czy posiada bezprzewodowy dostęp.

4.3. Instancję kategorii "GameCategory" z nazwą **"items.Games"**, w którym jest lista **"Products**" z elementami typu **"Product"** w tej kategorii.
Jest to lista produktów z kategorii gier. Lista zawiera produkty zdefiniowane za pomocą konstruktora klas podrzędnych **"GameProductPC"** oraz **"GameProductConsole"** i przyjmuje parametry takie jak nazwa produktu, cena, data premiery oraz typ gry (RTS, Survival itp)
W tym przykładzie tworzone są różne typy gier, jak gry na PC czy na konsole.

4.4 Folder **Types** w którym znajdują się pliki 

*  `ComputerType.cs`
*  `GameType.cs`
*  `GameTypePC.cs`
*  `ReceiptType.cs`

Każdy z nich definiuje enumerację określającą typ urządzenia lub gry wykorzystywany w pliku **ItemsExtensions.cs.**

4.5. Folder **interfaces** zawiera dwa pliki tworzące interfejsy:
w pliku **ICategory** znajduje się interfejs **ICategory** definiuje dwie metody:

* `"GetProductFromAtIndex(Index index)"` - która ma zwracać produkt na podanym indeksie.
* `"DisplayProducts()"` - która ma wyświetlać produkty.

4.6. W pliku **IProduct** znajduje się interfejs "IProduct" definiuje trzy elementy:

* Właściwość `"Name"` z get i set, która pozwala na uzyskanie i ustawienie nazwy produktu.
* Właściwość `"Price"` z get i set, która pozwala na uzyskanie i ustawienie ceny produktu.
* Metodę `"DisplayProduct(int number)"` - która ma wyświetlić dane produktu.

4.7. Folder Models zawiera trzy podfoldery: 

* **Catergories** w którym znajdują się **ElecetronicCategory.cs** zawierający klasę "ElectronicCategory", która jest implementacją interfejsu **ICategory**. Klasa ta zawiera listę produktów "Products", metodę "GetProductFromAtIndex" do pobierania produktu z listy na podstawie indeksu, metodę "RemoveProductAtIndex" do usuwania produktu z listy na podstawie indeksu, i metodę "DisplayProducts" do wyświetlania produktów z listy.

* GameCategory.cs zawierający klasę "GameCategory" z interfejsem "ICategory". Klasa ta reprezentuje kategorię produktów żywnościowych, składającą się z listy produktów. Zawiera ona metody wyświetlające produkty DisplayProducts(), usuwające produkty na podstawie indeksu RemoveProductAtIndex(Index index), oraz pozwalającą na pobranie produktu na podstawie indeksu GetProductFromAtIndex(Index index).

4.8. Plik CustomerOrder.cs zawiera klasę "CustomerOrder" zawierającą metody i właściwości do zarządzania listą produktów. Klasa ma prywatną statyczną listę produktów typu IProduct, która jest inicjowana w statycznym konstruktorze. Klasa posiada metody takie jak "AddProduct", "TryRemoveProduct", "RemoveProduct" do dodawania i usuwania produktów z listy, metodę "DisplayOrder" wyświetlającą zawartość zamówienia oraz właściwości "Count" i "FinalPrice" zwracające liczbę produktów i cenę końcową zamówienia.

4.9. Plik Items.cs zawiera "Items" zawierającą dwie właściwości "Electronics" i "Games" typu "ElectronicCategory" i "FoodCategory" odpowiednio. Klasa ta jest implementowana jako Singleton, czyli posiada tylko jedną instancję dostępną dla całego programu. Jest to osiągnięte za pomocą Lazy<Items> - które tworzy instancję tylko wtedy, gdy jest potrzebna, oraz metody GetInstance, która zwraca tą instancję.
Konstruktor klasy jest prywatny, co uniemożliwia tworzenie nowych instancji spoza klasy.
MockStock() jest metodą która jest wywołana tylko raz, przy pierwszym odwołaniu do instancji klasy.




























Nasz kod jest ekwiwalentem wody święconej 

https://www.youtube.com/watch?v=gfkTfcpWqAY&ab_channel=ProgrammingwithMosh

https://www.youtube.com/watch?v=-ETZ0nOCU14&ab_channel=MikeDane

https://learn.microsoft.com/pl-pl/dotnet/csharp/language-reference/builtin-types/enum

https://learn.microsoft.com/pl-pl/dotnet/csharp/language-reference/keywords/interface

https://www.w3schools.com/cs/cs_classes.php

https://learn.microsoft.com/pl-pl/dotnet/csharp/language-reference/keywords/class