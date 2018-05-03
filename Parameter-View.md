# Parameter Bindings View
The control that shows the different parameters (such as world width and height, maximum velocity, etc.)
should not be hard coded. The view is not supposed to know about which parameters exist.
This actually makes the parameter bindings control much quicker to implement, as long
as you know how to implement it.

In order to create a dynamic parameter bindings control, the following issues arise:
* You need a way to get a list of parameters
* You need a way to create N controls for N parameters (e.g. one textblock+slider per `RangedDoubleParameter`)
* You need a way to determine which control to show for each parameter: a `RangedDoubleParameter` should be visualized as a slider, a string parameter as a textbox.
 
We discuss each in turn.

## Getting a list of parameters
A `Boid` has a `Bindings` property, which is in essence a mapping from parameters to values.
You can ask this `Bindings` data structure for a list of all parameters.

## Dynamically creating controls
The `ItemsControl` is a WPF control that dynamically creates controls for you.

Say you have a list of `Student`s, all of which have `Name` and `IsMale` properties.
You wish to visualize this list as a control consisting of a `TextBox`
and a `CheckBox` for the `Name` and `IsMale` respectively.

First, you need to tell the `ItemsControl` which list of objects you wish
to visualize. You do this by assigning the `Student` list to the
`ItemsControl`'s `ItemsSource` property.

Next, you want to define a template for each student.
In our example this could be a `StackPanel` containing
a `TextBox` and a `CheckBox`.

The `ItemsControl` will count the number of items in its `ItemsSource`.
For each item, it will instantiate the template. I.e. it will
create a `StackPanel` with accompanying `TextBox` and `CheckBox` for each `Student`
in the list.

Each instance of this template will be given a
`Student` object as `DataContext`. You can therefore
still rely on bindings within your template.
For example, the `TextBox`'s `Text` property
can be bound to `Name` and the `CheckBox`'s `IsChecked` to `IsMale`.

* [ItemsControl Sample](https://bitbucket.org/fvogels/ucll-vgo-examples)
* [Online Tutorial about ItemsControl](http://www.wpf-tutorial.com/list-controls/itemscontrol/)

## Picking the right control
The example above assumes the list is homogeneous, i.e. that it contains only
students. Say the list can also contain other objects, such as `Lecturer`s,
which are to be visualized differently.
The question now becomes, How can you tell the `ItemsControl` to use
some template A in case the item is a `Student`, and some
other template B if the item happens to be a `Lecturer`.

The solution is simple: you can define the different templates
in the `ItemsControl`'s `Resource` property. Each
template has a property `DataType` which represents
for which type of item it is intended.

```xml
<ItemsControl.Resources>
  <DataTemplate DataType="{x:Type local:Student}">
     ...
  <\DataTemplate>
  <DataTemplate DataType="{x:Type local:Lecturer}">
     ...
  <\DataTemplate>
</ItemsControl.Resources>
```

* [ItemsControl With Multiple DataTemplates Sample](https://bitbucket.org/fvogels/ucll-vgo-examples)
* [Example on stackoverflow](http://stackoverflow.com/a/34768912)


Of course, you should not let the `ItemsControl` operate directly on
model objects, but instead work with view models. I.e. you would
create a `StudentViewModel`, a `LecturerViewModel`, etc. and
associate the templates with these types.