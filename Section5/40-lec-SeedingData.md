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

5. So I will create three identifiers for the guid identifiers for difficulties. And you can do that using the C-sharp interactive window. If you don't know how to get to it, you can go through it from View -> other windows -> and you can open C-sharp interactive window and you can generate guids just like normally we do it using this window so you can type Guid.NewGuid(). It's a method and just press enter and this will generate a new guid for us.














 So first of all, let's create a new list of domain model difficulty. So variable difficulties is equal to new list of the difficulty domain model and make sure it's coming from the domain model folder over here. And after that, we will add the difficulties here. So a new difficulty. It needs two properties and ID. Which is a grid and a name property as well, which is a string. And because we need three of them. So I'll just copy the structure two more times. So these are the three difficulties that we need. But we need to populate them with the, uh, with their values.  
 
 
 
  Now I can just write grid dot parse and in strings I can give the grid here. And let's say this grid is for the easy difficulty. Then I would need another grid. So let's generate another grid using the C-sharp interactive window and copy that. And let's write again grid dot parse and give the grid to that. And the name of this difficulty would be medium. And finally, we need one more. So let's use grid.new again and copy the last grid, paste it over here inside grid dot parse like that. And finally, this is the hard difficulty level. Let's close the list by a semicolon and we have a list of difficulties now. Now the way to seed is really simple. We will use the model model builder object dot entity, and we define the type of entity that we want to seed, which is the difficulty in our case. So difficulty domain model or entity. And in brackets you can, if you use the second thing we can use the has data method and provide the data for the difficulties, which is a list or an array. And you can just paste the list over here inside the has data method. And this will basically seed difficulties to the database. So you can see how easy it is to seed some data into the database using entity framework core. We first just define the data and that could be anything you want. It could be just one difficulty. In our case, it was three difficulties in that table. And once you have defined this data, you just pass it to the hash data method and you also say which entity this belongs to and the model builder will just handle the rest for us. So we have defined the difficulty seed. Now it's time to add the region data as well. So I can comment over here. Seed data for regions and in here I can start creating the list. So variable regions is equal to new list of domain model region, which is coming from the domain model folder. And inside that we can have a new region and we will add more as well. So new region. Let me close that using a semicolon. So the list is complete inside the new region. We want to give ID similar to how we did for difficulties. So we will use the C-sharp interactive window and we will use this ID from there. So let's say we use the grid.new grid and copy this new grid and say grid dot parse. And that's our unique identifier for the first region. Let's give a name to the region. Let's say this is Auckland. And then a code for the region as well. Let's say this is AKL and the region image URL and let's give that something as well so you can give any image URL for the time being later on. If you want to change that, you can change that using the database or over here as well so you can give any image you like over here. So let's say I provide an image over here and that's my Auckland region, so I'll go ahead and create other regions for for now. So I've gone through and added the regions over here and I will give the script to you in the notes attached to this lecture as well. So you don't have to write all this by yourself. You can just directly copy it from that notes and paste it over here. And basically now that we have a list of regions ready, we can use the same thing. We can use the model builder. Which is over here dot entity provide the type of entity. In this case it is the region domain model. And then we use the has data method and we provide the data for the regions as well from the list that we just created. And this will basically insert the regions data inside the regions table. So now that we have done the work inside the Dbcontext class, our data will not just magically appear in the database. We have to run entity framework, core migrations. So you remember the commands. We have to first create a migration and then update the database. So let's do that. I will open package manager console, which is again from Tools NuGet package manager, package manager console. After that, we will write the first command, which is add hyphen migration and after the space in double quotes, I can say the name of the migration because we are seeing some data. Let's say we can give it seating data for difficulties and regions. I know this is a big name. You can have a smaller name if you like. The command was giving me an error, but for no reason at all. So I restarted my machine and it all was working fine. So yeah, the same command add hyphen migration and seeding the data as the name. So we have got the file for the migration file for the data and it's just now time to run the second command that is update hyphen database and that will actually insert the records that we have over here inside the tables. So this will be done anytime soon. So this is running the script now and if I open the tables, we had this empty, but if I execute it now, we have the regions table, so we have the ID code name and region image URL as optional. So we have images for some and not for the others. And if I open the difficulties table as well, we should have three records in there hard, easy and medium. So we have done the data seeding for the difficulties and the regions. So now in the next few lectures we will work on the Xbox controller where we will be doing CRUD operations on Xbox and we will also be bringing details for difficulties and regions for that particular work.