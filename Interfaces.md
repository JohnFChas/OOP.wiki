Ett interface i C# kan ses som ett kontrakt. I och med att en klass implementerar ett interface så måste klassen implementera alla metoder, properties etc. som finns i interfacet.

I detta förhållande är det interfacets uppgift att berätta **vad** som ska finnas och klassens uppgift är att berätta **hur** det ska göras. Till exempel:

    interface ISpeakable
    {
        void Speak();
    }

I detta exempel skapar vi interfacet ISpeakable som berättar att det ska finnas en metod som heter Speak, metoden ska ha returtypen void och får inte ha några input parametrar. Lägg även märke till att när vi namnger ett interface börjar namnet med "I", detta är för att förtydliga att detta är ett interface.

    class Person : ISpeakable
    {
        public void Speak()
        {
            Console.WriteLine("Hello my friend!");
        }
    {

Klassen Person implementerar ISpeakable genom att skriva ett kolon följt av de interface som ska implementeras i klassen. I och med detta har klassen "skrivit under" interfacets kontrakt och måste därmed inkludera metoden Speak som finns i ISpeakable.

Vidare läsning:<br>
https://www.tutorialspoint.com/csharp/csharp_interfaces.htm <br>
http://csharp-station.com/Tutorial/CSharp/Lesson13