### Design patterns used
•	Template 

•	Strategy



### Conformance to SOLID

S - Single-responsiblity principle -> Each class has the single responsibility to suggest a course list for a particular degree.\

O - Open-closed principle -> classes can be easily extended

L - Liskov substitution principle -> Because the template pattern was used, the Liskov pattern may have been violated because the superclass object is not as easily replaceable with the subclass objects due to the way methods are used by the subclasses to recommend a course. 
ex. If a new object was created:
DcitDegree dcitDegree = new DcitDegree();
and this method is called right after:
dcitDegreee.recommendCourses(semester,status,gpa,s1CourseList,s2CourseList) 
there will be no list to print because the loadSem1CourseList() loadSem2CourseList() methods are abstract and are implemented differently in each subclass.

I - Interface segregation principle -> All methods inherited by classes were used.

D - Dependency Inversion Principle -> Because the template pattern was used, the lower level classes which are the Computer Science and Information Technology degrees depend on an abstract class which is the DcitDegree class. 





### Class Diagram

![alt text](https://github.com/leahjoseph21/OOP-II-Group-Project/blob/master/ClassDiagram1.png "Class Diagram")

https://github.com/leahjoseph21/OOP-II-Group-Project/blob/master/ClassDiagram1.png

 





