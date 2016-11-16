## Skapa och höja event
Events inom programmering representerar händelser som genereras av användaren eller av systemet självt. Exempel på event skulle kunna vara knapptryck, musrörelser eller annan input. Andra gånger kan det vara så att systemet övervakar ett externt system (till exempel maskiner) och behöver kunna hantera vissa händelser. En pacemaker kanske behöver kunna höja ett event när patientens puls går under ett visst tröskelvärde.

    public delegate void MyDelegate();
    public event MyDelegate MyEvent;

    public void Start()
    {
        // Add event handlers to the event MyEvent, these are of the type MyDelegate and the 
        // delegates reference the methods MyMethod1 and MyMethod2.
        MyEvent += new MyDelegate(MyMethod1);
        MyEvent += new MyDelegate(MyMethod2);
        
        // Invoke executes all the event handler methods in the order 
        // they were added to the event.
        MyEvent.Invoke();
    }

    public void MyMethod1()
    {
        Console.WriteLine("Hello from Method 1!");
    }

    public void MyMethod2()
    {
        Console.WriteLine("Hello from Method 2!");
    }
För att höja ett event behöver vi göra följande saker:
1. Deklarera en delegat som kommer användas för eventets event handlers
2. Deklarera ett event med en typ som matchar en av våra delegater
3. Skapa en eller flera metoder som är kompatibla med vår delegat
4. Lägg till event handlers i eventet genom att använda "+="-operatorn
5. När det är dags att höja eventet kallar vi metoden Invoke()

Eventet i sig ansvarar inte för att bestämma när det ska höjas, det ansvaret ligger hos programmet som eventet tillhör.

## Event handlers
Event handlers är metoder som lagts till i ett event som delegater. När ett event höjs med Invoke() kommer alla eventets event handlers att köras i den ordning de lades till i eventet.

Vidare läsning:  
https://www.tutorialspoint.com/csharp/csharp_events.htm