## S – Single Responsibility 

**Zasada pojedynczej odpowiedzialności**

-klasa powinna być odpowiedzialna za jedną rzecz => powinien istnieć tylko jeden konkretny powód do modyfikacji danej klasy.

-zwiększa to ilość klas w programie, ale ułatwia czytelność i późniejszy maintanance

-pomaga w unikaniu „spaghetti code”/scyzoryka

-klasy mają być atomowe – najlepiej jak nie da się ich już pomniejszyć

**Wrong code example:**

```
class Person
{
    public string Name { get; set; }
    public string Lastname { get; set; }
    public string City { get; set; }
    public string Street { get; set; }
    public int HouseNumber { get; set; }
    public string Email { get; set; }
    
    public Person(string name, string lastname, string email)
    {
        Name = name;
        Lastname = lastname;
        Email = ValidateEmail(email);
    }
    
    private string ValidateEmail(string email) 
    {
        if (!email.Contains("@") || !email.Contains("."))
        {
            throw new FormatException("Email address has a wrong format!");
        }
        
        return email;
    }
}
```

**Błędy:**

-zawiera metodę walidacji maila – nie powinien to być obowiązek tej klasy

-nie powinna zawierać atrybutów, które nie są z nią powiązane – adres

-problem z walidacją adresu w innym miejscu – konieczne byłoby użycie klasy person.

-konieczne byłoby kopiowanie kodu w wielu miejscach


**Corrected version:**

```
class Address
{
    public string City { get; set; }
    public string Street { get; set; }
    public int HouseNumber { get; set; }
}

class Person
{
    public string Name { get; set; }
    public string Lastname { get; set; }
    public string Email { get; set; }
    public Address PersonAddress { get; set; }
    
    public Person(string name, string lastname, string email)
    {
        Name = name;
        Lastname = lastname;
        Email = email;
    }
}

class EmailValidator
{
    public void ValidateEmail(string email)
    {
        if (!email.Contains("@") || !email.Contains("."))
        {
            throw new FormatException("Email address has a wrong format!");
        }
    }


```
-rozbicie na 3 klasy

-każda ma pojedyncze zadanie


***

## O-Open/Closed

**Zasada otwarte zamknięte**

-elementy systemu powinny być otwarte na rozbudowę, ale zamknięte na modyfikacje

-klasy powinno się pisać tak, aby możliwe było dodanie nowych funkcjonalności, bez konieczności modyfikacji.

-dlaczego => modyfikacje mogą powodować awarie w innym miejscu

**Wrong code example:**

```
class Square
{
    public int A { get; set; }
}

class Rectangle
{
    public int A { get; set; }
    public int B { get; set; }
}

class Calculator
{
    public int Area(object shape)
    {
        if (shape is Square)
        {
            Square square = (Square)shape;
            return square.A * square.A;
        }
        else if (shape is Rectangle)
        {
            Rectangle rectangle = (Rectangle)shape;
            return rectangle.A * rectangle.B;
        }
        
        return 0;
    }
}

```


**Błędy**

-dodanie nowej figury => modyfikacja klasy

**Corrected version:**

```
abstract class Shape
{
    public abstract int Area();
}

class Square : Shape   
{
    public int A { get; set; }
    
    public override int Area()
    {
        return A * A;
    }
}

class Rectangle : Shape
{
    public int A { get; set; }
    public int B { get; set; }
    
    public override int Area()
    {
        return A * B;
    }
}

class Calculator
{
    public int Area(Shape shape)
    {
        return shape.Area();
    }
}

```

-Metody klasy bazowej są poprawnie wykorzystane przy dziedziczeniu


***


## L-Liskov substitution

**Podstawienia Liskov**

-dziedziczenia planować i używać tak, by klasy pochodne mogły używać wszystkich metod z klasy bazowej. 

-zasada łamana najczęściej przy zbyt ogólnym polimorfizmie

-klasy pochodne nadpisują metody klasy bazowej, zastępując jej niepasującą logikę

**Wrong code example:**
```
public abstract class Bird
{
    public void Fly() { }       
}
     
public class Dove : Bird
{
    public void Fly() 
    { 
        // code
    }       
}
 
public class Penguin : Bird
{
    public void Fly() 
    { 
        // code
    }       
}


```
**Błędy:**

-jeśli wymusimy skorzystanie z klasy bazowej, klasy dziedziczące zostaną obarczone błędami logicznymi

