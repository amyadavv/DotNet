# Walks Controller

1. So I will create a new controller 'WalksController.cs'.

2. So we have the same empty API controller it has the attribute of `[ApiController]` telling our application that this is the API controller and not a MVC controller. We also have the route which is pointing to `/api/walks`.

3. This will be the create walk and this will be a post method. So this will be accessed through the POST HTTP verb and it will point to `/api/walks`.

```c#
[HttpPost]
public async Task<IActionResult> Create() { }

```

4. And because this is a post method, we need a body that this method can accept as parameters and we will use that request DTO to create this new walk. So we want to create a new request DTO for this create method. I will create a `AddWalkRequestDto.cs` class.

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

```c#
//Walks Controller

[HttpPost]
public async Task<IActionResult> Create([FromBody] AddWalkRequestDto addWalkRequestDto) { }

```

6. So we want to map the `AddWalkRequestDto` to the `Walk` domain model, but we don't want to map it manually because we have AutoMapper doing this stuff for us. We just want to create the mapping profile for this type of a mapping. `CreateMap<AddWalkRequestDto, Walk>().ReverseMap();`

7. Now inject mapping inside the controller.

```c#
private readonly IMapper mapper;

public WalksController(IMapper mapper)
{
    this.mapper = mapper;
}
```

8. We'll have to create the repository `IWalkRepository.cs`. We are creating the create method. So the name of the method is `CreateAsync` and it requires the `Walk` domain model because repositories always deals with domain models and I can call this `walk` and in return it will have a `Task<Walk>` when this is successful.

```c#
public interface IWalkRepository
{
    Task<Walk> CreateAsync(Walk walk);
}
```

9. Now we have to create the concrete implementation `SQLWalkRepository.cs`. Now this concrete class will implement the `IWalkRepository` and it has a method that has not been implemented yet.

```c#
using NZWalk.API.Data;
using NZWalk.API.Models.Domain;

namespace NZWalk.API.Repositories
{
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
}

```

10. So we have the first method ready and we will use this method in the controller, but we haven't. So don't forget to injected this new repository into our application otherwise you will end up in an exception because the controller won't be able to get any instance of this repository. ` builder.Services.AddScoped<IWalkRepository, SQLWalkRepository>(); `

11. I can now inject IWalkRepository in the constructor of the `WalksController`. 

```c#
private readonly IMapper mapper;
private readonly IWalkRepository walkRepository;

public WalksController(IMapper mapper, IWalkRepository walkRepository)
{
    this.mapper = mapper;
    this.walkRepository = walkRepository;
}
```

13. We have to return the response back. So return a 201 Created. But we don't have a get method yet, so I'll just return a okay response for now with the method domain model, but we have to map it first to a DTO and we don't even have a DTO of `Walk`. 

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

14. Create a map for the domain model to DTO. `CreateMap<Walk, WalkDto>().ReverseMap();`


```c#
// Walks controller

using AutoMapper;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using NZWalk.API.Models.Domain;
using NZWalk.API.Models.DTO;
using NZWalk.API.Repositories;

namespace NZWalk.API.Controllers
{
    //api/walks
    [Route("api/[controller]")]
    [ApiController]
    public class WalksController : ControllerBase
    {
        private readonly IMapper mapper;
        private readonly IWalkRepository walkRepository;

        public WalksController(IMapper mapper, IWalkRepository walkRepository)
        {
            this.mapper = mapper;
            this.walkRepository = walkRepository;
        }

        // POST: api/walks
        [HttpPost]
        public async Task<IActionResult> Create([FromBody] AddWalkRequestDto addWalkRequestDto)
        {
            // Map DTO to domain model
            var walkDomainModel = mapper.Map<Walk>(addWalkRequestDto);

            await walkRepository.CreateAsync(walkDomainModel);

            // Map domain model to DTO

            return Ok(mapper.Map<WalkDTO>(walkDomainModel));
        }
    }
}

```

```c#
// AutoMapperProfiles

using AutoMapper;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using NZWalk.API.Models.Domain;
using NZWalk.API.Models.DTO;
using NZWalk.API.Repositories;

namespace NZWalk.API.Controllers
{
    //api/walks
    [Route("api/[controller]")]
    [ApiController]
    public class WalksController : ControllerBase
    {
        private readonly IMapper mapper;
        private readonly IWalkRepository walkRepository;

        public WalksController(IMapper mapper, IWalkRepository walkRepository)
        {
            this.mapper = mapper;
            this.walkRepository = walkRepository;
        }

        // POST: api/walks
        [HttpPost]
        public async Task<IActionResult> Create([FromBody] AddWalkRequestDto addWalkRequestDto)
        {
            // Map DTO to domain model
            var walkDomainModel = mapper.Map<Walk>(addWalkRequestDto);

            await walkRepository.CreateAsync(walkDomainModel);

            // Map domain model to DTO

            return Ok(mapper.Map<WalkDTO>(walkDomainModel));
        }
    }
}

 ```