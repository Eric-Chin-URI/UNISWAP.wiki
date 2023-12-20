# Sign-In/Sign-Out Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SignInScreen.PNG)

## Image 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SignInScreen_img1.PNG)

The above shows stored variables ```email``` and ```password```; these stored values are stored and handled during the app's runtime. The app variables ```session email```, ```currentlySigningUp```, and ```userID``` are values stored with the downloaded app that will always be saved. When ```Sign In Opens```, the variable ```currentlySigningUp``` boolean value is false because the Sign-In Screen is designed for new users to create an account when the application launches. But, current users are required to swap to "Sign In Instead," handled by the ```swap``` function. This button action swaps the screen for the current user to sign in with their email address and password.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SignInScreen_img2.PNG)

The sign-in function block that handles the Google Firebase account verification is called when signing in. The Firebase integrated block first checks for any errors; if so, the label presents the error. If the account still needs to be verified via email, the label will tell the user to verify their email account. Based on the slider "Save your information?", the email and password of the user will be stored locally on the device and will be remembered at their next sign-in. Variable ```session email``` is set to the user's ```email input``` when signing in, ```userID``` is set to Firebase's generated ```user id``` that is a unique identifier for the user, and ```newSignIn``` is set to true. According to these three values, an if statement is necessary to see if the location within the Real-Time Database of the user's ```Users/userID``` and ```Users/userID/user_agreement``` is equal to null and false to ensure the user agrees to UNISWAP's terms and agreements. However, current users would be redirected to the ```Home``` screen.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SignInScreen_img3.PNG)

New users' information is handled in the Sign-In Screen's ```sign up``` function. First, This function determines whether the ```password``` and ```confirm_password``` values are not the same, presenting an error through a label on the screen. But, if the password does match, the Firebase sign-up block is used with the parameters of the ```email_input``` and ```password```. Within the Firebase block, an error message will be presented on the screen if there is an error in Firebase when signing up. But, when the sign-up is successful, and the email is created, the email and password values will be stored on the device, and the user will be notified to verify their account via email. 

# Create Profile Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ProfileCreateScreen.PNG)

## Image 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ProfileCreate_img1.PNG)

When the Create Profile Screen starts, the screen will show the terms and agreements before using the application. Once the user accepts and complete the account creation process a cloud variable will be created within the Real-Time Database at ```/Users/userID``` which an object is made based on the JSON representation of the backend schema.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ProfileCreate_img2.PNG)

When the ```Create_Button``` is clicked on the user device, this function is ensure that all fields are completed before redirecting to the ```User Profile``` screen.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ProfileCreate_img3.PNG)

The functions ```getDate``` and ```adjustNumLemgth``` are helper functions to adjust the date values in the Real-Time Database.


# Take Photo Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhotoScreen.PNG)

## Image 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhoto_img1.PNG)

Here shows when the ```Take Photo``` screen opens, the ```list_photos_in_post``` will be empty. The app variables ```list_photos_in_post``` is initialized to an empty list and the ```tp_photo_index``` is 0.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhoto_img2.PNG)

This function is redirecting the user to add a description for their post at the ```Add Description``` screen.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhoto_img3.PNG)

When the user open their camera through the app, the blocks of code is allowing the user to post up to 5 photos. These photos are stored as ```url``` addresses in a list which are inserted at every available index within the list ```list_photos_in_post```.

## Image 4:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhoto_img4.PNG)

This block of code allows the user to manually upload up to 5 photos from the device's photo library. Each manually added photo is saved at a new index within the restraint of a 5 photo limit.

## Image 5:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhoto_img5.PNG)

These blocks of code is showing handling certain buttons being viewed when the links a photo from their device or provides a photo link from user input. The function ```validImageURL``` is a helper function that returns ```true``` when the url is valid.

## Image 6:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhoto_img6.PNG)

When the user decides to "drop" of remove a picture from their list, the function is bounds checking the list to ensure their is an image within a specific index and updates the size of the list.

## Image 7:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhoto_img7.PNG)

This button handles moving leftwards within the list of 5 photos.

## Image 8:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhoto_img8.PNG)

