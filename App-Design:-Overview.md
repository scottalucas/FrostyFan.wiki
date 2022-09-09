Written in Swift, the app organizes data and views with a simple hierarchy. One "house" contains available fans, and multiple fans can be accessed in the context of the house. The house and fan constructs are built on an MVVM architecture. Other elements, like the timer and alerts management screens, segment responsibilities with MVVM (although the file structure isn't as strictly organized).

Interactions with the fan are asynchronous and idiosyncratic, so I've used Combine and some elements of the new async framework to cope with those challenges.

There are three custom controls that I needed because the standard controls available didn't support what I needed:
* Segmented controller
    * Supports two indicators. One indicator represents the user's speed selection. The second indicator represents the actual speed of the fan. There is a significant delay between when a user selects a new speed and when the fan spins up to that speed.
    * Customizable segment labels, which include an "Off" and "Max" label for clarity
    * The control is highly customizable, although this app only uses one look
* Two-handled slider
    * Creates a slider that can capture a high/low value from the user
    * Used in the app to capture the high/low temperatures for the outdoor temperature alert
    * This control is also highly customizable, although the fan app uses a single consistent look.
* Pulldown refresh
    * Apple's refresh control appears to only work with List or List-like views.
    * Functionality is identical to Apple's native pulldown control, except instead of re-querying a list data source, the control kicks off a network scan.
    * Designed to take an action of some kind that executes when the pulldown is activated. In this case, that action is a network scan.

The app also features a unique inertial rotator that animates a view as follows:
* Rotational speed (rpm) adjustable on the fly
    * Inertial transition between values
    * Smooth speed changes without abrupt changes to angular position
* End-of-animation "wobble" to simulate the action of an electric motor
* Interface with a simple binding variable for rpm