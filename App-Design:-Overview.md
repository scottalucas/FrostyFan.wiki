Written in Swift, the app organizes data and views with a simple hierarchy. One "house" contains available fans, and multiple fans can be accessed in the context of the house. The house and fan constructs are built on an MVVM architecture. Other elements, like the timer and alerts management screens, segment responsibilities with MVVM (although the file structure isn't as strictly organized).

Interactions with the fan are asynchronous and idiosyncratic, so I've used Combine and some elements of the new async framework to cope with those challenges.

There are three custom controls that I needed because the standard controls available didn't support what I needed:
* Segmented controller
    * Adds an indicator for current fan speed that can be programmatically adjusted to point to the reported fan speed (this is a white triangle in the app)
    * User-selected indicator (this is a rounded-rectangle cutout around the number)
    * Customizable segment labels, which include an "Off" and "Max" label for clarity
    * The control is highly customizable, although this app only uses one look