## A more complex example 

We're generating a list of customers with orders. We assume you have an articles class like this one

>     public class Article
>     {
>         public string Name { get; set; }
>         public decimal Price { get; set; }
>     }

We define a few articles in a list to have some data for the orders. 

>     var articles = new List<Article>
>     {
>         new Article { Name="Apple", Price = (decimal)2.45  },
>         new Article { Name="Banana", Price = (decimal)0.78  },
>         new Article { Name="Pear", Price = (decimal)1.83  }
>     }; 

We then go ahead and create the random customers
>     var md = new MockingDataGenerator();
>     var rnd = md.RandomGenerator;
>     var orderId = 0;
>     var customers = md.PersonGenerator
>         .RandomPersons()
>         .Select(c => new
>         {
>             Title = $"{c.Title} {c.FirstName} {c.LastName}",
>             Email = c.Email,
>             City = c.City,
>             Country = c.Country.CountryName,
>             Orders = rnd.CreateListRandomLength(() =>
>                 new 
>                 {
>                     OrderId = ++orderId,
>                     OrderDate = rnd.NextDate(new LocalDate(), 20.0),
>                     OrderArticles = rnd.CreateListRandomLength(() =>
>                         new 
>                         {
>                             Count = rnd.Next(1, 10),
>                             Discount = rnd.NextDouble(0.00, 0.40),
>                             Article = rnd.RandomFromList(articles)
>                         }, 3, 30)
>                 }, 2, 7)
>         })
>         .Take(1000);

This will create 1000 customers with 2-7 orders each consisting of 3-30 article types counting 1-10 of each. I think you get the picture, a lot of random values. 

## Functions in the example
The order date is calculated using a normal distribution where 95% (2 std dev) of the dates selected will be today's date +- 20 days. It's also possible to specify an exact date range interval when generating dates.

## Data generation 
It's important to notice that the random values above are not created until you try to access them. This means that the creation of the structure above goes extremely quickly because it only builds up the expression tree and not the actual data.

## Person object
The values created inside the person object (FirstName, LastName, City, Country, Email etc) are persisted in that object. Before you access the email property, no value exists. When you access the property, an extension is used to create the property value, and the value is then stored inside the person object. This means that you'll always get the same value if you call the Email property twice on the same person object.