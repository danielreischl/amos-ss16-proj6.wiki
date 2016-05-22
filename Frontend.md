## 1. Filestructure

### Client 
All client related files can be found inside this folder. The sturcture inside this folder is further seperated into:
#### ----- Assets
Inside this folder are all CSS files, changing the style of the html elements. 
#### ----- Sections
The sections folder included all html fragments, which are inserted into the main index.html file to enable a "one page feeling"
#### ----- app.js
main Angular JS module, which lists also needed dependencies for the client web application
#### ----- app.routes.js
This file is responsible routing the user to the different html fragments.
#### ----- app.service.js
This file is responsible for offering access to fucntions, which are used by multiple controllers.
#### ----- index.html
The main page, where every user will start from. It is also the foundation of the website layout
#### ----- main.ctrl.js
This file consists of all controllers, necessary for the front end.


## 2. Views
### 1. Front Page

- The Main page consists of 2 Button, where the user can select either if he wants to see the carrier data in the form of circles or in a bar chart.

- The User can also open a side Navigation through a button click on the "open navigation" Button. There he is able to jumpt to the settings menue (not implemented yet) and a documentation page (not implemented yet) 


### 2. Circle Carrier View

- In this view, the user can see all carriers that are used in the demonstrator on one page. All circles are showing the number of the carrier and a percentage based on a internal calculatio. Depending on the result, the color changes to either red, yellow or green. Red indicated that the carrier is using too much energy, yellow means it is average and green means that the carrier has an optimal average energy consumption.

- In this view, the user has furthermore the option to click on or hover over a circle, which triggers a pop up. The pop up has 2 options. One option lets the user collect the selected carrier into a comparison sidebar, the other options leads to a drill down of the selected carrier. 

- The comparison sidebar can be opened through a button click on "Open Comaprison Sidebar". Inside the sidebar are all the carriers, the user has selected. Now the user can press on the button "compare" to compare every selected carrier in a graph.

### 3. Bar Carrier View
### 4. Carrier Comparison View
- This chart displays all carriers, previously selected for comparison in the circle carrier view or bar carrier view. The user sees now all carriers' energy consumption over time in a line chart. This data is by deafult from the latest iteration.
- The user has furtheremore the option to add new carriers for comparison, by using the checkbixes and the button "refresh" 
### 5. Drill Down View
 
