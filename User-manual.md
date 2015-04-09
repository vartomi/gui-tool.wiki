This page contains the available commands and option flags of gui-tool.

###gui-tool
- [init](#init)
- [generate](#generate)
- [run](#run)
- [test](#test)

-------------

<a name="init"></a>
<h5>$ gui-tool init</h5>
> Initialize a new gui-tool project from scratch.

<h6> Options, flags:</h6>
- `<name>` - required argument for init command, it will be the name of the ExtJS application
<pre>$ gui-tool init <b>appname</b></pre>
- `[dir]` - optional argument for init command, if it is set, then the gui-tool project will be initialized in a new directory with given name
<pre>$ gui-tool init appname <b>projectname</b></pre>
- `--reset` or `-r` - optional flag to re-initialize the project from zero, it will remove the existing project directory
<pre>$ gui-tool init appname <b>-r</b></pre>
- `--extversion` or `-x` - optional flag to set the version of ExtJS, it will be used for the generation of the application (4.2.1 or 5.1.0)
<pre>$ gui-tool init appname <b>-x 5</b></pre>
- `--extjs` or `-e` - optional flag to set path of existing ExtJS SDK, gui-tool will skip the download phase of ExtJS and will generate the project with the given ExtJS
<pre>$ gui-tool init appname <b>-e /path/to/extjs</b></pre>
- `--siesta` or `-s` - optional flag to set path of existing Siesta source, gui-tool will skip the download phase of Siesta and will generate the project with the given Siesta version
<pre>$ gui-tool init appname <b>-s /path/to/siesta</b></pre>

<a name="generate"></a>
<h5>$ gui-tool generate</h5>
> Generate ExtJS and Siesta sources based on specification file.

<h6> Options, flags:</h6>
- `--force` or `-f` - optional flag to allow overwriting of existing ExtJS sources (e.g. `app` directory)
<pre>$ gui-tool generate <b>-f</b></pre>
- `--compile` or `-c` - optional flag to build ExtJS application with Sencha Cmd
<pre>$ gui-tool generate <b>-c</b></pre>
- `--spec` or `-s` - optional flag to set name of the specification file that should be used for generation, gui-tool will look up in the specification folder
<pre>$ gui-tool generate <b>-s gui.yml</b></pre>

<a name="run"></a>
<h5>$ gui-tool run</h5>
> Run the application web server and open it in browser.

<h6> Options, flags:</h6>
- `--watch` or `-w` - optional flag to watch the last used specification file, and when it's changed, the application will be regenerated and browser will refresh the application
<pre>$ gui-tool run <b>-w</b></pre>
- `--quiet` or `-q` - optional flag to avoid opening browser
<pre>$ gui-tool run <b>-q</b></pre>
- `--prod` or `-p` - optional flag to start the production server with built ExtJS application
<pre>$ gui-tool run <b>-p</b></pre>

<a name="test"></a>
<h5>$ gui-tool test</h5>
> Test the created prototype application in different ways:
  - You can open the Siesta test page of the application or run the tests in console with help of phantomJS
  - You can create screenshots about the application in Chrome, Firefox, Internet Explorer with 1024x768, 1366x768, 1920x1080 resolutions

<h6> Options, flags:</h6>
- `<command>` - required argument for test command, it can be `run` or `screen`
    - `run` - Open the test page in the browser and/or run the tests in console
      <pre>$ gui-tool test <b>run</b></pre>
    - `--run` or `-r` - optional flag to run the Siesta tests in console with help of phantomJS (Siesta Standard version is required)
      <pre>$ gui-tool test <b>run -r</b></pre>
    - `screen` - Create screenshots about the application into `screenshots` folder
      <pre>$ gui-tool test <b>screen</b></pre>