This button handles moving rightwards within the list of 5 photos.

## Image 9:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TakePhoto_img9.PNG)

The helper function ```update_index``` helps manage the current position within the list ```tp_photo_index``` within the length of the list ```list_photos_in_post```.

# Add Description Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/AddDescriptionScreen.PNG)

## Image 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/AddDescription_img1.PNG)

The code above shows app variables ```item_post_ID```, ```cloud_post_dir```, and ```item_post_date``` all equal to ```null```. The ```AD_Btn_Info_Open``` and ```AD_Btn_Info_Close``` are button action functions which handle group ```AD_Info``` being visible on the screen.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/AddDescription_img2.PNG)

The block of code is setting parameters for the five photos (0-4) which each photo is width to ```300```.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/AddDescription_img3.PNG)

The block of code is a button when setting the title for the user's post. If the input within the screen has an ```empty``` value, the device will vibrate.

## Image 4:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/AddDescription_img4.PNG)

The block of code handles the process of publicly posting on the app. The post call function ```getDate```is stored in variable ```item_post_date```. The post's ```item_post_ID``` is stored as the concatenation of ```userID``` and ```item_post_date```. The location of the post will be stored within the Real-Time Database in ```/Users/userID/user_posts/item_post_ID/```. Then, the post's title, list of image(s), posting date, description, current offer count, and successful trade value are saved. A table makes each post by a user a row within a table. This table is used to organize the way users see other posts on the platform. Finally, after the post has been made, the app redirects the user to the ```User Profile``` screen. 

## Image 5:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/AddDescription_img5.PNG)

The function ```getDate``` is used to get the current time.

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/AddDescription_img6.PNG)

The function ```adjustNumLemgth``` is adjust the length of a number based on some value parameter. The value from this function is returned to the ```getDate``` function.

# View Post Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ViewPostScreen.PNG)

## Image 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ViewPost_img1.PNG)

