For this ICP we learned how to use hardware on android devices through android studio

video - https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=fb0c709f-751b-4524-8bf5-abfb01560797

To start we were given starter code that included a home page with four buttons that would take us to four different activities.  The activities were unfinished so we had to create the java code to get these actives to run.  We were granted access to the hardware features through the manifest.

1. The first one I worked on was the google map function that was to use a current location feature of the android device. We had the google maps function already set up in our layout with the api key in our strings, so all we had to do was activate the location service.  I got rid of a decent amount of the given code and just wanted to use a fetchlocation function along with an onmapready function and a function to get permission to make it more simple for me to understand.  I used the fetchlocation function to access the current location and then used the onmapready function to implement the latitude and longitude of my location for the map to use.

<a href="url"><img src="https://github.com/Daylanq10/Web-Mobile_2020/blob/master/Documentation/mobile-4/Mobile_4-location.jpg" width="45%" ></a>

2. The second one I worked on was the camera activity.  For the camera activity we had to gain access through permission and then create a new camera intent to use the camera in the device.  From there the image taken was displayed through the activity result.  This one was not so hard in the end, but it took me some time.

<a href="url"><img src="https://github.com/Daylanq10/Web-Mobile_2020/blob/master/Documentation/mobile-4/Mobile_4-image.jpg" width="45%" ></a>

3. The third one I worked on was the text storage activity.  For this one we had to access permission to the storage service in the device.  Once access was granted we were to use a save button to save text in a text edit field that would store the text information in the device using a pathname.  The same pathname was then used to pull the string back to display.

<a href="url"><img src="https://github.com/Daylanq10/Web-Mobile_2020/blob/master/Documentation/mobile-4/Mobile_4-save_1.jpg" align="left" width="45%" ></a>
<a href="url"><img src="https://github.com/Daylanq10/Web-Mobile_2020/blob/master/Documentation/mobile-4/Mobile_4_save_2.jpg" width="45%" ></a>

4. The fourth one I worked on was the audio storage activity.  I had a lot of trouble in this one and could not get it to run correctly.  As you can see in my video I can get the activity to work, but I believe there was something wrong with how the audio was trying to be stored on the device for callback.  