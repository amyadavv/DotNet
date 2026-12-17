# Navigation Properties in Entity Framework Core

1. In entity framework, core navigation properties are properties that allow us to navigate from one domain model to another or from one entity to another in a relational database. ( Domain Model is also know as entity ).

2. Navigation properties are defined as properties in a C-sharp class that represent a relationship between two entities.

3. Navigation properties are typically defined in the form of an object or collection of object that reference another entity or entities. For example, if you have two entities in your database such as Walk and Region, you might define a navigation property in the walk class to represent the region this walk is present in. That's what we have done in our application as well. We have a walk class and at the bottom of the class, if you see we have defined the navigation properties that define the relationship between a walk and a difficulty and also a walk and a region. So when we use entity framework core, we can get the information about the difficulty and the region this walk is in. 
<!-- But currently the below example does not do the proper navigation.  -->

``` c# 

namespace NZWalk.API.Models.Domain
{
    public class Walk
    {
        public Guid Id { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public double LengthInKm { get; set; }
        public string WalkImageUrl { get; set; }
        public Guid DifficultyId { get; set; }
        public Guid RegionId { get; set; }

        public Difficulty Difficulty { get; set; }
        public Region Region { get; set; }

    }
}

```

4. Now use these navigation properties inside our repository to fetch the information for difficulty and the region.
 
5. So open repository, which is the `SQLWalkRepository`. And at the moment in the get all method, we are getting all the walks back, but we are not able to get the difficulty or the region information back.

6. 
  
  
  
   Now entity Framework Core provides us with a very easy solution and that is using a single method called include. Before we send this list back, we have to use another method which is called an include. And if you open brackets, it says as a string, provide me with the navigation property path. And this is what we have to give to it so we can say the navigation property for this work was basically difficulty and region. So I will say include difficulty as a string and I can also say include the region, which is I just want to copy the name so that I don't misspell it. So include the region as well. Now using these two methods, when the DBCONTEXT goes to the database to collect all the works, it will also collect the information for the difficulty using the difficulty ID that this has over here. And also it will collect the region information through the region id that it has. So using these two methods or just one method, which is the include method, we are able to get the related data for this table back. There is another way to write this if you want to make it type safe and that is to use an action so x such that x dot and it will refer the difficulty property. And this is the same as we have over here but is type safe. But I want to later on make generic repositories. So I will keep this as a string for now and because it solves the same purpose, I will keep this as it is. So it's now time to test our solution and see if we are getting the difficulty information and the region information back inside the response. So we will get the response back in the domain. If we open the controller, we open the box controller. So we will get the response over here in the domain model. But the walk DTO doesn't have enough information to present the region and the difficulty back. So I will also include the region information. So I will say this is the region DTO and call this region and I will also create a walk DTO sorry, the difficulty DTO so that I can also pass the difficulty information back. So right click on the folder, add a new class and I will call this the difficulty. Detox and it will have just two properties so I can copy the properties from the difficulty domain model. So copy these two and paste it back into the difficulty. DTO So once we have that, we also have to define the mappings. So in auto mapper we already have the mapping between region and region. DTO also walk and walk. DTO we want to create one more, which is for the difficulty and the difficulty DTO So save that change and close that we can now come back to the controller and inside the walk DTO we will add the remaining properties. So we have added the region, DTO, but we also want to show the difficulty information. So property of difficulty DTO this is difficulty and now if you want, because we have the information of the IDs already inside these two, we can now go on and remove the ID properties and this will be all the work information and then the region information and the difficulty information. So we have everything that we have in the database now reflecting back to the client as well. So let's try this out. Swagger is up and running and we will scroll down to the Walks endpoint and we will try the get all walks again. So try it out, hit the execute button and if I scroll down, we have the same success response back with an array of the walks. We only have one walk, but you can see we have the ID name, description, length, walk, image for this walk and this is all the walk information we need. But apart from that, we now also have the region information, which is the ID code name and the image of the region as well. And with that, we also have the difficulty information with the ID and the name. So we are sending all the information we need. Back to the client now using these navigation properties so you can see how easy it is to use navigation properties and entity framework code to get all the related information back from the client, from the database and send it to the client. Now, this is totally optional. If you want information to be passed through to the client, then you use navigation properties. If you don't want to send it, you can modify your DTO to just not send this. So this is totally customizable and you know, if the client needs this information, then you should totally send it back. So we are done with the get all method of walks. Now in the next lecture, we will work on getting a single walk back along with their related information.