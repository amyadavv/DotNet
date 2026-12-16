# GetAll Action Method

1. Walks Controller

```c#

  public async Task<IActionResult> GetAll ()
 {
    var walksDomainModel = await walkRepository.GetAllAsync();
     return Ok(mapper.Map<List<WalkDTO>>(walksDomainModel));
 }


// IWalkRepository.cs

  Task<List<Walk>> GetAllAsync();

// SQLWalkRepository.cs

public async Task<List<Walk>> GetAllAsync()
{
    return await dbContext.Walks.ToListAsync();
}

```