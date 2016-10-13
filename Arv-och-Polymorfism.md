### Arv
Arv inom objekt-orienterad programmering innebär att en klass är baserad på en annan klass. Klassen som ärver brukar kallas för _subklass_ och klassen som ärvs kallas för _superklass_.

#### Exempel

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