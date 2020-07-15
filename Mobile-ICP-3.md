For this ICP we were given some starter code that we had to manipulate with the use of RESTful api and intent uses

video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=848d7896-0fd0-4423-8c04-abf900508713

In the starter code we were given 5 to-do task.

The task I started with was allowing the use of the internet in the manifest.

After that I began to work on the three task in a query_util.java file where we were going to work on the REST api part of the application.

The first thing that needed to be done was to create a url and request to GET data from the passed in parameter 'requestUrl' that is set up with a website about current earthquake information.  I set up the code to where if anything goes wrong I will be presented with an automated error.

Once that was done I had to extract the JSON data from the webpage and place it all into a string.  I placed the contents into the string until the contents were null.

Then with the string of all the extracted data from the GET request, I turned the string back into a JSON object so I could parse it.  The JSON data was embedded into an array so I accessed the array and each index of the array had the information about the various earthquakes.  I then used a standard for loop to get the data I needed from the individual index locations and created them into their own Earthquake objects and then passed the objects into an earthquake list that was returned.

![img1](https://github.com/Daylanq10/Web-Mobile_2020/blob/master/Documentation/mobile-3/Mobile-3-QueryUtil.jpg)

The list items of earthquakes are then used in a list view to display the general information about the individual earthquakes and allow for one to be clicked on using the adapter provided for me.

<a href="url"><img src="https://github.com/Daylanq10/Web-Mobile_2020/blob/master/Documentation/mobile-3/Mobile-3-listview.jpg" align="left" width="49%" ></a>
<a href="url"><img src="https://github.com/Daylanq10/Web-Mobile_2020/blob/master/Documentation/mobile-3/mobile-3-site.jpg" align="left" width="49%" ></a>

The last task of the to-do items was to create and Intent to allow the url of the earthquakes be turned into uri and and then start the activity when one of the list items of earthquakes is clicked on. 

![img2](https://github.com/Daylanq10/Web-Mobile_2020/blob/master/Documentation/mobile-3/mobile-3-Intent.jpg)

When activated the item will redirect the app to the url of the individual earthquake that was clicked on and will present more information that way.

