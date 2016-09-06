The Mocking Data library is a structured localized random generator for .NET and .NET Core. It can create realistic simulation data with focus on persons/users/customers and settings related to them. 

In the centre of the library you have a Person generator that generates Person objects. Each object has a number of properties that are randomly generated as you access them. Most of the data is localized so if a person is randomly selected US as country, then on the state level it will be one of the states in the US and on the city level it will be one of the cities in the randomly selected state.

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

The class `MockingDataGenerator` is the starting point in the library and exposes the most important features.

## RandomGenerator
This class can generate a range of different numbers and texts. It's a helper class used throughout the library, but can also be used directly if needed.

## RandomPersons (extension)
Gives you access to a stream of `Person` objects with randomly localized structured information. The values created inside the `Person` object (FirstName, LastName, City, Country, Email etc) are persisted in that object. Before you access the email property, no value exists. When you access the property, an extension is used to create the property value, and the value is then stored inside the person object. This means that you'll always get the same value if you call the Email property twice on the same person object.

## Other extensions
Most of the generators in the `MockingDataGenerator` class are extensions in the library. Each extension has a set of pre-defined settings for how the random data is to be generated. But these settings can be altered through the extensions' initiator.

>     var md = new MockingDataGenerator();
>     var emailGenerator = md.ExtensionService
>               .EmailExtensionInitiator()
>               .WithEmailNamePattern(p => $"{p.LastName}.{p.FirstName}")
>               .WithDomainNames(new List<string> { "mycompany.com"})
>               .Create();
>     md.ExtensionService.RegisterGenerator(emailGenerator);

In the example above, we're using the `ExtensionService` to access the initiator for the `EmailGenerator`. We then specify that only one single domain can be used and also the rules for how a `Person` object should be used when creating the name part of the email address.

Finally, we also create a new `EmailGenerator` from the initiator by calling the `Create()` function and then register it in the `ExtensionService` as the new generator of choice. 

A generator works just fine by itself without being registered in the `ExtensionService`. But the `ExtensionService` is used by the `Person` object to serve extension functionality (i.e. how to generate emails) when generating the random data. The only way to change the behaviour here is to change the registered extension. 
