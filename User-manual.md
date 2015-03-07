This page contains the available commands and option flags of gui-tool.

###gui-tool
- [init](#init)
- [generate](#generate)
- run
- test

-------------

<a name="init"></a>
<h5>$ gui-tool init</h5>
> Initialize a new gui-tool project from scratch.

<h6> Options, flags:</h6>
- `[name]` - optional argument for init command
<pre>$ gui-tool init <b>projectname</b></pre>
- `--reset` or `-r` - optional flag to re-initialize the project from zero, it will remove the existing project directory
<pre>$ gui-tool init <b>-r</b></pre>
- `--extversion` or `-x` - optional flag to set the version of ExtJS, it will be used for the generation of the application (4.2.1 or 5.1.0)
<pre>$ gui-tool init <b>-x 5</b></pre>
- `--extjs` or `-e` - optional flag to set path of existing ExtJS SDK, gui-tool will skip the download phase of ExtJS and will generate the project with the given ExtJS
<pre>$ gui-tool init <b>-e /path/to/extjs</b></pre>
- `--siesta` or `-s` - optional flag to set path of existing Siesta source, gui-tool will skip the download phase of Siesta and will generate the project with the given Siesta version
<pre>$ gui-tool init <b>-s /path/to/siesta</b></pre>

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