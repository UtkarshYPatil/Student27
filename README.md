# Student 27 - FSD-II Practical Exam

## Program 1 (E05): Servlet Life Cycle and Request Parameter Demonstration

Folder: `Student27_P1`

Create a servlet that demonstrates init(), service() and destroy() through clear log messages. Provide an HTML form that submits a student's name, roll number and course using GET. Read the submitted values with getParameter() and display them in an HTML response. Explain when the container invokes each life-cycle method and how request parameters are received.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H01): Menu-Driven Student CRUD Application Using JDBC

Folder: `Student27_P2`

Develop a menu-driven Java application to manage Student records in MySQL. Provide options to add, view all, search by ID or roll number, update course/city and delete a student. Use PreparedStatement for all parameterised SQL operations and ResultSet for retrieval. Validate input, handle duplicate roll numbers and missing records, and separate database connection logic from the menu/presentation code.

Console app: open the folder in IntelliJ as a Maven project and run the class that has `main()`.

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.
