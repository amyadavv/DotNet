# Data Seeding

1. Make sure you have empty table before proceeding data seeding.  

2. Open DB context file (NZWalksDbContext.cs) in here we want to seed some data and that is performed in the on model creating method, which is an override method. So you can create the structure by writing 


```c#

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);
}

```

we have a model builder which we will use in our in the part of the data seeding process. 

3. We need to create a list of the domain model difficulty, which has two properties, ID and name.  So I will create a new list and then seed this list into the database.

4. So I cannot use Guid.NewGuid() because that will change the value every time I run entity framework core migrations.

5. So I will create three identifiers for the guid identifiers for difficulties. And you can do that using the C-sharp interactive window. If you don't know how to get to it, you can go through it from View -> other windows -> and you can open C-sharp interactive window and you can generate guids just like normally we do it using this window so you can type Guid.NewGuid(). It's a method and just press enter and this will generate a new guid for us. "Id = Guid.Parse("304c4e1d-a75e-4422-910f-2091970315e3"),"

6. Now the way to seed is really simple. "modelBuilder.Entity<Difficulty>().HasData(difficulties);" So the difficulties should be the list of the array. And this will basically seed difficulties to the database.

 So I can comment over here. Seed data for regions and in here I can start creating the list. So variable regions is equal to new list of domain model region, which is coming from the domain model folder. And inside that we can have a new region and we will add more as well. So new region. Let me close that using a semicolon. So the list is complete inside the new region. We want to give ID similar to how we did for difficulties. So we will use the C-sharp interactive window and we will use this ID from there. So let's say we use the grid.new grid and copy this new grid and say grid dot parse. And that's our unique identifier for the first region. Let's give a name to the region. Let's say this is Auckland. And then a code for the region as well. Let's say this is AKL and the region image URL and let's give that something as well so you can give any image URL for the time being later on. If you want to change that, you can change that using the database or over here as well so you can give any image you like over here. So let's say I provide an image over here and that's my Auckland region, so I'll go ahead and create other regions for for now. So I've gone through and added the regions over here and I will give the script to you in the notes attached to this lecture as well. So you don't have to write all this by yourself. You can just directly copy it from that notes and paste it over here. And basically now that we have a list of regions ready, we can use the same thing. We can use the model builder. Which is over here dot entity provide the type of entity. In this case it is the region domain model. And then we use the has data method and we provide the data for the regions as well from the list that we just created. And this will basically insert the regions data inside the regions table. So now that we have done the work inside the Dbcontext class, our data will not just magically appear in the database. We have to run entity framework, core migrations. So you remember the commands. We have to first create a migration and then update the database. So let's do that. I will open package manager console, which is again from Tools NuGet package manager, package manager console. After that, we will write the first command, which is add hyphen migration and after the space in double quotes, I can say the name of the migration because we are seeing some data. Let's say we can give it seating data for difficulties and regions. I know this is a big name. You can have a smaller name if you like. The command was giving me an error, but for no reason at all. So I restarted my machine and it all was working fine. So yeah, the same command add hyphen migration and seeding the data as the name. So we have got the file for the migration file for the data and it's just now time to run the second command that is update hyphen database and that will actually insert the records that we have over here inside the tables. So this will be done anytime soon. So this is running the script now and if I open the tables, we had this empty, but if I execute it now, we have the regions table, so we have the ID code name and region image URL as optional. So we have images for some and not for the others. And if I open the difficulties table as well, we should have three records in there hard, easy and medium. So we have done the data seeding for the difficulties and the regions. So now in the next few lectures we will work on the Xbox controller where we will be doing CRUD operations on Xbox and we will also be bringing details for difficulties and regions for that particular work.



 Final Code: 

 ```c#

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);

    // Seed data for difficulties 
    // Data as - Easy, Medium, Hard

    var difficulties = new List<Difficulty>()
    {
        new Difficulty()
        {
            Id = Guid.Parse("b8bc5e08-d71c-4f41-8f29-ba464130325f"),
            Name = "Easy"
        },
         new Difficulty()
        {
            Id = Guid.Parse("649dd209-0cb8-41b2-88d7-e460ffe31ce4"),
            Name = "Medium"
        },
          new Difficulty()
        {
            Id = Guid.Parse("56c0a89c-f72f-40f4-ba03-3325b6655ee0"),
            Name = "Hard"
        }
    };

    // Seed difficulties to the database 
    modelBuilder.Entity<Difficulty>().HasData(difficulties);
    // Seed data for regions 

    var regions = new List<Region>()
    {
        new Region()
        {
            Id = Guid.Parse("304c4e1d-a75e-4422-910f-2091970315e3"),
            Name = "Auckland",
            Code = "AKL",
            RegionImageUrl = "Auckland image"
        },
        new Region()
        {
            Id = Guid.Parse("8fba4bba-a1ba-4c7e-b55d-d1c4134ae8aa"),
            Name = "Northland",
            Code = "NTL",
            RegionImageUrl = "Northland Image"
        },
        new Region()
        {
            Id = Guid.Parse("3dd7a27d-f057-4bfa-b70b-c0a6b139ed9d"),
            Name = "Bay Of Plenty",
            Code = "BOP",
            RegionImageUrl = null
        },
        new Region()
        {
            Id = Guid.Parse("fafacfe7-61e2-42a8-93f2-79283f27495e"),
            Name = "Wellington",
            Code = "WGN",
            RegionImageUrl = "Wellington image"
        },
        new Region()
        {
            Id = Guid.Parse("df65e660-314c-4c96-8899-a8650fc2e705"),
            Name = "Nelson",
            Code = "NSN",
            RegionImageUrl = "Nelson image"
        },
        new Region()
        {
            Id = Guid.Parse("30ee17fe-e5c0-4804-855e-0cb749d1c09c"),
            Name = "Southland",
            Code = "STL",
            RegionImageUrl = "Southland image"
        },

    };

    modelBuilder.Entity<Region>().HasData(regions);
}

 ```