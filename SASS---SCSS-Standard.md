# SASS / SCSS Standard

## Tutorial
[SASS / SCSS tutorial](https://www.youtube.com/watch?v=Zz6eOVaaelI)


## Standard
Om er voor te zorgen dat je niet ander mans styling verprutst wanneer jij je eigen styling toevoegt is het gebruik van SASS / SCSS belangrijk.

De tutorial hier boven is goed om te kijken voor een basis begrip van sass maar het is niet essentieel om te weten, wat wel belangrijk is om te toepassen in jouw code is Class name nesting.


Dit is hoe momenteel styling wordt toegepast op componenten 

CSS code
```
.calendar-component
{
    random-styling: red;
}

.date
{
    color: green;
}

.column
{
    display: flex;
}
```
Maar dit is niet goed omdat je momenteel eigenlijk alle elementen met de classname date de color green wordt gezet terwijl je alleen de element met de classname date wilt aanroepen die in de calender-component zit.

Om dit op te lossen moet er gebruik worden gemaakt van Class name nesting dat is makkelijk te doen met SASS / SCSS.

SASS / SCSS code
```
.calendar-component
{
    random-styling: red;
    
    .date
    {
        color: green;
    }
    
    .column
    {
        display: flex;
    }
}
```

De calendar-component class is in dit geval de root element met de classname calendar-component in het object.
Als jij nu een component maakt verzorg er dan voor dat alle styling die jij toepast op het element zich bevind in de root class van het component. Zodat je niet de styling van andere componenten overschrijft.


## Starting SASS / SCSS

Om SASS / SCSS te starten moet je een eigen command aanmaken in de package.json. Omdat wij React gebruiken is dat niet nodig, omdat React automatisch de .scss files automatisch pakt. Mocht je toch een command ervoor willen gebruiken, heb je twee opties:

De eerste optie is ```npm run watch``` in de terminal te zetten. Deze command zorgt ervoor dat de app.scss wordt gecontroleerd op veranderingen, en compiled het naar de index.css.

Command Breakdown:

```
--watch: Tells Sass to monitor the specified SCSS file for changes.
src/styles/sass/app.scss: The input SCSS file to watch.
src/index.css: The output CSS file that will be generated.
```

De tweede optie is om ```npm run build-sass``` te gebruiken. Dit zorgt ervoor dat alles wat in de app.scss staat maar een keer wordt gecompiled naar de index.css. Je gebruikt deze command bijna nooit, behalve bij de build in Amplify. Daar willen wij niet dat de server constant naar veranderingen loopt te kijken in de app.scss, want dat zorgt ervoor dat de build niet afgemaakt kan worden. Alleen in de build gebruiken wij dus deze command.

Command Breakdown:

```
src/styles/sass/app.scss: The input SCSS file to compile.
src/index.css: The output CSS file that will be generated.
```

## SCSS folder
Om alles overzichtelijk te houden, is er een folder aangemaakt waarin je alle .scss files stopt. In deze folder zet je een nieuwe folder met de naam van het onderdeel waarbij de files horen, zoals hiers:

```
web
├── src
│   ├── styles
│   │   ├── sass
│   │   │   ├── app.scss
│   │   │   ├── booking-engine
│   │   │   │   ├── imagegallery.scss
│   │   │   │   ├── listing.scss
│   │   │   │   ├── bookingoverview.scss
│   │   │   │   ├── paymentConfirmPage.scss
│   │   │   │   └── ...
│   │   │   ├── base
│   │   │   │   ├── header.scss
│   │   │   │   ├── footer.scss
│   │   │   │   └── ...
│   │   │   ├── auth
│   │   │   │   ├── login.scss
│   │   │   │   └── ...
│   │   │   └── ...
```