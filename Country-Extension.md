### Overview
The Country Extension selects random countries based upon user specifications.

### Generator
The generator is accessible directly from the MockingDataGenerator object.

>     var md = new MockingDataGenerator();
>     var countryGenerator = md.CountryGenerator;

When generating random persons, the `CountryGenerator` is used to select the country and other geographical data such as state and city.

Some functions available in the generator are:
* `RandomCountry()` - returns a random country.
* `RandomCountries()` - returns a stream of countries.
* `RandomCity(State state)` - returns a random city from a state.
* `RandomState(ICountry country)` - returns a random state from a country.
* `ZonedDateTime(ICountry country, ZonedDateTime fromDateTime)` - returns the current DateTime with TimeZone for the country calculated with specified DateTime and TimeZone as base. 
* `ZonedDateTime(ICountry country)` - returns the current DateTime with TimeZone for the country calculated with UTC as base time.

### Initiator
There are a number of ways in which you can change the probability of being selected for each country. This is done in the initiator.

First you need to access the initiator.
>     var md = new MockingDataGenerator();
>     var countryInitiator = md.ExtensionService.CountryExtensionInitiator();

The things you can set with the initator are currently:
* `WithCountries(params int[] countryIds)` - pass in a list of country ids to include.
* `WithoutCountries(params int[] countryIds)` - pass in a list of country ids to exclude.
* `UsingCountryPopulationDistribution()` - if population should be use as a weight when deciding probability for a country.
* `UsingCountryAreaDistribution()` - if country area size should be use as a weight when deciding probability for a country.
* `UsingCountryEqualDistribution()` - if all countries should have the same probability of being selected.
* `UsingCustomDistribution(IDictionary<int, int> customDistribution)` - use a custom distribution pattern in selecting probability for a country. The key is the country id and the value is the weight.

You also have some get functions:
* `Countries()` - all countries available after set filters have been applied. These are the ones that will be passed on to the generator.

When the initiator is completed we create the generator.
>     var countryGenerator = countryInitiator.Create();	

Finally you probably want to register the new generator so it'll be accessible for the person generator. This is not a mandatory step though since you might want to use the generator for other purposes.
>     md.ExtensionService.RegisterGenerator(countryGenerator);

To support a fluent style, all setters in the initiator return the initiator object. A complete example with this initiator, using fluent style, could look like this:
>     var md = new MockingDataGenerator();
>     var countryGenerator = md.ExtensionService
>          .CountryExtensionInitiator()
>          .WithCountries(1, 2, 3)
>          .UsingCountryAreaDistribution()
>          .Create();
>     md.ExtensionService.RegisterGenerator(countryGenerator);