# Implementation of repositories in other methods

1. The controller does not call the dbContext directly, but it calls the repository and the repository calls the database through the dbContext. 

2. Other definition is added in the IRegionRepository. 

``` c#
Task<Region?> GetByIdAsync(Guid id);
```

2. Region can be null or it can have a value based on whether we were able to find the ID or not. So I will annotate this by a nullable region ("?") so that the response type is in nullable region.

3. Now we have to implement the above method in the SQLRegionRepository.cs file. 

```c#

 public async Task<Region?> GetByIdAsync (Guid id)
 {
     return await dbContext.Regions.FirstOrDefaultAsync(x => x.Id == id);
 }

 ```

 