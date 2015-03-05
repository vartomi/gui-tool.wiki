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

<a name="generate"></a>
<h5>$ gui-tool generate</h5>
> Generate ExtJS and Siesta sources based on specification file.

<h6> Options, flags:</h6>
- `--force` or `-f` - optional flag to allow overwriting of existing ExtJS sources (e.g. `app` directory)
<pre>$ gui-tool generate <b>-f</b></pre>
- `--compile` or `-c` - optional flag to build ExtJS application with Sencha Cmd
<pre>$ gui-tool generate <b>-c</b></pre>