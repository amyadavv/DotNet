# Walks Controller

1. In the last lecture we seeded some data for the difficulties and regions so that we could use this data to create walks for our application. And now it's time to create the new walks endpoint.

2. So I will create a new controller so I can close this dbcontext for now. And in the controllers I will right click on the controllers folder, add a new controller, I will select API from the left hand side and will use the API controller empty template. So click on that and click on the add button. I will call this the Walks controller. So I will rename this to `WalksController.cs`, click on the add button.

3. So we have the same empty API controller which is attribute. It has the attribute of `[ApiController]` telling our application that this is the API controller and not a MVC controller. We also have the route which is pointing to `/api/walks`. So if you reach this endpoint you will reach this controller and then we want to access the action method using the HTTP verbs.

```c#
[Route("api/[controller]")]
[ApiController]
public class WalksController : ControllerBase
{
}
```

4. The first action method that we will create for the Walks controller will be to create a new walk and we will go from there to perform all the other CRUD operations. So let's first create a new walk. So this will be the create walk and this will be a post method as we saw in the previous few lectures and sections which for regions. So this will be accessed through the POST HTTP verb and it will point to `/api/walks`. And now let's create the asynchronous method structure for this action method. So we'll say `public async Task<IActionResult>` and we can call this the `Create` method. Now because this is a post method, we would need to decorate this with the `[HttpPost]` attribute.

```c#
[HttpPost]
public async Task<IActionResult> Create()
{
}
```

5. And because this is a post method, we need a body that this method can accept as parameters and we will use that request DTO to create this new walk. So we want to create a new request DTO for this create method similar to how we did for the regions controller. So I can come to the DTO folder over here, right click, add a new class and I will call this the `AddWalkRequestDto` and the naming is quite similar to how we had the `AddRegionRequestDto`, but this is for the walk request and let's see what we want to receive from the swagger client or any other client.

6. So let's open the Walks domain model as well. And it has a few properties over here, so we'll just focus on this selection for now. We have the ID property, but we don't accept the ID from the client. The application creates us themselves and we have other properties over here which we want to accept from the client. So it's an easy thing to do would be to copy it from the domain model and paste it in the `AddWalkRequestDto`. And these will be the properties that we want to accept from Swagger. So we want the name, description, length in kilometers of that Walk, the Walk image URL, which is an optional parameter. Then we also need the difficulty ID for this walk, which will be hard, easy or medium, but the ID for it and also the region this walk belongs to, but also the ID of this region.

```c#
public class AddWalkRequestDto
{
    public string Name { get; set; }
    public string Description { get; set; }
    public double LengthInKm { get; set; }
    public string? WalkImageUrl { get; set; }
    public Guid DifficultyId { get; set; }
    public Guid RegionId { get; set; }
}
```

7. So we have the request already. Let's use this inside the controller. So I will say this input parameter will be coming `[FromBody]` and the parameter type will be add request sorry, `AddWalkRequestDto` and let's give it a name.

```c#
[HttpPost]
public async Task<IActionResult> Create([FromBody] AddWalkRequestDto addWalkRequestDto)
{
}
```

8. So now we are getting the input parameter from Swagger. The first thing we will do is to map this input parameter to a domain model of `Walk`. So let's map this DTO to domain model. You can also mention which DTO to which domain model. So we want to map the `AddWalkRequestDto` to the `Walk` domain model, but we don't want to map it manually because we have AutoMapper doing this stuff for us. We just want to create the mapping profile for this type of a mapping.

9. So I will open the mappings folder. Open the `AutoMapperProfiles`. And now I want to create a new map between the `AddWalkRequestDto` and the `Walk` domain model. And I can also do a reverse map in case I need it for later.

```c#
CreateMap<AddWalkRequestDto, Walk>().ReverseMap();
```

10. So with that, I can come back to the controller and using the mapper, which I will inject inside the controller, I can do the mapping. So let's create a constructor and using constructor injection, I will inject the mapper in here so `IMapper` which is coming from AutoMapper. Give it a name and press `Ctrl + .` to create and assign this field.

