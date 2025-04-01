[SASS / SCSS tutorial](https://www.youtube.com/watch?v=Zz6eOVaaelI)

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

