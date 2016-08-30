# There are several ways in which you can contribute to this project
## Adding country-specific data to enable more countries.
Only countries that have all required data are enabled for usage. If you're able to help with a complete country, or maybe part of a country, then that would be just great. 
* Look in the folder `LocationData/CountryData` to view the available countries. You can add new countries as well. 
* This is how a country can be complete:
  * Its property `HasCompleteData` is set to `true`.
  * The country is registered in the `Countries` file.
  * All data needed is filled out.
  * The Unit Tests pass (this step tests the validity of the data in each country).

## Build extensions that can generate useful mocking data.
The extensions are found in the folder `Generators/Extensions`. This is how extensions work:
* Every extension consists of two parts:
  * **Initiator** - this is a factory class that holds the default values for an extension and also have methods that allow the user to change these default values. The initiator has a `Create()` method that creates a Generator instance. The initiator is only used for creating the generator and is discarded afterward.
  * **Generator** - this is the class that is creating the mocking data based upon settings from the initiator class. The generator is used for the whole generator session and can be used to store i.e. lists of generated values in case you need to make sure that not two of the same value is created. 
* Take a look at the classes `Generators/Extensions/EmailInitiator.cs` and `Generators/Extensions/EmailGenerator.cs` for a simple example of how to create these classes.
* All extensions have their own folder in the Unit Test project. The frameworks used here are Moq, XUnit, FluentAssertions and NodaTime. Please don't add any more dependencies or your pull request will be denied.
* All extensions are handled by the `ExtensionService`, which can create instances of the Extensions as needed within the mocking data generation process.
* When an Extension is ready to use you register it in the `Generators/Extensions/ExtensionService.cs` class
  * Register it in the constructor of the class with the information requested.
  * Below the constructor, add a shortcut to the initiator.
  * In the class `MockingDataGenerator.cs` you also add a shortcut to the generator.

## Add functionality to the Mocking Data system
If you're about to tackle this then please check with me first that your ideas are in line with the plans for the project. Besides NodaTime and Unit Testing frameworks, there are no plans to include other external libraries.

## Fix bugs
If you find a bug you're more than welcome to fix it. If the bug fix will need a greater restructuring of the code, then please check with me first.

## Write more unit tests
Currently, there are only tests for .NET core. The frameworks used here are Moq, XUnit, FluentAssertions and NodaTime. Please don't add any more dependencies or your pull request will be denied.

# A note of caution! 
Make sure your code is easy to understand and well commented. If you find your code somewhat difficult to understand, then I will definitely do that as well. If I can't understand your code, your pull request will be denied.