```c#
private readonly IMapper mapper;

public WalksController(IMapper mapper)
{
    this.mapper = mapper;
}
```

11. So now I can use this mapper property over here. So `mapper.Map` and we want to map it into a `Walk` domain model, press `Ctrl + .` to get this from the walk domain model folder. And after that we want to provide the source which is the request DTO over here. So let's collect that inside a variable so I can say `var walkDomainModel = mapper.Map<Walk>(addWalkRequestDto);`

12. Now I want to call the repository for walks and I want to create a new walk, but I don't have the repository for walks. So let's have. We'll have to create the repository. So I will create an interface first and then the concrete implementation. So right click on repositories, add a new class, and I will call this `IWalkRepository.cs`. Click on add. And because I didn't select it an interface, we have to make it an interface. So I will change this from a class to an interface because I only want the definition of the methods over here.

13. So first of all, we are creating the create method. So the name of the method is `CreateAsync` and it requires the `Walk` domain model. So I can say `Walk`, which is coming from the domain models folder, because repositories always deals with domain models and I can call this `walk` and in return it will have a `Task<Walk>` when this is successful.

```c#
public interface IWalkRepository
{
    Task<Walk> CreateAsync(Walk walk);
}
```

14. So now we have the method definition. We can now go on and create the concrete implementation. So right click on repositories again, add a new class this time and change this to `SQLWalkRepository.cs` and click enter. Now this concrete class will implement the `IWalkRepository` and it has a method that has not been implemented yet. So I will press `Ctrl + .` by clicking over here and implement the interface.

15. So we have the structure for the method ready. It's just now time to implement this method. I will first make the method asynchronous and we'll remove this `NotImplementedException` line. I will now use this `Walk` domain model and using the DB context, I will save it to the database, but in the repository we need the DB context. So let's inject that in the constructor as well. So `ctor` or press double tab and then let's inject this `NZWalksDbContext` and give it a name, let's say `dbContext`, press `Ctrl + .` create and assign field.

16. So we can now use this `dbContext`. And let's await on this because we will use the asynchronous method. So `dbContext.Walks.AddAsync(walk)` method and provide the value of the walk that is coming in. And once we have done that we will use the `await dbContext.SaveChangesAsync()` method and this will save the changes to the database and it will create a new walk for us. And finally we can return the walk back to the caller.

```c#
public class SQLWalkRepository : IWalkRepository
{
    private readonly NZWalksDbContext dbContext;

    public SQLWalkRepository(NZWalksDbContext dbContext)
    {
        this.dbContext = dbContext;
    }

    public async Task<Walk> CreateAsync(Walk walk)
    {
        await dbContext.Walks.AddAsync(walk);
        await dbContext.SaveChangesAsync();
        return walk;
    }
}
```

17. So we have the first method ready and we will use this method in the controller, but we haven't injected the repository, which is this new repository into our application. So don't forget to do that because otherwise you will end up in an exception that this because the controller won't be able to get any instance of this repository. So make sure once you have created a new interface and a new implementation, we need to inject this and we can inject this after this line. So I will copy paste this one more time and say I'm adding this service `IWalkRepository` and the implementation `SQLWalkRepository`. So now I've injected this in the `Program.cs` file.

```c#
builder.Services.AddScoped<IWalkRepository, SQLWalkRepository>();
```

18. I can now inject this in the constructor of the `WalksController`. So open `WalksController` again and in the constructor I can now inject the `IWalkRepository`, give it a name and assign field as well. Now let's use this private field and let's say `await walkRepository.CreateAsync(walkDomainModel);` because it doesn't have any other method for now and it we will give the domain model to this method.

```c#
private readonly IMapper mapper;
private readonly IWalkRepository walkRepository;

public WalksController(IMapper mapper, IWalkRepository walkRepository)
{
    this.mapper = mapper;
    this.walkRepository = walkRepository;
}
```

