# GetWalkById Action Method

1. WalkController.cs

``` c# 
 // Get Walk By Id
 // GET: api/walks/{id}

 [HttpGet]
 [Route("{id:Guid}")]
 // We include Guid above here because it will make type safe.

 public async Task<IActionResult> GetById ([FromRoute] Guid id)
 {
     var walkDomainModel = await walkRepository.GetByIdAsync(id);

     if(walkDomainModel == null)
     {
         return NotFound();
     }

     return Ok(mapper.Map<WalkDTO>(walkDomainModel));
 }

```

2. IWalkRepository.cs `Task<Walk?> GetByIdAsync(Guid id);`

3. SQLWalkRepository.cs 

```c#

public async Task <Walk?> GetByIdAsync (Guid id)
{
    return await dbContext.Walks.Include("Difficulty").Include("Region").FirstOrDefaultAsync(x => x.Id == id);
    // Id is the Id present in the domain model or the DB, 
    // and id is the id which is coming from the route
}

```