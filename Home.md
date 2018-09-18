Welcome to the CalenderPeriodSorter wiki!

This application is used to provide a simple way to count billing period in a year.
The user supplies the date, and the application returns a bill period start date, the billing period end date and a number to reflect the billing period - starts at 1 and increments
A new billing period would always start on either the next Saturday, or the 1st of the month. For example, if the 1st of the month fell on a Friday, that billing number would only be for one day, and the next would be for the whole week, from Saturday to Friday.
The approach in the code is to use a Treeset based on Java calendar dates. Given a date, then one can get a day_of_year.
The algorithm therefore works out the first day of the year, and finds the first Saturday.  It then works out dates of all the Saturdays.
It then adds the additional first days of the month - but because we sue a Treeset (which is both ordered and as set rejects duplicates) we then have a set of all the key dates - remembering the first date.
Javadocs explain the code and are included here on github.
Another way to do this might be to create a set of billing period and then run Java streams to find the billing period - this may be helpful if we wanted to start to store a lot of data about any specific billing period.

.
