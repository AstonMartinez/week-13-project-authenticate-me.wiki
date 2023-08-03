# Features

## Landing Page - List of all spots
* Includes a tile list of all the spots in the database.
* Each spot tile includes a thumbnail image, the city, and the state of the spot.
* Each spot tile has a tooltip with the name of the spot as the tooltip's text.
* Each spot tile has a star rating of "New" (if there are no reviews for that spot) or the average star rating of the spot as a decimal.
* Each spot tile has the price for the spot followed by the label "night".
* Clicking any part of the spot tile navigates to that spot's detail page.

## View Spot Details
* The callout information box on the right of the spot's detail page states the price for the spot followed by the label "night", and has a "Reserve" button.
* When the "Reserve" button on the spot's detail page is clicked, it opens an alert with the text "Feature coming soon".

## View Rating & Reviews
* When viewing the home page, each spot tile shows the average star rating for that spot immediately below the thumbnail of the tile and to the right of the spot's name.
* When viewing a spot's detail page, the review summary info is in two different places, the callout information box and the heading before the list of reviews. The review summary info shows the average star rating of all the reviews for that spot and the review count for that spot.
* The average star rating in the spot's detail page has a star icon followed by the average star rating of all the reviews for that spot as a decimal.
* If there are no reviews for the spot, the text "New", is displayed next to the star icon instead.
* The review count on the spot's detail page is an integer representing the total number of reviews for that spot followed by the text "Reviews" (e.g. "4 Reviews").
* If the review count is zero (there are no reviews yet for this spot), it does not show the centered dot or the review count (only the average star rating is displayed)
* When viewing the spot's detail page, shows a list of the reviews for the spot below the spot's information with the newest reviews at the top, and the oldest reviews at the bottom.
* Each review in the review list includes the reviewer's first name, the month and the year that the review was posted (e.g. December 2022), and the review comment text.
* If no reviews have been posted yet and the current logged-in user is NOT the owner of the spot, the reviews list is replaced with the text "Be the first to post a review!"

## Create a New Spot
* A "Create a New Spot" button is displayed in the navigation bar to the left of the User Menu button for logged-in users.
* Upon clicking the "Create a New Spot" button, the user is navigated to a blank form to gather the data for a new spot.
* On the new spot form, there is a title at the top with the text "Create a New Spot".
* The first section includes: a heading of "Where's your place located?", a caption of "Guests will only get your exact address once they booked a reservation.", and text inputs with labels and placeholders for "Country", "Street Address", "City", and "State"
* The second section includes a heading of "Describe your place to guests", a caption of "Mention the best features of your space, any special amenities like fast wifi or parking, and what you love about the neighborhood.", and a text area with a placeholder of "Please write at least 30 characters".
* The third section includes a heading of "Create a title for your spot", a caption of "Catch guests' attention with a spot title that highlights what makes your place special.", and a text input with a placeholder of "Name of your spot".
* The fourth section includes a heading of "Set a base price for your spot", a caption of "Competitive pricing can help your listing stand out and rank higher in search results.", and a number input with a placeholder of "Price per night (USD)".
* The fifth section includes a heading of "Liven up your spot with photos", a caption of "Submit a link to at least one photo to publish your spot.", and five text inputs where the first input has a placeholder of "Preview Image URL" and the rest of the inputs have a placeholder of "Image URL".
* A submit button at the end of the form with the text "Create Spot".
* Validation messages show under each field with an error if the user tries to submit an incomplete form. Examples: a Required Field: " is required" (e.g. "Price per night is required", etc.), a Description Min Length: "Description needs 30 or more characters". Out of the five image URL inputs, only the first Image URL input (the Preview Image URL) is required.
* When a spot is successfully created, the user is automatically navigated to the new spot's detail page.
* Navigating away and back to the create spot form resets any errors and clears all data entered, so it displays in the default state (no errors, empty inputs, button disabled).

## Post a Review
* If the current user is logged in and they are viewing a spot's detail page for a spot that they HAVE NOT posted a review yet, a "Post Your Review" button shows between the rating/reviews heading and the list of reviews.
* If the current user is logged in and they are viewing a spot's detail page for a spot that they are an owner of, the "Post Your Review" button is hidden.
* If the current user is logged in and they are viewing a spot's detail page for a spot that they HAVE posted a review for, the "Post Your Review" button is hidden.
* If the current user is NOT logged in and they are viewing a spot's detail page for a spot, the "Post Your Review" button is hidden.
* Clicking "Post Your Review", opens a modal popup window containing the new review form.
* On the new review form, there is a title at the top with the text "How was your stay?".
* There is a comment text area with a placeholder of "Leave your review here...".
* There is a star rating input ranging from 1 to 5 stars followed by a label of "Stars".
* Includes a submit button with the text "Submit Your Review".
* The "Submit Your Review" button is disabled when there are fewer than 10 characters in the comment text area and when the star rating input has no stars selected.
* If a server error occurs, it is displayed below the title. (But that shouldn't happen under normal circumstances).
* When the review is successfully created, the newly created review shows up at the top of the reviews list.
* When the review is successfully created, the average star rating and review summary info are updated in both places.
* Closing the model resets any errors and clears all data entered. Once it reopens, it is in the default state (no errors, empty inputs, button disabled).

## Manage Spots
* When opening the user drop-down menu and selecting "Manage Spots", it navigates the user to the spot management page which shows a list of all the spots created by the user.
* The spot management page contains a heading with the text "Manage Spots".
* If no spots have been posted yet by the user, the page displays a "Create a New Spot" link, which links to the new spot form page, instead of the spot list.
* The spot management page contains a spot tile list similar to the one on the landing page (thumbnail image, location, rating, price).
* Each spot in the spot tile list on the spot management page contains an additional two buttons, "Update" and "Delete", below the city and state.
* Clicking any part of the spot tile navigates to that spot's detail page.

## Update a Spot
* Clicking "Update" on one of the spot tiles on the spot management page navigates the user to the update spot form which looks the same as the create a new spot form, but pre-populated with the values stored in the database for the spot that was clicked, the title changed to "Update your Spot", and with a submit button text of "Update your Spot".
* When the update form submission is successful, the user is navigated to the updated spot's details page.
* The updated spot's detail page displays the updated information. No refresh is necessary.

## Delete a Spot
* Clicking "Delete" on one of the spot tiles on the spot management page opens a confirmation modal popup that contains: a title of "Confirm Delete", a message of "Are you sure you want to remove this spot?", a red button with the text "Yes (Delete Spot)", and a dark grey button with the text "No (Keep Spot)".
* After a spot is deleted, it is removed from the spot list on the spot management page and in the landing page. No refresh is necessary.

## Delete a Review
* On a review that the logged-in user has posted, there is a "Delete" button below the review's comment.
* On a review that the logged-in user did NOT post, the "Delete" button is hidden.
* Clicking the "Delete" button on a review will open a confirmation modal popup window that contains: a title of "Confirm Delete", a message of "Are you sure you want to delete this review?", a red button with the text "Yes (Delete Review)", and a dark grey button with the text "No (Keep Review)".
* Clicking the "Delete" button on a review does not delete the review. Clicking the "Yes (Delete Review)" button in the confirmation modal deletes the review.
* After a review is deleted, it is removed from the review list on the review management page and in the spot's detail page. No refresh is necessary.