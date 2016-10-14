# Introduktion
Här kommer jag samla sånt som har med Git, GitHub och inlämning av labbar och projekt att göra.

Alla era labbar ska ligga i ett repository namngett enligt följande mönster: FörnamnEfternamn-Labbar. Till exempel: JohnFristedt-Labbar. (Går även bra att skriva Laborationer eller dyligt, huvudsaken är att namnet är med).

### Inlämningar
För att göra allt så lätt som möjligt rekomenderar jag att man skapar sitt projekt i sin inlämnings-mapp (som vi skapade idag). När man vill ladda upp projektfiler till GitHub kör man:
* git add .
* git commit -m "commit message"
* git push origin master

### Git clone
Kommandot "git clone" kan användas för att klona ett repository. Till exempel: "git clone https://github.com/JohnFChas/OOP.git". Detta kommer att göra en lokal kopia av mitt OOP repository.

Vill man uppdatera sin lokala version av ett repository när nya saker har lagts upp kan man köra "git pull origin master".

### Git status
Kommandot "git status" är bra att komma ihåg när man vill se vad som ska göras härnäst:
* Röda filer/mappar: ändrade filer behöver läggas till i staging arean
     * Kör: git add .
* Gröna filer/mappar: ändringarna finns i staging arean och väntar på att commitas
     * Kör: git commit -m "commit message"
* Working directory clean, nothing to commit
     * Kör: git push origin master

### Sätta upp nytt Git repository från början med Git Bash
1. Skapa ett repository på GitHub
2. Skapa ett nytt repository för ditt projekt
3. Gå till projektmappen på din dator
4. Öppna git bash och kör kommandot "git init"
5. Lägg till remote repository med "git remote add origin <repository url>"
6. Kör "git add ."
7. Kör "git commit -m "commit message""
8. Kör "git push origin master"