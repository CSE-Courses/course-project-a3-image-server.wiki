As a _____, I want to _____ so that ______.

<span style="text-decoration:underline;">User Story:</span>  As a developer of a machine learning system, I want to log in to the website so that I am the only one authorized to add to my data set.

<span style="text-decoration:underline;">Acceptance Test:</span> 



1. Log in to one account and create a data set
2. Log out and back in, and add to the data set
3. Log out and into another account
4. Verify that there exists no option to add to the first account’s data set.

<span style="text-decoration:underline;">User Story:</span> As a developer of a machine learning system, I want to upload images to the server so that they are added to my data set with weather and sunlight levels.

<span style="text-decoration:underline;">Acceptance Test:</span> 



1. Verify that the data collected for a photo is acceptable.
2. Retrieve the data in the database, and verify that the photo is stored.
3. Retrieve the data in the database, and verify that the information associated with the photo includes the data collected with the photo.

<span style="text-decoration:underline;">User Story:</span> As a developer of a machine learning system, I want to add additional tags to the uploaded image so that the downloaded images have those tags associated with them.

<span style="text-decoration:underline;">Acceptance Test:</span> 



1. Enter your dataset.
2. Select the image you want to add tags to and select ‘Options’ in the top right.
3. Select Edit Tags and enter in a new tag using the ‘New tag’ button
4. Save your changes to the data and leave the site.
5. Go back to your image within your dataset and verify the new tag has been added.

<span style="text-decoration:underline;">User Story:</span> As a developer of a machine learning system, I want to request a download of the training data set so that I receive a local copy of the data set.

<span style="text-decoration:underline;">Acceptance Test:</span> 



1. Create a sample account with a sample data set
2. Click the download button
3. Use the default download options
4. Verify that a zip file is downloaded
5. Verify that the zip file contains the information in the data set

<span style="text-decoration:underline;">User Story</span>: As a colleague of a developer, I want to request a download of the data set so that I can also receive a local copy of the data set.

<span style="text-decoration:underline;">Acceptance Test:</span>



1. Create an account on the application
2. Add the created account to the white list that allows you to download the data
3. Confirm that after you have been added to the white list that you could download the data.

<span style="text-decoration:underline;">User Story:</span> As a developer of a machine learning system, I want to add other users to a whitelist, so that they can download my data set.

<span style="text-decoration:underline;">Acceptance Test:</span>



1. Add a dummy user account to the white list.
2. Use the dummy user account and try to download the dataset.

<span style="text-decoration:underline;">User Story:</span> As a developer of a machine learning system, I want my local copy of the data set to be usable and defined so that the images and tags can be utilized by a computer program.

<span style="text-decoration:underline;">Acceptance Test:</span>



1. Create a sample data set and retrieve it
2. Verify that the local data set is retrieved
3. Identify that the file is in a valid .zip file format
4. Verify that a folder named “Images” is in the root of the archive
5. Verify that the images are in the folder “Images”
6. Verify that there is a valid .csv file in the root of the archive
7. Verify that there is a column of image file names in the .csv file
8. Verify that there are columns of contextual information in the .csv file
9. Verify that each image is properly associated with contextual information of that image

<span style="text-decoration:underline;">User Story:</span> As a developer of a machine learning system, I want to request the server filters out entries as a download option so that my local data set is less biased.

<span style="text-decoration:underline;">Acceptance Test:</span> 



1. Upload a data set with a correlation between rainy street photos and sunny park photos.
2. Download the dataset with a box ticked for the filter
3. Verify that the filtered dataset contains at least 90% of the original data set
4. Verify that the correlation between rain and streets is weaker than the original dataset
5. Verify that the correlation between sun and parks is weaker than the original dataset
6. Repeat this process with each category of weather and daylight levels.

<span style="text-decoration:underline;">User Story:</span> As a person with an astronomy photo, I want to upload the image to the server so that information about the weather and sunlight levels is displayed.

<span style="text-decoration:underline;">Acceptance test:</span> 



1. Take a photo and record the weather and sunlight levels from the same data set the web server will retrieve information from. 
2. Upload the photo to application and confirm that weather and sunlight data matches or is very close.

<span style="text-decoration:underline;">User Story:</span> As a photographer, I want to edit the Geolocation, time and date through the website so that my image has the metadata I entered.

<span style="text-decoration:underline;">Acceptance Test:</span>



1. Enter your data set.
2. Select a photo to edit.
3. Select the ‘Options’ button and select ‘Edit Metadata’.
4. Change any desired metadata and ‘Save Data’.
5. Go back to your data set and verify the new data has been saved.

<span style="text-decoration:underline;">User Story:</span>As a developer of a machine learning system, I want to upload an image that is bigger than what the database can store so that a downsized image is entered into the data set.

<span style="text-decoration:underline;">Acceptance Test:</span>



1. Upload a photo larger then the set size threshold for images entered into the data set.
2. Check the database for that photo and confirm it is entered into the database downsized.

<span style="text-decoration:underline;">User Story:</span> As a person young enough to be "with it," I want to upload an image to the server so that I have an option to download a copy of my image with a clipart thermometer, and one of: a sun, a snowflake, or a moon added is displayed.

<span style="text-decoration:underline;">Acceptance Test:</span> 



1. Upload an image to the server.
2. Select ‘Options’ once it is downloaded.
3. Verify that you can download the special clipart photo

<span style="text-decoration:underline;">User Story</span>: As a nature photographer, I want to upload an image to the server so that I can see how the weather was in my photo for captions in my next magazine submission.

<span style="text-decoration:underline;">Acceptance test</span>: 



1. take a nature photo
2. record weather from the same source the web server will use (temperature, precipitation, fog, cloud cover) at the time
3. wait a day
4. upload a photo
5. confirm weather data matches.

<span style="text-decoration:underline;">User Story:</span> As a fledgling photographer, I want to upload an image to the server so that I can see when and where a photograph was taken.

<span style="text-decoration:underline;">Acceptance test:</span> 



1. take a photo
2. record time and location 
3. wait a week
4. upload a photo
5. confirm data matches.