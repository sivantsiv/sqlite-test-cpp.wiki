Welcome to the sqlite-test-cpp wiki!

1)           What are the benefits of the design? 

-It is: simplicity, software reuse based on the open source libraries, faster time to market, efficiency, scalability, probably less buggy – compared to when you develop complex algorithms from the scratch.

2)           Is there improvements potential? 

-Yes, it is there – new API’s can be added to my class to reflect SQLite functionality, unit test coverage can be improved, file logging can be improved, etc.

3)           What assumptions did you make and what trade-offs did you consider? 

-I realistically considered SQLite library and STL containers, based on my previous experience. I went with SQLite solution because of the benefits mentioned in the Question 1;

4)           What is the complexity (Big-O notation) of the queries? 

-As I don't control the algorithms, there is no way to know directly. 
However, without indexes a SELECT should be O(n) (a table scan has to inspect every record which means it will scale with the size of the table).
With an index a SELECT is probably O(log(n)) (although it would depend on the algorithm used for indexing and the properties of the data itself if that holds true for any real table). 
To determine the results for any table or query it is needed to resort to profiling real world data to be sure.

5)           Which part of the solution took the most time (e.g. design, coding, documentation) and why?

-If we take: design, coding, testing and documentation. It took 10%-40%-40%-10%.
Probably the questions will be why the Design and Documentation took so little time/efforts:
Design – I was confident in SQLite, because I already used it and I knew it will deliver the results;
Documentation – with Doxygen it is very easy and doesn’t require extra time efforts. 
The rest of the time I have spent on coding and testing, because they were so crucial for this project.


