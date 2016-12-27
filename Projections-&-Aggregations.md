##Introduction
* The Criteria API provide the Projection class.
* This Projection class can be used to get average, max,min of the property values.
* Project class also provides several static methods similar to Restrictions.

`        Criteria cr = session.createCriteria(Employee.class);`
    	`cr.setProjection(Projections.rowCount());`
        `List rowCount = cr.list();`
	`System.out.println(rowCount.get(0));`
