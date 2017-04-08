In GrapesJS, Traits could define different parameters and behaviors of a single component. The user generally will see traits as *Settings* of each component. A common use of traits is to customize element attributes, like, for example, the `placeholder` or `required` attribute for inputs and for this case the editor comes already with some built-in, easy configurable, types. A component could have different traits and each of them has a direct access to it, so it means you can create your trait with its own logic, like for example, generating options for the select input.

## Default Trait types

Using the built-in configurations you can easily create traits which change common element behaviors
...
* text
* checkbox
* select

The default trait's behavior is to change attributes of the model but you can choose if to change the model property instead, in this way your changes could be listened, like for example, by the view of component itself.

## Define new Trait type
...
