# Implementation of Auto mapper

0. In our NZWalk API till now we do mapping the domain models to Dtos and we were also doing the mapping between a DTO to a domain model and vice versa, sometimes even twice in the same method, because you were receiving a DTO and we also wanted to expose a DTO, but we had a domain model in between. So things like these, which are just repetitive and redundant, auto mapper takes away quite a lot of that with a single line of code. So implementing auto mapper will make your code look much cleaner and much reliable. 

1. Auto mapper is just another way to do this stuff. It is not a complete replacement, so if you want, you can stick with this mapping of the DTOs to domain models or the domain models to DTOs. Thats is totally fine. But if you want, you can also reduce these lines of code by a single line of code by using auto mapper.

2. To use auto mapper we have to install the packages for auto mapper. Right click on the dependencies - click manage NuGet packages and browse for package called 'auto mapper'. 

3. We now want to create the mapping profiles for our models. For that I will create a folder inside the project. Inside the mappings folder I will create a profiles class, or you can also call it a mapping class. 

4. Now the AutoMapperProfiles class inherits from a class from the Auto mapper package, which is the profile class (Profile).

5. After that we have to create a constructor and inside the constructor we will now create the mappings. Mappings can be created using the method CreateMap<>. CreateMap<> needs two types, it needs a type of source and it needs a type of destination. So we are taking a source and a destination and auto mapper is doing the mapping for us. If the name of the property is exactly match with each other, auto mapper will just map the value of that property from the source to the destination. And if they are not matching, we have to explicitly define the mapping between those properties in these two models.

6. For an example, if we had two classes, a user DTO and a user domain model, and they had some properties, for example, a property called full name in the user DTO, and a property called full name in the user domain model, then in the auto mapper we could define the property mapping like, let's say we need the source first. So let's say there is a conversion happening from DTO to domain model. So UserDTO as a source and the destination is UserDomain model. - CreateMap<UserDTO, UserDomain>();

7. Now auto mapper does give us a smart way to do a reverse mapping as well. In case you also want to map domain model to DTO. Either you can just type it one more time and change the values around, or you can use a reverse map. Using a reverse map, auto mapper automatically defines a reverse map between the source and destination as well. -  CreateMap<UserDTO, UserDomain>().ReverseMap();

```c#

using AutoMapper;

namespace NZWalks.API.Mappings
{
    public class AutoMapperProfiles : Profile
    {
        public AutoMapperProfiles()
        {
            CreateMap<UserDTO, UserDomain>().ReverseMap();
        }
    }

    public class UserDTO
    {
       public string FullName { get; set; }
    }
    public class UserDomain
    {
        public string FullName { get; set; }
    }
}
```

8. What will happen if the property names were slightly different in each of the domain and DTO, which could totally be possible. So let's say our user domain model had the property of 'Name', and that's the full name as well. And the UserDTO has the property of 'FullName'. Now auto mapper won't be able to map the property because the property names don't match and hence it won't be able to map the 'FullName' to the 'name' property. In the domain model we have to do something different over here, before the reverse map I want to also use this method 'ForMember', and we will say ForMember(x => x.Name, opt => opt.MapFrom(x => x.FullName)); and we can explicitly define where to map the value from in the source. So I am telling auto mapper put the value here -  'UserDomain' 'Name' from  'UserDTO' 'FullName' property. And with that we are now defining explicitly the mapping between properties as well.

```c#


using AutoMapper;

namespace NZWalks.API.Mappings
{
    public class AutoMapperProfiles : Profile
    {
        public AutoMapperProfiles()
        {
            CreateMap<UserDTO, UserDomain>()
            .ForMember(x => x.Name, opt => opt.MapFrom(x => x.FullName))
            .ReverseMap();
        }
    }

    public class UserDTO
    {
       public string FullName { get; set; }
    }
    public class UserDomain
    {
        public string Name { get; set; }
    }
}


```

9. We know the property names are the same, we don't have to define member properties the mapping properties explicitly. We can also add '.ReverseMap();' in case we are using the regionDTO to region. 

```c#

using AutoMapper;
using NZWalk.API.Models.Domain;
using NZWalk.API.Models.DTO;

namespace NZWalk.API.Mappings
{
    public class AutoMapperProfiles: Profile
    {
        public AutoMapperProfiles()
        {
            CreateMap<Region, RegionDto>().ReverseMap();
        }
    }
}


```

