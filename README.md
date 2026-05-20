# holbertonschool-web_react

- **[0. Creating an interface for a student](./TypeScript/task_0/js/main.ts)**

  - Write an interface named Student that accepts the following elements: firstName, lastName, age, location
  - Create 2 students variables and store them into an array named studentsList
  - Using Vanilla Javascript, render a table and for each elements in the array, append a new row to the table
  - Each row should contain the first name of the student and the location

- **[1. Let's build a Teacher interface](./TypeScript/task_1/js/main.ts)**

  - Write an interface named Teacher that accepts the following elements: firstName, lastName, fullTimeEmployee, yearsOfExperience, location
  - Add the possibility to add any attribute to the Teacher object like contract(boolean) without specifying the name of the attribute

- **[2. Extending the Teacher class](./TypeScript/task_1/js/main.ts)**

  - Write an interface named Directors that extends Teacher. It requires an attribute named numberOfReports(number)

- **[3. Printing teachers](./TypeScript/task_1/js/main.ts)**

  - Write a function printTeacher that returns the first letter of the firstName and the full lastName
  - Write an interface for the function named printTeacherFunction.

- **[4. Writing a class](./TypeScript/task_1/js/main.ts)**

  - Write a Class named StudentClass with methods workOnHomework and displayName
  - The constructor of the class should be described through an Interface
  - The class should be described through an Interface

- **[5. Advanced types Part 1](./TypeScript/task_2/js/main.ts)**

  - Create DirectorInterface and TeacherInterface interfaces
  - Create classes Director and Teacher that implement their respective interfaces
  - Create a function createEmployee that returns either a Director or a Teacher instance

- **[6. Creating functions specific to employees](./TypeScript/task_2/js/main.ts)**

  - Write a function isDirector as a type predicate
  - Write a function executeWork that calls workDirectorTasks or workTeacherTasks based on the employee type

- **[7. String literal types](./TypeScript/task_2/js/main.ts)**

  - Write a String literal type named Subjects allowing a variable to have the value Math or History only
  - Write a function named teachClass that returns a string based on the given subject

- **[8. Ambient Namespaces](./TypeScript/task_3/js/main.ts)**

  - Create a type RowID and an interface RowElement
  - Write an ambient file named crud.d.ts containing the type declarations for each crud function
  - Include the dependencies from crud.d.ts in main.ts and test the crud operations

- **[9. Namespace & Declaration merging](./TypeScript/task_4/js/subjects/Teacher.ts)**

  - Create a namespace Subjects with a Teacher interface and Subject class
  - Use declaration merging to extend the Teacher interface in Cpp.ts, React.ts, and Java.ts
  - Create classes Cpp, React, and Java that extend Subject and implement getRequirements and getAvailableTeacher methods

- **[10. Brand convention & Nominal typing](./TypeScript/task_5/js/main.ts)**

  - Create interfaces MajorCredits and MinorCredits with a brand property
  - Create functions sumMajorCredits and sumMinorCredits that return the respective branded types
