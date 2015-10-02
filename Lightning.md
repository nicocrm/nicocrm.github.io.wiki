#Notes from Trailhead

Enable Lightning Experience: not in dev edition until Winter 16

Go to salesforce 1:   na11.salesforce.com/one/one.app

Components have a namespace, default namespace is "c", but organization can have a registered namespace.

* `implements="flexipage:availableForAllPageTypes"` makes it available in lightning apps
* `implements="force:appHostable"` makes it available as a lightning component tab (go to Create > Tabs > Lightning Component Tabs)

## CSS

There's a special "class" for CSS, that gets added to the component automatically.

So CSS will look like:

    .THIS { background-color: grey; }
    .THIS .red { color: red; }

Note it's possible to have more than 1 top level component and in that case they will all get the class.

##Attributes

    <aura:attribute name="sum" type="integer"/>

    {!v.sum}   <- databinding stuff

* They can't have Hyphens
* Can pass attributes when including a component inside of another component
* There is a `body` attribute that has the components defined within the body (i.e. all the top level components, either free markup, or tags, contained within *this particular instance* of the component).  Use `component.get('v.body')` to access it in JS.
* A "facet" is an attribute of type `Aura.Component[]`, like a sub template.
* this can be a 2-way binding (e.g. for an input control)

## Expressions

Expressions are like:

    {!stuff}

* They can have dynamic expressions like `{!v.location == 'active' ? 'selected' : ''}`.  This is not javascript - there is only a subset of operators available.
* Value providers: `v` (view) and `c` (controller)
* Inside of a component use `$A.get("... expression ...")`  for example:

    $A.get("$Locale.language");

