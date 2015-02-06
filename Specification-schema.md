Gui-tool uses MVC architectural pattern in creation of ExtJS application. The specification schema tries to be simple and closer to human language.

**Schema elements summary:**<br/>
- [Views](#views)
- [Models](#models)
- [Use cases](#use-cases)

###Main structure of specification files
A specification file should contain the following parts. **They are required!**
```yaml
extTheme: # extjs theme name

layout: # position of elements described row by row with their aliases
        # for example
    - "elementAtTopLeft|elementAtTopMiddle|elementAtTopRight"
    - "elementAtMiddleLeft|elementAtMiddle|elementAtMiddleRight"
    - "elementAtBottomLeft|elementAtBottomMiddle|elementAtBottomRight"

views: # view components
```

> <a href="#">Syntax and semantic of gui-tool schema</a>

<a href="views"></a>
###Views
The UI elements, that are visible for end-users, are views. They can contain tables, forms, dialogs. The example shows how you can describe a simple view component in specification file.
```yaml
-
        name: ExampleGrid
        alias: examplegrid
        layout: 
            title: Grid example
            type: grid
        dataContent:
            model: ExampleModel
```
<a href="models"></a>
###Models
ExtJS use models and stores for representing data. The example shows how you can describe a simple model and store component in specification file.
```yaml
-
        name: ExampleModel
        proxy: http://host:port/to/get/resources
        fields: [firstName, lastName]        
```

There is an alternative solution to use mock data without already existed servers. The proxy field can be given with `mock:number` value to use auto-generated mock data by gui-tool with number of records.
```yaml
-
        name: ExampleModel
        proxy: mock:10
        fields: [firstName, lastName]  
```
<a href="use-cases"></a>
###Use cases
In usual cases controllers manage functionalities of application that represent use cases. The example shows how you can describe a simple use case. For this use case you need to describe a view with a button `show`. This button will get an id `showBtn`, so you can it use in the controller functionalities.
```yaml
- 
        name: ExampleView
        alias: exampleview
        layout:
            title: Use case example
            type: form
        content:
            -
                name: ExampleField
                layout:
                    type: text
        buttons: [show]
```

Now you can use aliases and ids for creating use cases.

```yaml
-
        type: click
        on: exampleview.#showBtn
        do:
            -
                cmd: show
                msg: Welcome in gui-tool's world!
```