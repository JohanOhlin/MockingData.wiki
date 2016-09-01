### Overview
The Person Extension creates person objects with random localized data. This extension is in one way the most distinguished extension in the library.

### Generator
The generator is accessible directly from the MockingDataGenerator object.

>     var md = new MockingDataGenerator();
>     var countryGenerator = md.PersonGenerator;

Some functions available in the generator are:
* `RandomGender()` - returns a random gender
* `RandomPersons()` - returns a stream of person objects
* `RandomTitle(ICountry country, Gender gender)` - returns a localized title
* `RandomFirstName(ICountry country, Gender gender)` - returns a localized first name
* `RandomLastName(ICountry country)` - returns a localized last name

### The Person Object
This object, generated and returned when calling RandomPersons(), is an abstraction of many different extensions. It offers a list of properties randomly generated through the extensions as you access them.

The properties currently available are:
- `Gender`
- `Title`
- `FirstName`
- `LastName`
- `City`
- `State`
- `Country`
- `RobohashImage`
- `Email`

When using these properties you don't need to use any other generator calls. This is all done in the background for you.

### Initiator
The initiator for the person extension doesn't have any setters as it is right now. There's therefore no direct reason to access the initiator. 