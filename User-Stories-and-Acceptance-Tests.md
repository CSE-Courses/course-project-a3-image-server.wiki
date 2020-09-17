As a _____, I want to _____ so that ______.


User Story:  As a developer of a machine learning system, I want to log in to the website so that I am the only one authorized to add to my data set.
Acceptance Test:  
Log in to one account and create a data set  
Log out and back in, and add to the data set  
Log out and into another account  
Verify that there exists no option to add to the first account’s data set.  


User Story: As a developer of a machine learning system, I want to upload images to the server so that they are added to my data set with weather and sunlight levels.  
Acceptance Test:  
Verify that the data collected for a photo is acceptable.  
Retrieve the data in the database, and verify that the photo is stored.  
Retrieve the data in the database, and verify that the information associated with the photo includes the data collected with the photo.  


User Story: As a developer of a machine learning system, I want to add additional tags to the uploaded image so that the downloaded images have those tags associated with them.  
Acceptance Test:  
Enter your dataset.  
Select the image you want to add tags to and select ‘Options’ in the top right.  
Select Edit Tags and enter in a new tag using the ‘New tag’ button  
Save your changes to the data and leave the site.  
Go back to your image within your dataset and verify the new tag has been added.  


User Story: As a developer of a machine learning system, I want to request a download of the training data set so that I receive a local copy of the data set.  
Acceptance Test:  
Create a sample account with a sample data set  
Click the download button  
Use the default download options  
Verify that a zip file is downloaded  
Verify that the zip file contains the information in the data set  

User Story: As a colleague of a developer, I want to request a download of the data set so that I can also receive a local copy of the data set.  
Acceptance Test:  
Create an account on the application  
Add the created account to the white list that allows you to download the data  
Confirm that after you have been added to the white list that you could download the data.  


User Story: As a developer of a machine learning system, I want to add other users to a whitelist, so that they can download my data set.  
Acceptance Test:  
Add a dummy user account to the white list.  
Use the dummy user account and try to download the dataset.  


User Story: As a developer of a machine learning system, I want my local copy of the data set to be usable and defined so that the images and tags can be utilized by a computer program.  
Acceptance Test:  
Create a sample data set and retrieve it  
Verify that the local data set is retrieved  
Identify that the file is in a valid .zip file format  
Verify that a folder named “Images” is in the root of the archive  
Verify that the images are in the folder “Images”  
Verify that there is a valid .csv file in the root of the archive  
Verify that there is a column of image file names in the .csv file  
Verify that there are columns of contextual information in the .csv file  
Verify that each image is properly associated with contextual information of that image  


User Story: As a developer of a machine learning system, I want to request the server filters out entries as a download option so that my local data set is less biased.  
Acceptance Test:  
Upload a data set with a correlation between rainy street photos and sunny park photos.  
Download the dataset with a box ticked for the filter  
Verify that the filtered dataset contains at least 90% of the original data set  
Verify that the correlation between rain and streets is weaker than the original dataset  
Verify that the correlation between sun and parks is weaker than the original dataset  
Repeat this process with each category of weather and daylight levels.  


User Story: As a person with an astronomy photo, I want to upload the image to the server so that information about the weather and sunlight levels is displayed.  
Acceptance test:  
Take a photo and record the weather and sunlight levels from the same data set the web server will retrieve information from.  
Upload the photo to application and confirm that weather and sunlight data matches or is very close.  


User Story: As a photographer, I want to edit the Geolocation, time and date through the website so that my image has the metadata I entered.  
Acceptance Test:  
Enter your data set.  
Select a photo to edit.  
Select the ‘Options’ button and select ‘Edit Metadata’.  
Change any desired metadata and ‘Save Data’.  
Go back to your data set and verify the new data has been saved.  


User Story:As a developer of a machine learning system, I want to upload an image that is bigger than what the database can store so that a downsized image is entered into the data set.  
Acceptance Test:  
Upload a photo larger then the set size threshold for images entered into the data set.  
Check the database for that photo and confirm it is entered into the database downsized.  


User Story: As a person young enough to be "with it," I want to upload an image to the server so that I have an option to download a copy of my image with a clipart thermometer, and one of: a sun, a snowflake, or a moon added is displayed.  
Acceptance Test:  
Upload an image to the server.  
Select ‘Options’ once it is downloaded.  
Verify that you can download the special clipart photo  


User Story: As a nature photographer, I want to upload an image to the server so that I can see how the weather was in my photo for captions in my next magazine submission.  
Acceptance test:  
take a nature photo  
record weather from the same source the web server will use (temperature, precipitation, fog, cloud cover) at the time  
wait a day  
upload a photo  
confirm weather data matches.  


User Story: As a fledgling photographer, I want to upload an image to the server so that I can see when and where a photograph was taken.  
Acceptance test:   
take a photo  
record time and location   
wait a week  
upload a photo  
confirm data matches.  