19. After this, we have to return the response back. So return a 201 Created. But we don't have a get method yet, so I'll just return a okay response for now with the method domain model, but we have to map it first to a DTO and we don't even have a DTO of `Walk`, which we will create just now. So I will write the comment `// Map Domain Model to DTO` because we are sending this back to the client.

20. So I will right click on the folder, add a class and I will change this to `WalkDto`. And `WalkDto` will have the same properties if you want to expose them. So I will copy the properties from here and we'll return this back inside the `WalkDto`. And for now, I have just copied the properties from here. I'm not giving the region information back or the difficulty information back, but we will see that in a later lecture. So I'm sending this back in the `WalkDto`.

```c#
public class WalkDto
{
    public Guid Id { get; set; }
    public string Name { get; set; }
    public string Description { get; set; }
    public double LengthInKm { get; set; }
    public string? WalkImageUrl { get; set; }
    public Guid DifficultyId { get; set; }
    public Guid RegionId { get; set; }
}
```

21. I can now come back and create a map for the domain model to DTO. So open the `AutoMapperProfiles` again, which is in the mappings folder. Create a new map and this time it will be between the `Walk` domain model and the `WalkDto`. And also do a reverse map because that's what we are doing over here now.

```c#
CreateMap<Walk, WalkDto>().ReverseMap();
```

22. So let's come back to the controller and this final thing will be use the mapper and I can do this inside the `Ok`, so `mapper.Map<WalkDto>(walkDomainModel)` and I have to map this to a DTO so `WalkDto` and map this from the `Walk` domain model. And with that we have our `Create` action method ready, and it's now time to test our functionality.

```c#
// CREATE Walk
// POST: /api/walks
[HttpPost]
public async Task<IActionResult> Create([FromBody] AddWalkRequestDto addWalkRequestDto)
{
    // Map DTO to Domain Model
    var walkDomainModel = mapper.Map<Walk>(addWalkRequestDto);

    await walkRepository.CreateAsync(walkDomainModel);

    // Map Domain Model to DTO
    return Ok(mapper.Map<WalkDto>(walkDomainModel));
}
```

23. So I will run the application. When we run our application, we see this new endpoint called `Walks` and it has the POST action method. So if I expand on this and click on the Try It Out button, we need a few details that we have to send through Swagger into the API so that the API can create the walk for us.

24. So let's give these names. Let's say I give a walk that is present in Wellington, so let's give the name of the walk which is Mount Victoria Lookout, let's say walk. Then we need a description. Let's just use any description for now because this is only for testing purposes. I'm saying this is an easy 20 to 30 minute walk to the lookout and other information. So let `LengthInKm`. Let's say this is five in kilometers. `WalkImageUrl` because this is optional, I will just keep it as `null` for now and then we need the `DifficultyId` and the `RegionId`.

25. So the difficulty of this walk, let's say this was an easy walk, so I would want to give the `DifficultyId` for the easy difficulty. Don't get confused with the ID that swagger is providing us because it is just providing us with a dummy `Guid` or a unique identifier. But we can't use this because we don't have a difficulty with this ID. So we would have to go back to our database and copy the `DifficultyId` from here that is present in our database. So let's select on that and let's select the easy `DifficultyId`. So I will copy that. Come back to swagger and paste the `DifficultyId` over here. And similarly, I would need the `RegionId` because this walk is in Wellington. I would copy the Wellington `RegionId`. So again, select the regions table and then copy the Wellington ID from here and paste it back inside Swagger.

26. So now we have our request, complete with all the information we need. And if I click on the execute button, it is now talking to the API and Entity Framework Core is creating this walk for us. So if I scroll down now, I see a 200 success response back and all the fields that we created. We also have the new identifier and AutoMapper did all the mapping for us. To confirm this from the database side, I will open SQL Server and right click on walks and select this and we have this new walk created for us, which is the Mount Victoria Lookout Walk, and we have all the information coming back as it should be.

27. So now that we have created the ADD method to add a walk, we will go on and create other methods, which is the get walks, get single walk. We will update a walk and we will delete a walk as well.