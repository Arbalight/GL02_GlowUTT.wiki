# Source code organization

The program consists of several files and directories:
- `main.js`,  containing the commands for the program running via caporal
- `CruParser.js`, the parser that extracts data from `.cru` files
- `course.js` and `session.js`, inside the `model` directory, which contain the respective classes
- `cru_tools.js`, contained in the `core` directory, which defines the functions used in the `main.js` file
- `parser_spec.js`, contained in the `spec` directory, which defines the unit tests

## Dependencies

The project calls on several libraries and frameworks: 
- FileSystem `fs`: reading and writing files
- Path `path` : working with the project's path
- OS `os` : get the path of the computer's `home` directory
- ical `ical` : creations of the ical object and `.ical` files
- [Caporal](https://caporal.io/guide/) for creating command-line applications
- [Jasmine](https://jasmine.github.io/setup/nodejs.html) for unit tests

# Near future evolution direction