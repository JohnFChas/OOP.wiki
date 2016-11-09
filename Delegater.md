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

Vidare läsning:<br>
https://www.tutorialspoint.com/csharp/csharp_delegates.htm <br>
http://csharp-station.com/Tutorial/CSharp/Lesson14