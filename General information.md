ClickDigital provides an interface to manage, control and operate with different IoT-platforms via a single visual dashboard. It eases the struggle of managing hardware connection, security and authentication, the collection, visualization, analysis and controlling of data or devices by providing a unique visual interface to operate with different IoT-platforms.


# Architecture 
ClickDigital consist in general out of two components: frontend and backend. Both are communicating through a RESTful API and WebSocket-protocol. Only the frontend sends requests to the backend not reverse.
## **Frontend**
The frontend is written in Typescript and separated in three layers. The UI Layer, the logic layer and the interface layer. The UI layer is built with PrimeNg Framework, the logic layer is driven by Angular. All actions taken by the user are received at the UI layer and processed by the logic layer, in case information are needed or need to be stored in database the interface layer represents the bridge between frontend and backend. HTTP requests will be sent here and responses are forwarded.
## **Backend**
The backend receives request through its RESTful API. This will call a specific function in the core translation layer. The core translation layer consists out of different managers where each has a specific functionality to handle. In general, each manager translates IoT-platform specific code into a common JSON representation. 
#### Device Manager
It handles all actions around managing or controlling devices and its entities. By entities, we are describing for example the switch of a device or its specific temperature sensor. 
#### Platform Manager
The connection of provided platforms are handled in this manager. Adding, removing or editing of connection information are processed here. Also in case of authorizing on a platform, it will be done here.
#### Rule Manager
The rule manager transfers information around building, modifying and executing rules and logic. Currently the rules are only working on one platform itself, they can not be combined. That means you can not trigger a rule out of an event that happend on an other platform.
#### Visual Manager
The visualization manager delivers data for sensors of devices. It either provides real time or historic data. 
#### User Manager
The user manager provides method to manage users in ClickDigital or to authenticate a user on a foreign platform.
The core translation manager requests needed data through the respective IoT-platform interface.

# Core Functionalities 
A user can have multiple projects. These consist of dashboards. Each dashboard can have one to multiple sheets. One sheet holds widgets, which can be resized, dragged & dropped. There are different types of widgets to control, visualize and append rules on devices and its entities. 
### Control Widgets
* Manage: Add Device, Delete Device
* State: This is a widget controlling an entity with more than two possible states, e.g. color of a light bulb.
* Slider: This is a widget controlling the valuable entity, e.g. the brightness of a light bulb.
* Toggle: This is a widget controlling an entity with exactly two states, e.g. the switch of a light bulb.
### Visualization Widgets
* Bar chart: Bar charts are used to draw historical data
* Line chart: Line charts can either draw historical or real-time data. It is possible to draw multiple graphs in one widget.
* Value display: This widget displays the value of an entity, for example the temperature value of a sensor.
* Doughnut chart: By default it shows the number of online and offline devices. It can be configured to show the relation between values.
* Polar area chart: shows a graph with multiple variables, spinning a net
### Rule Widgets
* Manage Rules: Create Rule, Edit Rule, De/Activate Rule
* Logging: Display rule activities.
### Anomaly Manger
* HTM anomaly detection algorithm is used on the real-time input data
* The output of the HTM algorithm is a score between 0 and 1. 
** score <= 0.84 : normal value
** score > 0.84 : at risk to become an anomaly
** score > 0.89 : anomaly