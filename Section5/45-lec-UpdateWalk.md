# `UpdateWalk` Action Method

1. WalksController.cs

``` c#

// Update walk by Id 
// PUT: /api/Walks/{id}
[HttpPut]
[Route("{id:Guid}")]
public async Task <IActionResult>  Update ([FromRoute] Guid id, [FromBody] UpdateWalkRequestDto updateWalkRequestDto )
{
    var walkDomainModel = mapper.Map<Walk>(updateWalkRequestDto);
    walkDomainModel = await walkRepository.UpdateAsync(id, walkDomainModel);

    if(walkDomainModel == null)
    {
        return NotFound();
    }

    return Ok(mapper.Map<WalkDTO>(walkDomainModel));
}

```

2. UpdateWalkRequestDto.cs

``` c#

namespace NZWalk.API.Models.DTO
{
    public class UpdateWalkRequestDto
    {
        public string Name { get; set; }
        public string Description { get; set; }
        public double LengthInKm { get; set; }
        public string WalkImageUrl { get; set; }
        public Guid DifficultyId { get; set; }
        public Guid RegionId { get; set; }
    }
}

```

3. AutoMapperProfiles.cs --> `CreateMap<UpdateWalkRequestDto, Walk>().ReverseMap();`

4. IWalkRepository.cs --> `Task<Walk?> UpdateAsync(Guid id, Walk walk);`

5. SQLWalkRepository.cs

```c#

public async Task<Walk?> UpdateAsync (Guid id, Walk walk)
{
    var existingWalk = await dbContext.Walks.FirstOrDefaultAsync(x => x.Id == id);

    if(existingWalk == null)
    {
        return null;
    }

    existingWalk.Name = walk.Name;
    existingWalk.Description = walk.Description;
    existingWalk.LengthInKm = walk.LengthInKm;
    existingWalk.WalkImageUrl = walk.WalkImageUrl;
    existingWalk.DifficultyId = walk.DifficultyId;
    existingWalk.RegionId = walk.RegionId;

    await dbContext.SaveChangesAsync();

    return existingWalk;

}
```