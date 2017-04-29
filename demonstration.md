## Steps to reproduce in the phase 2 demonstration

Each group will have 10 minutes for their demonstration.

1. Clone the group repo to a new folder.
1. Checkout the phase 2 tag (`0.2.*` tag).
1. Use gradle to clean and build the project.
1. Use gradle to clean and build the project again.
1. Run `OPTIONS` command directly from the console (not from inside the application nor from the IDE). Ensure the application ends after showing the available commands.
1. List courses directly from the console. Ensure the application ends after showing an empty list.
1. Start the application without any parameters and execute the following commands from inside the application.
1. Create two Teachers.
1. Create two courses LS and MPD.
1. List all courses in `text/plain`.
1. Add two classes to LS and one to MPD.
1. List all LS classes in `application/json`, with the output sent to a file. Show file contents (use a pretty formatter if possible). 
1. List all courses, for each one of the following formats:
    * `text/plain` - output directly to the console.
    * `text/html` - output to a file and viewed with a browser
    * `application/json` - output to a file.
1. Create the programme LEIC with 6 curricular semesters. 
1. Add LS course to LEIC programme as mandatory in the forth semester and MPD as optional on the sixth semester.
1. Try to add the PG course to the LEIC programme.
1. Try to add LS program as mandatory in the third semester.
1. List programmes in `application/json`
1. Show the detailed information about the LEIC programme in `application/json`
1. Create five students.
1. List all students in `application/json`.
1. Add those five students to LS.
1. List all students of LS ordered by increasing student number.
1. List all students using the `text/html` format and paging parameters top=3 and skip=1.
1. List all students using the `text/html` format using a page of length 2, going through all the pages.
1. Exit the application.