# **Testing features**

## **Selection on menu**

![image](https://user-images.githubusercontent.com/114736407/200191886-4b488ece-6ecb-44bf-b01e-2fd26be1ed5f.png)  

The initial selection ranged from 1-4. In the example above, 1 was the selected task, and the Song title was requested.  
However in the image below, "not a number" was added as an input to test if it would work if a different input was provided.  
![image](https://user-images.githubusercontent.com/114736407/200191892-944436ce-d2f6-43ac-bd73-1fe0bed75ee8.png)  
## **Adding songs to playlist**
 
![image](https://user-images.githubusercontent.com/114736407/200191899-3c671eb8-c777-4bd3-86c9-bed20901c856.png)  

Adding songs was option 1 (Selection 1 ) , IT asks the user to enter the song title, artist and play count. After the user is finished inputting the data, a message appears, indicating that the song has been added. In this instance, its “Song Added!”  

## **Viewing playlist**  
![image](https://user-images.githubusercontent.com/114736407/200201157-8fed0abe-9d7b-41c2-b54e-e2b0851ab702.png)  
![image](https://user-images.githubusercontent.com/114736407/200201161-331ade5f-b98b-430e-ba88-4977e519b7fa.png)  
Testing the view playlist option went smoothly, the terminal printed all the songs that were added to the playlist  

## **Removing songs from playlist**  
![image](https://user-images.githubusercontent.com/114736407/200201251-9c91ecc3-8cfe-4e9b-8493-b5261a23dc1c.png)  
Removing songs went smoothly too, I picked a number at random and removed number 7. To ensure that it was removed, I printed the playlist again to see if it was on the list or not (shown below).  
![image](https://user-images.githubusercontent.com/114736407/200201332-69341331-1c56-4190-9542-5f817517bc7f.png)  
The image above shows that number 7 isn't allocated to "All Mighty Push", as it was before removing it from the playlist.  

## **Viewing playlist by playcount**  
![image](https://user-images.githubusercontent.com/114736407/200201996-fa9a910e-a09d-458b-bffd-677186d2a3c0.png)  
Testing by playcount required me to input a playcount, in this case "19000"  
The results were as follows:  
![image](https://user-images.githubusercontent.com/114736407/200202096-bea488fb-63d4-4757-b8d2-da2479926da1.png)  
Every song containing a playcount of less than 19000 was hidden, and every song with a playcount on 19000 or higher, was displayed.