When the ```View Post``` screen ```Opens```, calls the function ```populateVP`` to populate all viewable posts. When the button ```VP_Btn_To-RO``` button is clicked on the screen, this redirects the user to the ```Response Offers``` screen.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ViewPost_img2.PNG)

This block of code handles showing posts. The code is creating objects based on our backend schema to obtain values ```item_title```, ```username```, ```item_image```, and ```item_description```.

# Response Offers Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffersScreen.PNG)

## Image 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img1.PNG)

Here is variables being initialized.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img2.PNG)

If a user were to make an offer, when the button ```RO_Btn_Make-Offer``` sets the group and layout to be visible on the screen.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img3.PNG)

When button ```RO_Btn_Confirm``` is ```clicked```, the block of code confirms where the offer field is not blank to confirm the offer. If the the text value field is blank and error will be displayed on the screen.

## Image 4:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img4.PNG)

If the user decides to cancel the offer, the layout ```RO_Layout_Make-Offer``` set to ```false``` makeing the offer layout not appear on the screen.

## Image 5:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img5.PNG)

When the screen opens during runtime, the screen will load all the applicable offers based on the user's current posted items. This is completed by calling function ```populateRO```.

## Image 6:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img6.PNG)

The function ```getDate``` is used to get the current time.

## Image 7:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img7.PNG)

The function ```adjustNumLemgth``` is adjust the length of a number based on some value parameter. The value from this function is returned to the ```getDate``` function.

## Image 8:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img8.PNG)

When the user refreshes the screen, a loading icon will appear on the screen. Then the block of code will iteration through the table of responses through the user's ```cloud_post_dir```

## Image 9:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img9.PNG)

This block of code is handling the refresh action of the screen. The block of code will delete the current loaded table and reload a new table of response offers.

## Image 10:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img10.PNG)

The function ```rejectedOffer``` is setting button colors with text values are certain locations within the screen's table.

## Image 11:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img11.PNG)

The function ```activatedOffer``` is setting button colors with text values are certain locations within the screen's table.

## Image 12:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img12.PNG)

This block of code is handling with the user rejects an offer from the table. The table is updated and the offer is rejected which the offer within the ```cloud_post_dir``` and the post is stored within the Real-Time Database.

## Image 13:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img13.PNG)

This block of code navigates the user to the ```Conversation Screen```

## Image 14:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img15.PNG)

This block of code handles when a user accepts a trade

## Image 15:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img16.PNG)

This block of code handles button visibility based on the application's workflow.

## Image 16:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img17.PNG)

This block of code creates a row within the response offer table of the users information and values from a conversation between users.

## Image 17:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ResponseOffers_img18.PNG)

The block of code handles making an offer between users. The function saves the values from user's input that is passed to ```add_offer_to_DV``` and the screen is refreshed.

# Conversation Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen.PNG)

## Image 1:

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img1.PNG)

These variables are used to track messaging row IDs and a boolean that indicates whether the screen is loading incoming messages or not.

## Image 2:

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img2.PNG)

When the Conversation Screen opens, the directory with all messages pertaining to the selected conversation is store in `cloud_post_dir`. This directory is obtained by getting IDs from the conversation's post and offer details. Then, the other user's username and profile picture are displayed at the top of the screen, the existing messages are loaded, and the navigation to Send Finalization/Trade Agreement is set. As long as this screen is open, it will constantly check whether there are new messages from the other user to load.

## Image 3:

![Add existing messages](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img4.PNG)

`populateMessages` adds existing messages for a particular item offer to a Data Viewer List to display to the screen. It calls the refresh function to style the messages and refresh the display.

## Image 4:

![Styles messages](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img12.PNG)

`styleMessages` loops through the messages and sets whether newly added messages should be aligned to the left or right according to which user sent the messaged. If new messages have been added, then this function also scrolls to the bottom to show them.

## Image 5:

![When send button clicked](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img3.PNG)

When the send message button is clicked, it ensures the text input isn't empty before storing the new message in Firebase. Then, it empties the text input.

## Image 6:

![Creates new message in DVL](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img11.PNG)

This creates a new row in the Data Viewer List to display a new incoming or outgoing message. New messages are stored in Firebase. It calls the refresh function to style and refresh the messages.

## Image 7:

![Checks for incoming messages](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img5.PNG)

`isIncomingMessage` returns true if the message is incoming (from the other user) and false if the new message was outgoing (just sent from the current user).

## Image 8:

![Refreshes DVL with new messages](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img13.PNG)

`refresh` sets the loading icon to visible while the app finishes creating rows in the Data Viewer List from new Firebase messages and styling the messages.

## Image 9:

![Adds conversation to messages](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img10.PNG)

This function adds a conversation to the master list of all Messages belonging to each user once the first message is sent. 

## Image 10:

![Sets the trade button's purpose](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img6.PNG)

This function disables the trade button when the item has already been traded or when the offer has been rejected. It enables the trade button when either user has sent a trade finalization request or when either party has the option to do so.

## Image 11:

![Enables the trade button](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img8.PNG)

This enables the trade button, setting the button's color to black, and sets the button's text to the trade's status.

## Image 12:

![Disables the trade button](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img7.PNG)

This disables the trade button, setting the button's color to gray, and sets the button's text to the trade's status.

## Image 13:

![Decides where trade button takes you](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img14.PNG)

When the trade button is clicked and enabled, it sends the user to the Send Finalization form if no final offer has been made by either party. Otherwise, the user is sent to the Trade Agreement whether the final offer has been accepted or not.

## Image 14:

![Decides which user to display at top](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img15.PNG)

`setUserInfo` displays the username and profile image of the other user in the conversation.

## Image 15:

![Gets the current date in the YYYYMMDDHHMMSS format](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img16.PNG)

`getDate` outputs the current date as text in the YYYYMMDDHHMMSS format.

## Image 16:

![Adjusts the length of a number](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ConversationScreen_img9.PNG)

Given a number (usually a date component) and length, this function adds leading zeros until the number reaches the given length. 

# Send Finalization Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/FinalizationScreen.PNG)

![Variables](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img1.PNG)

Initializes all variables that will store trading and loading information.

![When Send Finalization Opens](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img2.PNG)

When Send Finalization opens, `get_receiver_ID` is called to get the other users ID. All rows are deleted from relevant data sources to ensure no unwanted information is displayed anywhere.

![Gets other user's ID](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img6.PNG)

`get_receiver_ID` returns the userID of the other user the current user is sending the final offer to. It does so by checking whether the current user is the original poster or the response poster, then sets the ID to the other userID.

![When edit item offer is clicked](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img11.PNG)

When the edit button is clicked, a layout containing two data viewers is marked visible. These data viewers are loaded with the items of the sender of the final offer and the receiver. If either user does not have a post, a label stating so will be marked visible.

![Get sender items](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img14.PNG)

This function gets the senders items, that haven't already been traded, and loads the first data viewer with them.

![When sender item selected](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img13.PNG)

When a sender item is selected, the plus symbol besides the post is set to a minus symbol to denote its successful selection. The opposite occurs when deselecting the item.

![Gets receiver items](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img18.PNG)

This function gets the receiver's items, that haven't already been traded, and loads the second data viewer with them.

![When receiver item selected](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img17.PNG)

When a receiver item is selected, the plus symbol besides the post is set to a minus symbol to denote its successful selection. The opposite occurs when deselecting the item.

![When done adding items](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img12.PNG)

When the done button is selected, the layout containing the data viewers is set to invisible.

![When date picked](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img19.PNG)

When a date is picked from the date input, it checks whether the date selected was valid. If so, it sets the date label's text to "Invalid Date". If the time selected already occurred at the selected date, the time label's text is set to "Time No Longer Valid".

![Checks if date picked is valid](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img20.PNG)

Checks if date picked in the Date Input is valid by comparing it to the current date. Returns true if it's the current or some future date.

![Gets the date in the format YYYYMMDDHHMMSS](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img22.PNG)

Returns the current date in text in the format YYYYMMDDHHMMSS.

![Adjusts a number's length](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img21.PNG)

Given some number and length, this function returns the number as text with leading zeros until it becomes the inputted length.

![When the Slider value changes](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img8.PNG)

When the slider value changes, it sets the sf_meet_time text to the time if it's a valid time. Otherwise, it sets the text to "Invalid Time".

![Sets slider to a time according to value](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img15.PNG)

This function sets the slider text to a time (in the format "HH:MM AM") according to the value.

![Checks if selected time is valid](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img16.PNG)

This function checks whether the slider's time value has already taken place in the date selected.

![When Location Button Clicked](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img3.PNG)

When the location button is clicked, the layout containing location selection information is set to visible.

![When Location Selected](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img4.PNG)

When a location is selected from the Data Viewer List, the label in the location layout is set to the address of this location. Then, the Confirmation button is set to visible.

![When Location Confirmed](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img5.PNG)

When the confirmation button in the location layout is clicked, it sets the layout's visibility to false as well as the button itself.

![When the send button is clicked](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img9.PNG)

When the send button is clicked, it calls the `validate_request` function to check whether all information entered was valid (items, date, time, location). If it isn't, nothing happens. If it is, it generates a trade ID for the final offer and creates a "finalize_info" object within the particular item_offer. This object contains the user ID's of the sender and receiver, the post IDs of the sender and receiver items, the meet location, meet date and meet time.

![Checks if request is valid](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img7.PNG)

Checks if all information inputted into the screen is valid. This includes checking whether a location, valid time, valid date and at least one item for both users have been selected. If so, it returns true. If not, it returns false.

![Adds offer to trades](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/Finalization_img10.PNG)

All information pertaining to this post and final offer request is stored in Firebase under User/<USER_ID>/trades/current/<TRADE_ID>/. This information can later be viewed in the Trade Screen of both users.

# Trade Agreement Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeAgreementScreen.PNG)

![When Trade Agreement Opens](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeAgreement_img1.PNG)

When the Trade Agreement Screen opens, the meet location, meet date, meet time, sender username and receiver username are updated using the specified object containing trade info in Firebase. If the user who received the final trade request opens the screen, they see the Accept and Reject buttons. Otherwise, those buttons are hidden. 

![Gets sender items](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeAgreement_img6.PNG)

This function lists the items the sender of the final offer wants to give. It updates a Data Viewer List to display the items on the screen.

![Gets receivers items](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeAgreement_img7.PNG)

This function lists the items the sender of the final offer wants to receive from the other user. It updates the second Data Viewer List to display the items on the screen.

![When Rejected Clicked](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeAgreement_img5.PNG)

When the Reject button is clicked, the trade gets removed from the list of current trades for both users. The details for that offer in Firebase also get updated with all current information.

![When Accepted Clicked](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeAgreement_img2.PNG)

When the accepted button is clicked, it sets the final offer to accepted in Firebase, unlists all items, closes all other offers connected to those items, and moves the Trade information from current trades to past trades. The user is then taken back to their profile.

![Unlist all Items](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeAgreement_img8.PNG)

`unlist_all_items` sets the success boolean to true for all items that have been traded. This success boolean is used throughout the app. When an item is unlisted:  
* Users can no longer accept and reject offers connected to those posts (Response Offers and Conversation Screen)
* Users can no longer make offers for items connected to those posts (Response Offers)
* Those items will no longer show up as an option in the Send Finalization screen
* The items will no longer show up on the Home page
* Conversations in the My Messages screen will be labeled as closed
* The post in the user profile will be marked as "Traded"

![Close all offers](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeAgreement_img3.PNG)

After an item is traded, this function marks all conversations connected to traded items as "Closed". All Trade Agreement requests sent by other users for the traded items are discarded.

![Update info for Trade Screen](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeAgreement_img9.PNG)

Updates Firebase to move this trade from current trades to past trades.

# Home Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/HomeScreen.PNG)

## Image 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/HomeScreen_img1.PNG)

This shows variables being initialized on the ```Home Screen```.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/HomeScreen_img2.PNG)

The block of code shows when the Home screen opens the function ```get_feed```.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/HomeScreen_img3.PNG)

The block of code handles viewing an individual post from the ```Home Feed List``` table.

## Image 4:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/HomeScreen_img4.PNG)

This function handles populating the table feed on the screen. The function determines within all users in the Real-Time Database based on the user's profile ```private_profile``` condition  and the user's post is not ```null```. In addition to the value from the ```valid_post``` function, a post is inserted via a new row in the table.

## Image 5:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/HomeScreen_img5.PNG)

This block of code determines whether a post is valid within the Real-Time Database. The code is able to obtain the property values from each user if there are no photos, a ```item_post_id``` is contains ```blob```, ```nulll```, or the ```success``` value is unsuccessful the function will return ```false```. Otherwise, the function will return ```true```.

## Image 6:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/HomeScreen_img6.PNG)

The function ```format_offers``` will return the number of offers for a specific post.

## Image 7:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/HomeScreen_img7.PNG)

The function formats the date and returns the concatenated value.

# Trade Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeScreen.PNG)

## Image 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeScreen_img1.PNG)

Here should variables being initialized.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeScreen_img2.PNG)

This block of code handles when the screen opens during runtime. The code during runtime will check for all current trades within ```cloud_post_dir``` ```current/``` for a specific user. The trades will be populated through the function ```populateCurrentTrades```.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeScreen_img3.PNG)

This block of code obtains the ```Post_Details``` and ```Offer_Details``` from the JSON Real-Time Database from the current trades table and redirects the user to the ```Trade Agreement``` screen.

## Image 4:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeScreen_img4.PNG)

This block of code obtains the ```Post_Details``` and ```Offer_Details``` from the JSON Real-Time Database from the past trades table and redirects the user to the ```Trade Agreement``` screen.

## Image 5:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeScreen_img5.PNG)

This function is retrieving the username of the other user within the trade. This is based on the value of the ```userID``` which the function will be returning the other recipient in the trade.

## Image 6:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeScreen_img6.PNG)

This function will be deleting all past trades from the current table. The function will iterate through the Real-Time Database which will show the past trades from the ```whichUsername``` function within a new table.

## Image 7:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/TradeScreen_img7.PNG)

This function will delete all current trades in the table and repopulate a newer table of current trades. The table is iterated amongst all users in the ```cloud_post_dir``` ```current/```. 

# My Message Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/MyMessagesScreen.PNG)

## Image 1:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/MyMessages_img1.PNG)

When a message is clicked by a user the variables ```Post_Details``` and ```Offer_Details``` are obtained from the ```My Messages - Conversations``` table. Then the application will redirect to the ```Conversation Screen```.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/MyMessages_img2.PNG)

When the ```My Messages``` screen opens, the screen will show all current messages that are populated from the ```populateMessages``` function.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/MyMessages_img3.PNG)

The function ```populateMessages``` will delete all current rows within the ```My Messages - Conversations``` table and repopulate and updated version based on the ```post_details``` and ```offer_details```.

## Image 4:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/MyMessages_img4.PNG)

This function will be deleting all past trades from the current table. The function will iterate through the Real-Time Database which will show the past trades from the ```whichUsername``` function within a new table.

## Image 5:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/MyMessages_img5.PNG)

The function ```openOrClosed``` determines whether a post is opened or closed of the JSON object's property value, ```success``` or ```rejected```.

# User Profile Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/ProfileScreen.PNG)

## Image 1: 
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img1.PNG)

Here is showing variables being initialized in the ```User Profile Screen```.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img2.PNG)

This block of code shows when the screen ```Opens```, the loading symbol is shown and the ```populateUserProfile``` is called.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img3.PNG)

The block of code shows if the settings button in the bottom ribbon is clicked, it will redirect the user to the ```Settings``` screen.

## Image 4:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img4.PNG)

The block of code shows if the add post button in the bottom ribbon is clicked, it will redirect the user to the ```Take Photo``` screen.

## Image 5:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img5.PNG)

This block of code shows if the user were to click on an item on their profile screen, the item will be access from the ```User Profile - Listings``` and will redirect the user to the ```View Post``` screen.

## Image 6:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img6.PNG)

The block of code will set the availability of a specific item as, ```Traded!```.

## Image 7:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img7.PNG)

This block of code will iterate through ```User Profile - Listings``` table and refresh the data from the Real-Time Database. This is reupload all updated trades and values incase of changes.

## Image 8:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img8.PNG)

This block of code calls functions ```updateHeader``` and ```addUserPosts``` when populating the user profile screen when it opens.

## Image 9:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img9.PNG)

This block of code updates the header of the user profile screen. The user profile picture (```UP_Img_Pfp```) and username (```UP_label_Username```) that can retrieved from the Real-Time Database.

## Image 10:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/UserProfile_img10.PNG)

This function ```addUserPosts``` handles adding all user post from the Real-Time Database of the specific user. The posts are retrieved from the user's ```user_ID``` in a newer table to ensure all posts and values are the most up to date.

# Settings Screen

![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SettingsScreen.PNG)

## Image 1: 
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SettingsScreen_img1.PNG)

When the settings screen opens, the main group ```Settings_Group_Main``` is visible to users and ```Settings_Group_PasswordReset``` is hidden.

## Image 2:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SettingsScreen_img2.PNG)

This block of code handles signing out of your account and the user is redirected to the ```Sign In``` screen.

## Image 3:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SettingsScreen_img3.PNG)

When the settings screen opens, the main group ```Settings_Group_Main``` is hidden to users and ```Settings_Group_PasswordReset``` is visible.

## Image 4:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SettingsScreen_img4.PNG)

The block of code shows a button action to disables in a label that the action works, "Dark Mode Works"

## Image 5:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SettingsScreen_img5.PNG)

The block of code shows the groups ```Settings_Group_Main``` and ```Settings_Group_PasswordReset``` change visibility and a description is posted into the label showing the button action works.

## Image 6:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SettingsScreen_img6.PNG)

This block of code shows button ```Settings_Button_ReportBug``` button action works by the description label printing "The issue has been made.

## Image 7:
![](https://github.com/Eric-Chin-URI/UNISWAP/blob/main/src/Assets/SettingsScreen_img9.PNG)

This block of code will delete the user from the Firebase Real-Time Database.
