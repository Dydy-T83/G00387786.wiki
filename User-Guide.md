# **Welcome to the G00387786 User Guide !**

**Advices :**

**You should to do ctrl+c during the command "nmp install" if the installation is too long or block, the installation will resume correctly after that.**
**You should also open the application on port 8200 with android view to have a better presentation.**


***

My mobile application deals with the theme of Marvels movies. The home page consists of 4 pages and 3 different plugins. 
***
The 4 buttons direct you to 4 different pages :

- **"marvels movies"** is a page where there are all the marvels movies (of the 3 phases), with sadate of exit, its poster, its synopsis and its trailer. At the top of the page is a counter where you can put the number of marvel movies you have seen and when you press the calculated button and then appears below the counter, the number of movies you have left at see. (You must put a number between 0 and 23 which is the total number of films). Here I used also a service. 

- **"Marvel characters"** is a page where there is a presentation of the first Avangers with for each a photo, a short summary and a video his story. Here I used the String Interpolation (Data Binding) for each movies with their titles and contents.

- **"avengers movies"** is a page where I used JSON data from an external URL of the omdbapi site. These data relate only to films having in their names "avengers". JSON data may take a while to arrive depending on the connection. Here I used a service.

- **"Favorite Character"** is a page where we choose our favorite character among the first avengers thanks to radio buttons. After checking your favorite character you press the button to save and you are returned to the home page where you will see below the phrase "Your favorite character is:" your character. Here I used Data Persistence.

Whether on the home page or on each of the pages (except the "Favorite Character" page) you can **navigate** between the pages using the buttons at the top of each page. You can also return to the home page using to the arrows at the top left of the application (found on the 4 pages).

***
There are also 4 buttons for 3 plugins :

- The **"My PDF"** button opens a local pdf. Unfortunately it only works on mobile and not on browser. I used different plugins to do this: File, Document Viewer and File Opener.

- The **"Location"** button lets us know our location when we click on it. It is one of the only browser plugins that I have managed to operate on the browser despite numerous attempts with other browser plugins. The name of this plugin is Geolocation.

- Finally the last two buttons, **"Watch"** and **"Stop"** allow you to look at the state of the battery of the mobile phone (its battery level in percentage and its status if it is plugged in or not). Normally it should work in a browser, but that doesn't seem to be the case. It must therefore also be tried on an Android / iOS simulator. The plugin used is Battery Status.