10. But before we can actually use auto mapper we have to tell the application to use these profiles when the application starts. Now we have to inject the auto mapper when the application starts in program.cs file. So now when the application runs, it will scan for all the mappings that it could find in this file and it will basically have that stored. And when it needs it, it will be injected in the controller so that we can use the mapping whenever we want to.

'builder.Services.AddAutoMapper(cfg => cfg.AddProfile<AutoMapperProfiles>());'

11. mapper.Map<List<RegionDto>>(regionsDomain);" It takes a type so it needs a destination. So we were converting map domain models to dtos which is a list of region dto. So we need a list of region dot and in bracket we want to supply the source which is region domain model. So we are converting/mapping domain model to dto. 

``` c#

using AutoMapper;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using NZWalk.API.Data;
using NZWalk.API.Models.Domain;
using NZWalk.API.Models.DTO;
using NZWalk.API.Repositories;

namespace NZWalk.API.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class RegionsController : ControllerBase
    {
        private readonly NZWalksDbContext dbContext;
        private readonly IRegionRepository regionRepository;
        private readonly IMapper mapper;

        public RegionsController(NZWalksDbContext dbContext, IRegionRepository regionRepository, IMapper mapper)
        {
            this.dbContext = dbContext;
            this.regionRepository = regionRepository;
            this.mapper = mapper;
        }

        // Get all regions 
        [HttpGet]
        public async Task <IActionResult> GetAll()
        {
            var regionsDomain = await regionRepository.GetAllAsync();

            return Ok(mapper.Map<List<RegionDto>>(regionsDomain));
        }


        // GET REGION BY ID
        [HttpGet]
        [Route("{id:Guid}")]
        public async Task <IActionResult> GetById([FromRoute] Guid id)
        {
            //var region = dbContext.Regions.Find(id);
            var regionDomain = await regionRepository.GetByIdAsync(id);

            if (regionDomain == null)
            {
                return NotFound();
            }

            return Ok(mapper.Map<RegionDto>(regionDomain));
        }


        // POST
        [HttpPost]
        public async Task<IActionResult> Create([FromBody] AddRegionRequestDto addRegionRequestDto)
        {

            var regionDomainModel = mapper.Map<Region>(addRegionRequestDto);

            regionDomainModel = await regionRepository.CreateAsync(regionDomainModel);

            var regionDto = mapper.Map<RegionDto>(regionDomainModel);

            return CreatedAtAction(nameof(GetById), new { id = regionDto.Id }, regionDto);
        }


        [HttpPut]
        [Route("{id:Guid}")]
        public async Task<IActionResult> Update([FromRoute] Guid id, [FromBody] UpdateRegionRequestDto updateRegionRequestDto)
        {
            var regionDomainModel = mapper.Map<Region>(updateRegionRequestDto);

            regionDomainModel =  await regionRepository.UpdateAsync( id, regionDomainModel);

            if (regionDomainModel == null)
            {
                return NotFound();
            }

            return Ok(mapper.Map<RegionDto>(regionDomainModel));

        }


        [HttpDelete]
        [Route ("{id:Guid}")]

        public async Task<IActionResult> Delete([FromRoute] Guid id)
        {
            var regionDomainModel = await regionRepository.DeleteAsync(id);

            if(regionDomainModel == null)
            {
                return NotFound();
            }

            return Ok(mapper.Map<RegionDto>(regionDomainModel));
        }
    }
}

// AutoMapperProfiles: 

using AutoMapper;
using NZWalk.API.Models.Domain;
using NZWalk.API.Models.DTO;

namespace NZWalk.API.Mappings
{
    public class AutoMapperProfiles: Profile
    {
        public AutoMapperProfiles()
        {
            CreateMap<Region, RegionDto>().ReverseMap();
            CreateMap<AddRegionRequestDto, Region>().ReverseMap();
            CreateMap<UpdateRegionRequestDto, Region>().ReverseMap();
            CreateMap<AddWalkRequestDto, Walk>().ReverseMap();
            CreateMap<Walk, WalkDTO>().ReverseMap();
        }
    }
}


```