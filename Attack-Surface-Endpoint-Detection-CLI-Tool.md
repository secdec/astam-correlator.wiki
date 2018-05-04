The [`threadfix-cli-endpoints`](https://github.com/secdec/astam-correlator/tree/master/threadfix-cli-endpoints) module is a command-line tool that takes in a folder location and outputs the set of endpoints detected within that codebase. [It uses the `threadfix-ham` module to generate these endpoints.](https://github.com/secdec/astam-correlator/blob/master/threadfix-cli-endpoints/src/com/denimgroup/threadfix/cli/endpoints/EndpointMain.java#L268)

The tool writes all output to the terminal. Capturing the output to a file can be done through piping as appropriate for your operating system.

## Usage

Once compiled to a JAR, run the program with:

    java -jar threadfix-cli-endpoints.jar <root-folder>

If successful, you should see various output regarding endpoints declared in the given code.

    > java -jar threadfix-cli-endpoints.jar "C:\.....\AltoroJ 3.1.1"
    Beginning endpoint detection for 'C:\.....\AltoroJ 3.1.1'
    Using framework=JSP
    Generated 47 distinct endpoints with 26 variants for a total of 73 endpoints
    [0] GET: /admin/admin.jsp (1 variants): PARAMETERS={}; FILE=/WebContent/admin/admin.jsp (lines '1'-'194')
    [1] -- POST: /admin/admin.jsp (0 variants): PARAMETERS={}; FILE=/WebContent/admin/admin.jsp (lines '1'-'194')
    [2] GET: /admin/feedbackReview.jsp (1 variants): PARAMETERS={}; FILE=/WebContent/admin/feedbackReview.jsp (lines '1'-'75')
    [3] -- POST: /admin/feedbackReview.jsp (0 variants): PARAMETERS={}; FILE=/WebContent/admin/feedbackReview.jsp (lines '1'-'75')
    
    ...
    
    -- DONE --
    Generated 73 total endpoints
    Generated 50 total parameters
    To enable logging include the -debug argument

The output includes various debug information at the end of a scan for validation. This typically looks like:

    Got an absolute file path when a relative path was expected instead, for: GET,/^(?P<i18>[\w\-_]+)/^admin/^mypageextension/$,{}
    Failed to validate serialization for at least one of these endpoints
    251 endpoints were missing code start line
    251 endpoints were missing code end line
    0 endpoints had the same code start and end line
    Generated 38 parameters
    - 38/38 have their data type
    - 0/38 have a list of accepted values
    - 0/38 have their parameter type
    --- UNKNOWN: 38

Endpoints without a line range will have their start and end lines set to `-1`. Parameters are associated with a name, data type, and parameter type, which are summarized at the end. The parameter types are:

- `UNKNOWN` - The parameter type could not be detected
- `QUERY_STRING` - A parameter stored in the URL of the request ie `/index.php?query=value`
- `FORM_DATA` - Any form-type data. Can also be used to store the body of a request
- `PARAMETRIC_ENDPOINT` - A parameter embedded in the URL, ie `/books/{bookId}/order`
- `SESSION` - A parameter stored as session data
- `COOKIE` - A parameter stored as a cookie
- `FILES` - A parameter for file uploads

## Options
    <folder-path>
Runs endpoint detection on code location in the given folder path. _(Required)_

***

    -framework=<framework>
Specifies the web framework used in the given code location. If undefined, the HAM module will attempt to detect the framework type automatically. Accepted values at time of writing are:
1. `JSP` (Java JSP and Servlets)
2. `DOT_NET_MVC` (ASP.NET MVC)
3. `DOT_NET_WEB_FORMS` (ASP.NET Web Forms)
4. `STRUTS`
5. `SPRING_MVC`
6. `RAILS` (Ruby on Rails)
7. `PYTHON` (Django)

***

    -debug
Enables `DEBUG` log messages.

***

    -simple
Disables diagnostic messages that are usually output by the tool.

***

    -path-list-file="/path/to/list.txt"
Runs endpoint detection on each code location specified in the given file list. An example can be found [here.](https://github.com/secdec/astam-correlator/blob/master/threadfix-cli-endpoints/sample-project-list.txt)

## Build Instructions
The module can be built with maven:

    mvn clean package -pl threadfix-cli-endpoints -am

You'll find the compiled JAR at `/threadfix-cli-endpoints/target/threadfix-cli-endpoints-*-jar-with-dependencies.jar`.

If using an IDE, the configuration should be imported from the POM file automatically depending on your environment. Create a compile target for the `threadfix-cli-endpoints` module as necessary and set it as a JAR application.