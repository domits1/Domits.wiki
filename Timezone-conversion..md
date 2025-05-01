## To prevent issues between timezones, we store dates in the database in GMT format.

To achieve this, get the current year, month and day. Next call `Date.UTC(year, month, day)`. This will give you a UTC timestamp (+00:00). Save these timestamps to the database.

When retrieving data from the backend, you have to convert the timestamp to the users' own timezone. You can achieve this by doing the following:

`
const utcString = 123456789; (This field is the one from the database)

const date = new Date(utcString);

const timeZone = Intl.DateTimeFormat().resolvedOptions().timeZone;

const language = navigator.language;


const formatter = new Intl.DateTimeFormat(language, {

  timeZone: timeZone,

  year: 'numeric',

  month: '2-digit',

  day: '2-digit',

  hour: '2-digit',

  minute: '2-digit',

  hour12: false,

});


const newDate = new Date(formatter.format(date)).getTime();
`