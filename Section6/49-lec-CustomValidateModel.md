# Custom Validate Model

1. We saw how we could use Model State is valid property to check for the validation of our models, but there is a lot cleaner way which is a slightly advanced technique, is to create a custom action filter so we don't have to check ModelState.IsValid in the controller again and again.

2. Now we have to create a folder and a custom action filter. Now add a new folder and call it `CustomActionFilters`. Inside this, we will create a new class and call it `ValidateModelAttribute.cs` because we are creating an attribute which we can decorate the method with and that will automatically check before coming inside the method. It will check for the model. And if the request is bad or it is not valid, then it will return a bad request. Otherwise it will come inside the method.

3. So now we have to use the the `ActionFilterAttribute` and inherit from that class. And now we have to override the `OnActionExecuting` method. So this is the `OnActionExecuting` method and we are overriding that because we are creating a custom `ValidateModelAttribute`. 

4. You can access the `ModelState` using the `context`. So this will be our custom `ValidateModelAttribute` and using this attribute, we can assign this now to the controller method.

``` c# 

using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;

namespace NZWalk.API.CustomActionFilters
{
    public class ValidateModelAttribute : ActionFilterAttribute
    {
        public override void OnActionExecuting(ActionExecutingContext context)
        {
            if(context.ModelState.IsValid == false)  // this means it is not valid 
            {
                context.Result = new BadRequestResult();  // return a 400 response
            }
        }
    }
}

```

5. So instead of doing the check explicitly inside the method, we can remove this and keep it as is as it was before. But now add the `ValidateModel` attribute to the method and with just that single line, we are now checking the model before it even comes inside the method.

6. WalkController.cs and RegionController.cs 
``` c#

 // POST: api/walks
 [HttpPost]
 [ValidateModel]
 public async Task<IActionResult> Create([FromBody] AddWalkRequestDto addWalkRequestDto)
 {           
     // Map DTO to domain model
     var walkDomainModel = mapper.Map<Walk>(addWalkRequestDto);

     await walkRepository.CreateAsync(walkDomainModel);

     // Map domain model to DTO

     return Ok(mapper.Map<WalkDTO>(walkDomainModel));
     
 }


 // Update walk by Id 
 // PUT: /api/Walks/{id}
 [HttpPut]
 [Route("{id:Guid}")]
 [ValidateModel]
 public async Task <IActionResult>  Update ([FromRoute] Guid id, [FromBody] UpdateWalkRequestDto updateWalkRequestDto )
 {
     var walkDomainModel = mapper.Map<Walk>(updateWalkRequestDto);
     walkDomainModel = await walkRepository.UpdateAsync(id, walkDomainModel);

     if (walkDomainModel == null)
     {
         return NotFound();
     }

     return Ok(mapper.Map<WalkDTO>(walkDomainModel));

 }
```


``` c#

 // POST
 [HttpPost]
 [ValidateModel]
 public async Task<IActionResult> Create([FromBody] AddRegionRequestDto addRegionRequestDto)
 {            
     var regionDomainModel = mapper.Map<Region>(addRegionRequestDto);

     regionDomainModel = await regionRepository.CreateAsync(regionDomainModel);

     var regionDto = mapper.Map<RegionDto>(regionDomainModel);

     return CreatedAtAction(nameof(GetById), new { id = regionDto.Id }, regionDto);
    
 }


 [HttpPut]
 [Route("{id:Guid}")]
 [ValidateModel]
 public async Task<IActionResult> Update([FromRoute] Guid id, [FromBody] UpdateRegionRequestDto updateRegionRequestDto)
 {
     var regionDomainModel = mapper.Map<Region>(updateRegionRequestDto);

     regionDomainModel = await regionRepository.UpdateAsync(id, regionDomainModel);

     if (regionDomainModel == null)
     {
         return NotFound();
     }

     return Ok(mapper.Map<RegionDto>(regionDomainModel));
 }

```