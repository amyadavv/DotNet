# Adding Model Validation To Endpoints

1. In regions controller we want to act on those endpoints that are accepting data. As you can see, the GET operations don't accept data.

2. If this is in a wrong format Guid, it will give us a 404 error anyway because it is unable to match to our route. `[Route("{id:Guid}")]`

3. We are getting the request in the create and the update endpoints. So we need to validate the create and update the endpoints for the region controller and in the walks controller.

4. We do model validations using data annotations on the request DTO and we can use it and we can then see model state of this model to see if it is valid or not.

5. So let's first work on the create method of the regions controller.

6. Open the AddRegionRequestDto.cs and add some data annotations to it and add validations to it.

7. We have three properties in here, which is the code, name and the region image URL. Now out of these three properties, we want two of these to have a value. These two properties can never be null, so we can add a required data attribute to it. So inside square brackets I can write [Required] and this is coming from System.ComponentModel.DataAnnotations. So ASP.NET Core has built in data annotations that we can use and we can then use the Model State to validate our model.

8. So I will mark this code property as [Required] and I will also mark the name property as [Required] because they both are not nullable.

9. Finally, RegionImageUrl is not required because it's an optional parameter, so I won't apply the required data annotation to this property.

```c# 
using System.ComponentModel.DataAnnotations;

namespace NZWalk.API.Models.DTO
{
    public class AddRegionRequestDto
    {
        [Required]
        public string Code { get; set; }

        [Required]
        public string Name { get; set; }
        public string? RegionImageUrl { get; set; }
    }
}

```

10. After that, let's say you have a certain condition on the code. Let's say if your application or your business decides to go on with validation that code will always be three characters. I can have a min and max length check on the code field, for example. ASP.NET Core also provides us with min and max length checks. You can also specify the error message that will show up when this validation is not met. 

``` c#

using System.ComponentModel.DataAnnotations;

namespace NZWalk.API.Models.DTO
{
    public class AddRegionRequestDto
    {
        [Required]
        [MinLength(3, ErrorMessage = "Code has to be a minimum of 3 characters")]
        [MaxLength(3, ErrorMessage = "Code has to be a maximum of 3 characters")]
        public string Code { get; set; }

        [Required]
        [MaxLength(100, ErrorMessage = "Name has to be a maximum of 100 characters")]
        public string Name { get; set; }
        public string? RegionImageUrl { get; set; }
    }
}


```

11. In the region controller create method to check the validations we can use the `ModelState.IsValid` property. So this is a property that we get along with Model State and we can use this property. It returns a Boolean saying if this model over here was a valid model or not and we can use it inside an if statement. If the validation is not met, we can return a bad request with the Model State object inside it.

```c#

// POST
[HttpPost]
public async Task<IActionResult> Create([FromBody] AddRegionRequestDto addRegionRequestDto)
{
    if(ModelState.IsValid)
    {
        var regionDomainModel = mapper.Map<Region>(addRegionRequestDto);

        regionDomainModel = await regionRepository.CreateAsync(regionDomainModel);

        var regionDto = mapper.Map<RegionDto>(regionDomainModel);

        return CreatedAtAction(nameof(GetById), new { id = regionDto.Id }, regionDto);
    }
    else
    {
        return BadRequest(ModelState);
    }

   
}

```

12. RegionController.cs and UpdateRegionRequestDto.cs

``` c# 

[HttpPut]
[Route("{id:Guid}")]
public async Task<IActionResult> Update([FromRoute] Guid id, [FromBody] UpdateRegionRequestDto updateRegionRequestDto)
{
    if(ModelState.IsValid)
    {
        var regionDomainModel = mapper.Map<Region>(updateRegionRequestDto);

        regionDomainModel = await regionRepository.UpdateAsync(id, regionDomainModel);

        if (regionDomainModel == null)
        {
            return NotFound();
        }

        return Ok(mapper.Map<RegionDto>(regionDomainModel));
    }
    else
    {
        return BadRequest(ModelState);
    }
}

```

``` c#

using System.ComponentModel.DataAnnotations;

namespace NZWalk.API.Models.DTO
{
    public class UpdateRegionRequestDto
    {
        [Required]
        [MinLength(3, ErrorMessage = "Code has to be a minimum of 3 characters")]
        [MaxLength(3, ErrorMessage = "Code has to be a maximum of 3 characters")]
        public string Code { get; set; }

        [Required]
        [MaxLength(100, ErrorMessage = "Name has to be a maximum of 100 characters")]
        public string Name { get; set; }
        public string? RegionImageUrl { get; set; }
    }
}


```

13. AddWalkRequestDto.cs, UpdateWalkRequestDto.cs, and WalkController.cs

``` c#

using System.ComponentModel.DataAnnotations;

namespace NZWalk.API.Models.DTO
{
    public class AddWalkRequestDto
    {
        [Required]
        [MaxLength(100, ErrorMessage = "Name has to be a maximum of 100 characters")]
        public string Name { get; set; }

        [Required]
        [MaxLength(1000, ErrorMessage = "Description has to be a maximum of 1000 characters")]
        public string Description { get; set; }

        [Required]
        [Range(0,50)]
        public double LengthInKm { get; set; }

        public string? WalkImageUrl { get; set; }

        [Required]
        public Guid DifficultyId { get; set; }

        [Required]
        public Guid RegionId { get; set; }
    }
}

```

``` c#

using System.ComponentModel.DataAnnotations;

namespace NZWalk.API.Models.DTO
{
    public class UpdateWalkRequestDto
    {
        [Required]
        [MaxLength(100, ErrorMessage = "Name has to be a maximum of 100 characters")]
        public string Name { get; set; }

        [Required]
        [MaxLength(1000, ErrorMessage = "Description has to be a maximum of 1000 characters")]
        public string Description { get; set; }

        [Required]
        [Range(0, 50)]
        public double LengthInKm { get; set; }

        public string? WalkImageUrl { get; set; }

        [Required]
        public Guid DifficultyId { get; set; }

        [Required]
        public Guid RegionId { get; set; }
    }
}


```

``` c#

// POST: api/walks
[HttpPost]
public async Task<IActionResult> Create([FromBody] AddWalkRequestDto addWalkRequestDto)
{
    if(ModelState.IsValid)
    {
        // Map DTO to domain model
        var walkDomainModel = mapper.Map<Walk>(addWalkRequestDto);

        await walkRepository.CreateAsync(walkDomainModel);

        // Map domain model to DTO

        return Ok(mapper.Map<WalkDTO>(walkDomainModel));
    }
    else
    {
        return BadRequest(ModelState);
    }
    
}


// Update walk by Id 
// PUT: /api/Walks/{id}
[HttpPut]
[Route("{id:Guid}")]
public async Task <IActionResult>  Update ([FromRoute] Guid id, [FromBody] UpdateWalkRequestDto updateWalkRequestDto )
{
    if(ModelState.IsValid)
    {
        var walkDomainModel = mapper.Map<Walk>(updateWalkRequestDto);
        walkDomainModel = await walkRepository.UpdateAsync(id, walkDomainModel);

        if (walkDomainModel == null)
        {
            return NotFound();
        }

        return Ok(mapper.Map<WalkDTO>(walkDomainModel));

    }
    
    else
    {
        return BadRequest(ModelState);
    }
}

```