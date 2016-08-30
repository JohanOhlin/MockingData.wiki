The key feature in this library is its ability to create random persons with realistic data. If you ask for a person with a random FirstName, LastName and City, the system would randomly select a country to get localized versions of first and last names. The system would then select a state to finally select a city.

To get 20 persons with random data as described above simply write:

>     var md = new MockingDataGenerator();
>     var persons = md.PersonGenerator
>                 .RandomPersons()
>                 .Select(p => new
>                 {
>                     p.FirstName,
>                     p.LastName,
>                     p.City
>                 })
>                 .Take(20);

