# Shuffle(): 
The method introduced in .Net 8.0 that helps randomize the order of an array

` Console.WriteLine("Shuffle Numbers:");
  int[] numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
  Random.Shared.Shuffle(numbers);
  int index = 1;
  numbers.ToList().ForEach(n => Console.WriteLine($"{index++}. number => {n}"));
`

#  Keyed DI Service:
Net 8.0 with. Dependency Injection, as you know, is changing now. Essentially, it gives us the ability to register the same services multiple times under different names and add a specific type/name combination. To make this possible, a new interface, “IKeyedServiceProvider”, that extends our old friend “IServiceProvider” with two new methods, comes into our lives. GetKeyedService(type serviceType, object? serviceKey); object GetRequiredKeyedService(type serviceType, object? serviceKey). In fact, these are methods that make things much easier. We will examine these structures in detail with a simple example shortly.

`object? GetKeyedService(Type serviceType, object? serviceKey);
object GetRequiredKeyedService(Type serviceType, object? serviceKey);
`

`builder.Services.AddKeyedSingleton<ISqlService, SqlService>("sql");
builder.Services.AddKeyedSingleton<IOracleService, OracleService>("oracle");
`

# Performance Improvement in System.Text.Json:

It would not be wrong to say that the Serialization methods that come with System.Text.Json are much more performant and more readable than Newtonsoft.

`IGeo circile = new Circle { Pi = 3.141592,R=2 };
var jsonCircile= JsonSerializer.Serialize(circile);
Console.WriteLine("Circile Json: " + jsonCircile);
 
IGeo square = new Square { X=5 };            
var jsonSquare= JsonSerializer.Serialize(square);
Console.WriteLine("Square Json: "+jsonSquare);`

# Default Lambda Expression:

As seen below, lambda expression allows assigning default values in C# 12.
Lambda Expression allows it to be used as a child method within a method.

`    
    var defaultVergiOrani = (int vergi = 18) => vergi + 2;
`

# Breaking Change: In C#12, the "ref" parameter can replace the "in" parameter;

` var i = 5;
  System.Console.WriteLine(new Car().Name(ref i)); // C#11'de "Park" yazar ama C# 12'de "Car" yazar.
  System.Console.WriteLine(CarExtension.Name(new Car(), ref i));
  System.Console.WriteLine("".PadRight(80, '*'));
`