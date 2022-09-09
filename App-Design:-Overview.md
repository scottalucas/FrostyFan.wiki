Written in Swift, the app organizes data and views with a simple hierarchy. One "house" contains available fans, and multiple fans can be accessed in the context of the house. The house and fan constructs are built on an MVVM architecture. Other elements, like the timer and alerts management screens, segment responsibilities with MVVM (although the file structure isn't as strictly organized).

Interactions with the fan are asynchronous and idiosyncratic, so I've used Combine and some elements of the new async framework to cope with those challenges.

There are three custom 