###Introduction
* Powerful feature to hook or intercept different kind of Hibernate events.
* Events like CURD.

###Steps
* Extend EmptyInterceptor class & override all the methods of interest. 
* Create Interceptor class object.
* Set Interceptor in configuration object

`    Configuration configuration = new Configuration();`
    `MyInterceptor icptor = new MyInterceptor();		`
    `configuration.setInterceptor(icptor);`
    `configuration.configure();`

