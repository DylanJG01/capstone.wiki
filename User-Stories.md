## Users
***
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When on the signup modal
  * I want to enter signup information on a well laid out form
    * If I offer invalid information
      * I want relevant error message to populate to instruct me on correct input
### Log In
* As a registered and unauthorized user, I want to be able to log into the site via modal
* I want to input my credentials on a clearly laid-out form
  * Upon submitting invalid credentials I want just the error "Invalid Credentials" to populate
    * Unless the password is below minimum length, or the email entered was not a valid email.
  * On failed submission I want the password field to reset but the email field to repopulate with what I input


### Demo User
* As an unregistered and unauthorized user, I want a button on both login and signup pages to allow me to easily enter the site without having to sign up.
* Clicking this button will sign me in and close the modal.

### Log Out
* As a logged in user, on any page of the website, I want to click on my profile icon in the top-right hand corner of the site, which will cause a dropdown to appear.
  * On this dropdown, among other things, is an easy to find a click "Log Out" button, which logs me out with a single click.

***

## Word Wraiths

### Stories 
* As any user, entering the '/' page will redirect me to '/home'.
* On the '/home' page, I expect to see a greeting, and rendered content displayed depending on my preferences.
  * If I am not logged in, the three most popular categories will be chosen as default
* Upon clicking upon a story card, I expect a modal to appear with story information.
  * Upon clicking on "Start reading" button, I expect to be redirected to 'wordwraiths/chapterId-storyTitle'
    * Regardless of what the chapter id actually is, I expect it to be the first chapter(or prologue, if applicable) of the story
  * Upon clicked upon the "More details" button of the story modal, I expect to be sent to 'wordwraiths/story/storyId-storytitle'
* Upon Clicking upon the "write" button on the navigation bar, I expect a drop down to appear.
  * The drop down will have "create a new story", and "My stories"
  * Create a story will lead me to "wordwraiths/myworks/new", when I can begin filling out story details.
    * If I so choose, I can click the skip button and add these details later.
      * Completing the details or hitting "skip" will send me 'wordwraiths/myworks/storyId/write/chapterId'
      * Where I can write my chapter content.
        * Where I can then publish my content
          * Unless my story-details are not filled out, in which case I will be presented with a modal extremely similar to the form presented at "wordwraiths/myworks/new".
        * If I attempt to publish and fail, I will be presented with clear information as to what required fields must be entered.
      * Upon successful public I will be redirected to "wordwraiths/chapterId/storyName"
        * Where I can view my story as any other user might, but also with an added "edit part" button. That allows me to edit my content.
* Upon clicking on the profile button as a logged in user, I expect a "My profile" button to be there.
  * Upon clicking the 'my profile' button I expect to be sent to 'wordwraiths/user/Username'
  * At 'wordwraiths/user/UserName' I expect to see my profile, along with my published stories and drafts. Along with "settings" icon.
    * Clicking the settings icon will send me to "wordwraiths/myworks"
      * Where I see a list of my stories, which I can continue writing, read, or delete
***
### Chapters
* Upon going to '/wordwraiths/myworks/:storyId' and clicking "table of contents"
  * I can see my chapters in a list
  * I can edit or delete chapters in the list.
  * I can post a new chapter by clicking the "new part" button
* Upon going to 'wordwraiths/myworks/:storyId/:chapterId'
  * I am presented with my chapter's content, which I can save by clicking the "save" button.
***
### Reviews
* Upon going to a chapter
 * I want to see the average rating of the chapter beneath its title.
 * I want to see on the page-header (beneath nav bar) whether or not I have left a review
   * If I have, I wish to see the score of the review, and an option to delete the review.
   * If I have not, I wish to see the option to review.
 * I wish to be able to click it and have a modal pop up. Prepopulated with my previous review if I have already left one.
 * Upon scrolling past the content of the chapter, I wish to see the top most recent reviews, and a button which, when pressed, will render the rest of the reviews.
***
### Wallet
 * As a logged in user, I want the ability to activate a wallet.
   * When my wallet is active, I want to be able to add coins to the wallet for purchases.
   * Upon clicked on paid content, I wish for a modal to pop up asking me if I wish to purchase said content.
     * If I don't have an active wallet, I want to be prompted to active a wallet.
     * If I don't have sufficient funds in an activated wallet, I wish for the purchase button to be disabled and a notification to "Not enough coins." to appear.
* As a logged in user with content I wish to be able to edit the cost of any of my content from 'wordwraiths/myworks/'page.
* As a logged in user with a wallet I wish the ability to empty/delete my wallet.

***
### Messaging
* As a logged in user, I want to be able to go to my profile 'wordwraiths/user/Username/messages' and click on a button that allows me to turn on/off direct messaging. 
* As a logged in user, I want to see my direct messages from 'wordwraiths/user/Username/messages'
  * Where I see a list of all my conversations.
  * upon clicking on one I am redirected to 'wordwraiths/user/Username/messages/messageId'
  * Where I can send a message to the connect user.
* As a logged in user, I want to go to another user's profile ''wordwraiths/user/Username', and click on a 'message' button (if they're accepting private messages) to send them a message. 











