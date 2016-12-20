###save
* Used to save entity in database
* Issue: If we use this without transaction & we have cascading between entities, then only primary key gets save unless we flush the session.
* save() method returns generated id immediately, this is possible because primary object is saved as soon as save method is invoked
* If there are other objects mapped to the primary object, they gets saved at the time of committing transaction or we flush the session.
* For the objects in persistent state, save updates the data through update query. This happens when tx.commit() is done. If there is no change is object, there won't be any query fired.
* save() load entity object to persistent context. If an update is done to the object, and call save after that. It will be changed in the database.

###persist
* Similar to save() & adds entity object to persistent context. So, any further changes will be tracked.
* Persist itself takes care of cascaded objects, since it happens within the transaction.
* Persist doesn't return anything, persist object is used to get generated identifier.

###saveOrUpdate
* This is used to insert or update queries based on data. 
* If the data is present in the database, update will be executed.
* We can use saveOrUpdate without transaction, but issue will mapped objects.
* adds entity objects to persistent context & track any further changes. 
* Any further changes can be persisted using persist.

###update
* Should be used only when you know that you are updating the entity information.
* Update doesn't return anything.

###Merge
* Used to update existing values.
* This method creates a copy from the passed entity object & return it.
* This means the returned object is different from passed object.
* Return object can be tracked for further changes but passed object cannot.
 
    `Employee emp = (Employee) session.load(Employee.class, 1L);`
    `emp.age = 66;`
    `Transaction tx = session.beginTransaction();`
    `Employee emp1 = session.merge(emp);`
    `emp1 is tracked for changes`
    `emp is not tracked for changes`
    `emp1.age = 100`
    `emp.age = 50`
    `tx.commit()`

 
  
