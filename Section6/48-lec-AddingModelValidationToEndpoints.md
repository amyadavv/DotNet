# Adding Model Validation To Endpoints

1. In regions controller we want to act on those endpoints that are accepting data. As you can see, the GET operations don't accept data.

2. If this is in a wrong format Guid, it will give us a 404 error anyway because it is unable to match to our route. `[Route("{id:Guid}")]`

3. we are getting the request in the create and the update endpoints. So we need to validate the create and update the endpoints for the region controller and in the walks controller.

4. We do model validations using data annotations on the request DTO and we can use it and we can then see model state of this model to see if it is valid or not.

5. So let's first work on the create method of the regions controller.

6. Open the AddRegionRequestDto.cs and add some data annotations to it and add validations to it.

7. We have three properties in here, which is the code, name and the region image URL. Now out of these three properties, we want two of these to have a value. These two properties can never be null, so we can add a required data attribute to it. So inside square brackets I can write [Required] and this is coming from System.ComponentModel.DataAnnotations.So ASP.NET Core has built in data annotations that we can use and we can then use the Model State to validate our model.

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

11. 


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

we can come back to the region controller where we have the create method and we want to check for these validations so we can use the model state.is valid property. So this is a property that we get along with Model State and we can use this property. It returns a Boolean saying if this model over here was a valid model or not and we can use it inside an if statement like this. So we'll say if model State is valid, then go on and do whatever you were doing and otherwise we can return a bad request. And as you know, if the validation is not met, we can return a bad request with the Model State object inside it. So with that change, it's now time to test our Create method and we'll try to put junk values in and see how our application responds to it. So I will run my application. The application is running and I'll come to the region's endpoint. And I made changes to the post method, which is creating a new region. So click on Try It Out, and in here I have to modify the code so that it is, let's say, just one character. So let's say just that and just put anything over here, a valid name, and this can be null if I send the values to the API. Let's see what happens. If I scroll down, I get a 400 bad request over here, which means our model was not valid. And in the response body it says that one or more validation occurs, errors occurred and it's a status of 400. And the code in the errors say that code has to be maximum of three characters. So there are errors on the code property inside this model. So we have seen this message that we passed from the model. Now let's say if we are passing four characters or more, so let's execute this. And if you see here, the message changed and now it is showing the message for the max length property or the max length check. So now we can see a different message. And if everything was fine, let's say this is A, B, C, and I'm passing this as null, but we can't receive NULL because this is a required field and if we execute this now, we get a 400 response back again saying that the name field is required. So you see how easy it is to implement model state validations into our API. And we have just done it for one of these endpoints and we have the Model State is valid property that just tells us if the model is valid or not. We will go on and add these validations to the other APIs that we have. That is the update. So let's stop the application and let's add the model validation to the update region request as well. And similar to the before the ADD region request, which I can just open from here, I can basically copy it because the validations ideally are the same on ADD and update because our, our business business is requiring that. So I'm copying the same validations in the update. If you have if you have requirements for a different validation, you can totally go ahead and add the data annotations as per your liking or the business requirements. So now that this is done, I can now have the same Model state validation over here. So let's say if Model state.is valid, then we go on and update our region and otherwise we return a bad request. And we return the Model State in that bad request. And with that we have validated two of our endpoints. So now we can switch to the VOCs controller, which will have two endpoints as well, the create and the update. So let's go on and validate the create first. So add VOC and in here let's see what required properties we have. So I need the ID, sorry, the name to be required. Then the description to be required length. The image is not required, but I do need the difficulty ID and the region ID. So all these are required fields apart from the VOC image URL. After that let's use the same name like let's say a minimum of something on the name. So, so a max length of let's say 100 on the VOC. And for the description, let's say it's a thousand characters on the description and length. Let's say length has a range of something. So we also have a range over here which we can provide a minimum and a maximum. So let's say the minimum was zero and the maximum was 50km long. So that and then we have difficulty ID and the region ID So with that, we have also given the data annotations for validations on this ad VOC request, DTO and we'll do something similar for the update as well. So update VOC request DTO would ideally be the same, so I will copy all of this and paste it to the update model as well. So the validations have been added and it's now time to block the invalid requests from the controller. So works controller on the create method, I will use the if condition if model state.is valid. Then create this walk and otherwise just return a bad request with the Model State because that has the collection of errors and I'll do the same thing on the update. So I'll say Model State is valid then go on and update it. Otherwise return a bad request with the Model State. So with that we are blocking all of our endpoints and we are blocking all the bad data from the endpoints. And if you test this functionality, it will behave exactly the same as how we tested the initial method. So I would suggest you to go on and run your application and test out the different model validations. And if you have different requirements, you can add different data annotations.