# Skinning
The look and feel for HTML pages is defined in CSS.
By allowing the user to pick a CSS-file from a list,
you enable him to choose different styles for the same
HTML page.

The same is possible with WPF: you assign
styles (similar to `class` in HTML) to your controls,
and in a separate XAML file you define what these styles
mean (similar to CSS files). By having multiple such
XAML files (e.g. light.xaml, dark.xaml) you
can offer multiple visual styles for your application.

This approach is very flexible:
you are not limited
to change some colors here and there, but
you can change the entire GUI, the behavior
of your controls, etc.
Technically, it is possible to go as
far as to implement several completely different views.


[Skinning Sample](https://bitbucket.org/fvogels/ucll-vgo-examples)
[Code Project Tutorial](https://www.codeproject.com/Articles/19782/Creating-a-Skinned-User-Interface-in-WPF)