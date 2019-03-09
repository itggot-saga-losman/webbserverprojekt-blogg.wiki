# Start av projekt 
_07/02/2019_
### Vad gjorde jag?
Idag startade jag mitt projekt, jag skissade hur jag ville att sidorna skulle se ut och fungera. Jag skapade också de filer och mappar som jag skulle använda samt en databas med några användare.

### Vad ska jag göra nästa gång?
Nästa gång så ska jag fixa ett login system som loggar in- och skapar nya användare.


# Inloggningssystem
_21/02/2019_
### Vad gjorde jag?
Idag skapade jag ett inloggningssystem. Jag gjorde så att användare; kunde logga in beroende på användarnamn och lösenord, kunde skapa ett konto, inte kunde skapa ett konto som hade samma användarnamn som ett som redan finns.

### Problem
Jag hade problem med att förstå hur params fungerade, frågade kompis som förklarade.

### Vad ska jag göra nästa gång?
Nästa gång skall jag skapa så att alla användarens "Posts" visas i dess profil.


# Sjuk
_28/02/2019_


# Blogposts
_07/03/2019_
### Vad gjorde jag?
Idag fixade jag sessions samt såg till så att användarens "bloggposter" visades under dess profil. Jag fixade så att användaren kunde skapa nya poster och så började jag med att skapa en "delete"-funktion som raderade posten.

### Problem
Jag visste inte hur jag skulle skicka en variabel från slimfilen till min POST-route i app.rb. Jag frågade en kompis och han hjälpte mig. 

### Vad ska jag göra nästa gång?
Jag skall skapa en funktion som kan redigera posterna.

# Redigering av poster
_08/03/2019_
### Vad gjorde jag?
Idag fixade jag en funktion som tillät användaren att redigera poster.

### Problem
Jag hade en "if-sats" där id:t för posten skulle vara samma som id:t för posten vars "edit-knapp" hade blivit tryckt. Jag viste att båda värden var samma men förstod inte varför jag inte kom in i if-satsen. Det visade sig att det ena Id.t var en string och den andra en variabel vilket gjorde så att satsen inte erkände att de var likadana.

### Vad ska jag göra nästa gång?
Nästa gång så ska jag se till så att man kan se andra användares inlägg utan att man kan interagera med dem.