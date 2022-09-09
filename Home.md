# Operational Overview

The Frosty Fan app controls fans from [Airscape](https://airscapefans.com) that support the company's API. Supported models include:
* 3.5e
* 4.4e
* 5.0e
* 2.5e
* 3200
* 3400
* 4300
* 5300

Newer fans no longer support this API, so the app is limited to the fans shown in this list.

Physical controllers for this generation of Airscape fans are somewhat crude. They feature "faster" and "slower" buttons to control fan speeds (some fans support as many as 10 speed levels), a single button that adds an hour to a fan timer, and an off button.

The fan API provided by the manufacturer mimics the physical control interface, with commands for "faster," "slower," "add hour to timer," and "off". As a user interface these four commands leave much to be desired. Frosty Fan is an alternative interface that provides a user-friendly set of capabilities:
* One-touch speed control. Users select a target speed and the app interacts with the fan to set the speed.
* One-touch timer control. Users select the desired time for the fan timer and the app interacts with the fan to set the timer.
* Alerts for fan faults (the fan supports two interlocks, commonly used to detect insufficient airflow or integrated with fire alarm systems).
* Alerts for extreme outside temperatures that may preclude fan use.

Other capabilities, such as support for multi-fan households, user-friendly fan naming, and fan operational feedback enhance the user's experience when operating the fan.

![IMG_1070](https://user-images.githubusercontent.com/9869569/189408209-8707eb26-3927-4138-a409-934e0ba99a3a.PNG)
