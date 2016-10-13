## Arv
Arv inom objekt-orienterad programmering innebär att en klass är baserad på en annan klass. Klassen som ärver brukar kallas för _subklass_ och klassen som ärvs kallas för _superklass_.

### Exempel

    public class Person
    {
        public string Name { get; set; }
        public int Age { get; set; }
    {

I exemplet ovan skapar vi superklassen Person med två properties: Name och Age.

    public class Student : Person
    {
        public string Subject { get; set; }
    {

Sedan skapar vi subklassen Student som ärver Person och får därmed dess properties; Name och Age. Utöver dessa gemensamma properties har Student även en egen property som heter Subject.

## Polymorfism
När en superklass klass beskriver ett beteende (metod) som på en grundläggande nivå är gemensamt för dess subklasser men skiljer sig på en högre nivå kan vi skapa metoden med nyckelorder _virtual_. Detta innebär att subklassen kan implementera samma metod med nyckelorder _override_ för att modifiera eller ändra metodens resultat.

    public class Animal
    {
        public virtual string Talk()
        {
            return "";
        }
    }

I exemplet ovan skapar vi superklassen Animal med metoden Talk.

    public class Dog : Animal
    {
        public override string Talk()
        {
            return "The dog barks";
        }
    }

I och med att metoden Talk har skapats med nyckelordet virtual i superklassen Animal kan subklassen Dog implementera en egen version av Talk med nyckelordet override.

    public class Dog : Animal
    {
        public override string Talk()
        {
            return "The dog barks";
        }
    }