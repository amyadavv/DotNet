1. public string? RegionImageUrl { get; set; }, By adding '?' we can add null values in the RegionImageUrl
2. Navigation properties tells entity framework core that a walk will have a difficulty and region, and above have DifficultyId and RegionId for it. So when we run entity framework code migrations, entity framework core is smart enough to give all those relationships that we want and create the database and tables as per the relationships that we defining now. 

```c#
   public class Walk
    {
        public Guid Id { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public double LengthInKm { get; set; }
        public string? WalkImageUrl { get; set; }
        public Guid DifficultyId { get; set; }
        public Guid RegionId { get; set; }
   
        // Navigation properties
        public Difficulty Difficulty { get; set; }
        public Region Region { get; set; }
        
    }

```

3. ? is used to set that a property can have NULL values. Eg:  public string? RegionImageUrl { get; set; }

4. NuGet packages for Entity Framework. Install entity framework to connect to a SQL server DB. 
5. Need to install two packages one is 
- Microsoft.EntityFrameworkCore.SqlServer 
- Microsoft.EntityFrameworkCore.Tools ( used to run migrations which will used to create a DB )

