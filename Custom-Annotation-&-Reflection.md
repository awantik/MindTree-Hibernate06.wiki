##Annotations
Application programmer uses annotations provided by drivers based on their meaning & driver programmers define annotation to manage the behavior of the application. 

##Types of Annotations
* Marker Annotation - No arguments in annotation
* Single-Value Annotation - Accepts Single arguments
* Multi-Value Annotation - Accepts multiple values as arguments

##Create a Basic Annotation
* Annotations are created by using @ sign, followed by the keyword interface, and followed by annotation name.
  `@interface MyAnnotation{ ...}`
* Members can be declared but looks like methods. We should not provide implementation for these members.
 
/*
 * @interface Bean{
 * Sting name();
 * }
 */

/* @Bean(name="abc") */

* All annotations extends java.lang.annotation.Annotation interface. 
* Use 'default' to assign default value to member

##Retention Policy
* Determines where Annotation will be discarded
  1. SOURCE - Discarded during compile time
  2. CLASS - Discarded during runtime
  3. RUNTIME - All annotations will be available to you in run-time for JVM

##Important Functions
###getAnnotations(AnnotationName.class)
Checks if the class/function have the annotation 'AnnotationName', if present returns an annotation object.
Use it on class to get class annotation & on method to get method annotation. Can work on .class & .getMethod

###getMethod("methodname")
Checks whether method is present in class & returns method object if it is.  
 
