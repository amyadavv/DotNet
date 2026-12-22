# Delete Controller

1. Walks Controller

```c#

 // Delte a Walk By Id
 // DELETE: /api/Walks/{id}
 [HttpDelete]
 [Route("{id:Guid}")]
 public async Task<IActionResult> Delete([FromRoute] Guid id)
 {
     var deletedWalkDomainModel = await walkRepository.DeleteAsync(id);

     if(deletedWalkDomainModel == null)
     {
         return NotFound();
     }

     return Ok(mapper.Map<WalkDTO>(deletedWalkDomainModel));

 }
```

2. IWalkRepository.cs - `Task<Walk?> DeleteAsync(Guid id);`

3. SQLWalkRepository

``` c#
public async Task<Walk?> DeleteAsync (Guid id )
{
    var existingWalk = await dbContext.Walks.FirstOrDefaultAsync(x => x.Id == id);

    if(existingWalk == null)
    {
        return null;
    }

    dbContext.Walks.Remove(existingWalk);
    await dbContext.SaveChangesAsync();

    return existingWalk;

}
```