Gui-tool uses MVC architectural pattern in creation of ExtJS application. The specification schema tries to be simple and closer to human language.

**Schema elements:**<br/>
[Views](#views)<br/>
[Models](#models)<br/>
[Use cases](#use-cases)


<a href="views"></a>
###Views
The UI elements, that are visible for end-users, are views. They can contain tables, forms, dialogs. The example shows how you can describe a simple view component in specification file.
```yaml
-
        name: ExampleView
        alias: personlist
        design: 
            title: EView
            type: grid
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

<a href="use-cases"></a>
###Use cases
In usual cases controllers manage functionalities of application that represent use cases.