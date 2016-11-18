En delegat i C# är en variabel som innehåller en referens till en metod. För att använda delegater behöver vi gå igenom tre steg:
##### 1. Deklarera en delegat
    public delegate void MyDelegate(string message);
När vi deklarerar en ny delegat använder vi nyckelordet "delegate" varpå vi skriver vilken returtyp och vilka inputs delegaten kommer ha. I exemplet ovan har delegaten returtypen void och en string input.

##### 2. Definiera en metod
    public void MyMethod(string message)
    {
        Console.WriteLine(message);
    }
Metoden som delegaten ska referera till skapar vi som vanligt, för att delegaten och metoden ska vara kompatibla måste de ha samma returtyp och input. I dessa exempel har både delegaten och metoden returtypen void och en string input.

##### 3. Instansiera en delegat
    public void Start()
    {
        // C# v1.0
        MyDelegate del1 = new MyDelegate(MyMethod);

        // C# v2.0
        MyDelegate del2 = MyMethod;

        // C# v2.0 delegate with anonymous method
        MyDelegate del3 = delegate (string message)
        {
            Console.WriteLine(message);
        }

        // C# 3.0 anonymous method with lambda expression
        MyDelegate del4 = (message) =>
        {
            Console.WriteLine(message);
        }
        
        del1("Hello world!");
    }
Det sista steget är att instansiera delegaten, med åren har vi fått några olika sätt att göra detta men alla fungerar fortfarande och vilket sätt man väljer är mest upp till en själv. När vi väl har instansierat delegaten kan vi anropa dess metod precis som vilken metod som helst. Vi kan även skicka variabeln till andra metoder och klasser för att kalla metoden därifrån.

##### Action och Func
Det finns även två klasser som heter Action och Func som vi kan använda för att skapa delegater. Dessa kräver inte att vi deklarerar några egna delegater utan kan instansieras direkt:
    Action myAction = () =>
    {
        Console.WriteLine("Hello from my action!");
    };

    myAction();
I ovanstående exempel instansieras en Action utan några parametrar med en anonym metod. När vi kallar på myAction() kommer metoden att köras och meddelandet skrivs ut i konsollen. 

    Action<int> myAction = (n) =>
    {
        Console.WriteLine("n squared: {0}", n * n);
    };

    myAction(3);
En Action kan referera en metod med hur många parametrar som helst, typen för dessa parametrar definieras genom att använda <T>, i det här fallet använder vi <int> för att ta emot en variabel av typen int. I exemplet får parametern namnet "n". När vi anropar metoden i vår  Action skickar vi med ett värde på parametern precis som vanligt när vi anropar metoder. En action måste däremot alltid ha returtypen void och kan alltså inte ha något return-statement.

    Func<int> myFunc = () =>
    {
        return 1;
    };

    int result = myFunc(); // result is assigned the value 1
Func är en klass som liknar Action men som alltid måste referera en metod med ett return-statement. Precis som med Action kan vi ha hur många parametrar som helst och vi berättar vilka typer av parametrar metoden får ha på samma sätt men med ett tillägg: <T, TResult>. Den sista typen brättar för programmet vilken returtyp metoden ska ha, skriver vi till exempel <int, string> kommer metoden ha en input-parameter av typen int och returtypen string. I exemplet ovan har myFunc inga parametrar men returtypen int.

    Func<int, int, string> myFunc = (n1, n2) =>
    {
        return (n1 + n2).ToString();
    };

    string result = myFunc(10, 5); // result is assigned the value "15" (as a string)

Vidare läsning:  
https://www.tutorialspoint.com/csharp/csharp_delegates.htm  
http://csharp-station.com/Tutorial/CSharp/Lesson14  
https://msdn.microsoft.com/en-us/library/018hxwa8(v=vs.110).aspx  
https://msdn.microsoft.com/en-us/library/bb549151(v=vs.110).aspx