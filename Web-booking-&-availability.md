[Main availability & booking calendar issue](https://github.com/domits1/Domits/issues/36)

# Core functionality
De Core functionality is het selecteren van availability datums. een availability datum heeft een start en een eind dag.
Op de Calender kun je meerdere Datums selecteren die niet overlappen ook kun je datum selecties verwijderen door middel van de Edit mode switch te gebruiken.

# Security
Geen.

# Design pattern
...

# Architectural pattern
* views.calender dit is het main bestand van de calender
* utils.addToDate
* utils.convertDatteToHTML
* utils.convertDate
* utils.convertToDBDates
* utils.decodeDateNumber
* utils.deleteDate
* utils.getCalDays
* utils.getMonthName
* utils.newDate
* utils.sortDate

# Class diagram
een Date is een getal variable b.v. 18890420 is 1889 20 April
* selectedDate var [Date,Date]
* selectedDates list [Date,Date][]
* selectedMonth var getal range 0-11
* selectedDay var getal
# Sequence diagram


# Request formats
...