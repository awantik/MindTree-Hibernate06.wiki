###session.load(Student.class,1L)
1. This always return a proxy object.
2. Proxy Object - hibernate will always prepare some fake object with a id (1L) in memory without hitting db.
3. It won't populate other member information like name & salary.
4. The other information will be populated only when we try to retrieve the other properties.
5. If row is null, it returns ObjectNotFoundException

###session.get(Student.class,1L)
1. It hits database immediately & returns the original object.
2. If row is null, it returns null 

###Performance
1. Load will do little better but if object is not found, it throws exception.

###When to use
Use get to check if entity is existing in db & load only when you are sure that entity is existing & entity non-existing is not an option.