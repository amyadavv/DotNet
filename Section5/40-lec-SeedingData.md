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