**Corrected version:**

```public abstract class FlyingBird
{
    public void Fly() { }       
}
 
public abstract class WalkingBird
{
    public void Walk() { }      
}
     
public class Dove : FlyingBird
{
    public void Fly() 
    { 
        // tresc metody w klasie gołąb
    }       
}
 
public class Penguin : WalkingBird
{
    public void Walk() 
    { 
        // tresc metody w klasie pingwin
    }       
```

-Metody klasy bazowej są poprawnie wykorzystane przy dziedziczeniu




***

## I-Interface Segregation Principle

**Zasada segregacji interfejsów**

-porządek w interfejsach

-maksymalna atomowość

-uproszczenie interfejsu/klasy bazowej

-wiele dedykowanych interfejsów lepsze niż jeden ogólny

-powoduje problemy z późniejszym dziedziczeniem

-problemy z metodami, które są później zbędne w danym fragmencie kodu


**Wrong code example:**

```
public interface IAccount
{
    public void CreateUser() { }
    public void EditUser() { }
    public void DeleteUser() { }
    public void ValidateLoginUser() { } 
}
     
public class Register : IAccount
{
    public void CreateUser() 
    { // tresc metody}
 
     public void EditUser()
     {  throw new NotImplementedException();}  
 
     public void DeleteUser()
     {  throw new NotImplementedException(); }  
 
     public bool ValidateLoginUser()
     {   // tresc metody }
}
 
public class UserProfile : IAccount
{
    public void CreateUser() 
    {  throw new NotImplementedException(); }
 
     public void EditUser()
     { // tresc metody }  
 
     public void DeleteUser()
     {  throw new NotImplementedException();}  
 
     public bool ValidateLoginUser()
     { throw new NotImplementedException();}  
}

```

**Błędy:**

-IAccount zawiera 4 metody

-Klasy Register i UserProfile dziedziczą z interfejsu wszystkie metody, nie wszystkie są potrzebne

-wymusza to dodawanie exception

**Corrected version:**

```public interface ICreateU
{
    public void CreateUser() { }        
}
 
public interface IEditU
{
        public void EditUser() { }
}
 
public interface IDeleteU
{
    public void DeleteUser() { }
}
 
public interface IValidateU
{
    public void ValidateLoginUser() { }
}
     
public class Register : ICreateU, IValidateU
{
    public void CreateUser() 
    { 
        // code
    }   
 
    public bool ValidateLoginUser()
    {
        // code
    }
}
 
public class UserProfile : IEditU
{
    public void EditUser() 
    { 
        // code
    }       
}
```
-dziedziczenie dodane odpowiednio do potrzeby

-mniejsze interfejsy



***

## D-Dependecy Inversion Principle

**Zasada odwrócenia zależności**

-wszystkie zależności powinny w jak największym stopniu zależeć od abstrakcji, a nie od konkretnego typu

-zależność np. dziedziczenie

-klasy z logiką biznesową nie powinny być zależne od klas, które nie odgrywają kluczowej roli


**Wrong code example:**

```public class Message
{
 
    public SMS sendSms { get; set; }
    public MAIL sendMail { get; set; }
     
     
    public Message()
    {
        sendSms = new SMS();
        sendMail = new MAIL();
    }
     
    public void SendMessages()
    {
        sendSMS.Send();
        sendMail.Send();
    }
}
```

**Błędy:**

-klasa message w konstruktorze tworzy 2 obiekty na podstawie SMS i mail 

-klasa wyższego poziomu zależy od klas niższego poziomu.

-sendmessage – metdoy z 2 powiązanych klas


**Corrected version:**

```public interface IMessage
{
    public void Send();
}
 
public class SMS : IMessage
{
    public void Send()
    {
        // treść metody obsługująca SMS
    }
}
 
public class MAIL : IMessage
{
    public void Send()
    {
        // treść metody obsługująca MAIL
    }
}
 
public class Message
{
    private IEnumerable<IMessage> allMessages;
 
    public Messenger(IEnumerable<IMessage> messages)
    {
        allMessages = messages;
    }
 
    public void Send()
    {
         allMessages.AsEnumerable().ToList().ForEach(n => n.Send());
    }
}
```
-abstrakcja – interfejs definiuje metodę send

-usunięte zależności między klasami wysokiego i niskiego poziomu




