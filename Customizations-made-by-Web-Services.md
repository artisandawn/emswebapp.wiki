Staging Server URL:
[https://clack.mtholyoke.edu/EmsWebApp/Default.aspx](https://clack.mtholyoke.edu/EmsWebApp/Default.aspx)

Once approved, Stella you will find the files available in isolation here: clack > users > dmrussell > documents > custom - dmr

**The header is now brand consistent:**
![Header Image](https://content.screencast.com/users/MyArtisanWeb/folders/z-Holyoke/media/181b849a-d164-4797-b7af-d667748f7a04/2017-10-02_13-15-55.png)

**and the body of the sign in form includes your custom instructions:**
![Sign In Body](https://content.screencast.com/users/MyArtisanWeb/folders/z-Holyoke/media/50646c8f-4478-49d4-a5b7-d1fd9389007a/2017-10-02_13-16-38.png)


**Please note the following:**

    1. The changes to the header include:
        a. Updated Logo - this is an override and will remain in place when an upgrade occurs.
        b. Updated custom CSS styling - this is an override and will remain in place when an upgrade occurs.
    2. The changes in the body of the "Sign In" page include:
        a. Add custom HTML to the Default.aspx file. This will disappear when an upgrade occurs and will need to be manually added with every upgrade. There may be a way around this, please email the EMS support department to see if we can apply this formatting with an "override".  For now, when an upgrade occurs in the software, please open the old default.aspx and find the code listed below. Once you have found it, copy and paste it into the new Default.aspx file provided in the same or near same location.

    ### Code (lines 74-76:

 `<!-- /*** edits Dawn Russell - Web Services Team - October 2017**/ -->`
 `<p class="custom-sign-in-text">Students, Faculty, and Staff can login with your UserID and password in the fields below.<br /> (Do not include the @mtholyoke.edu)</p>`
`<!-- /*** End of edits Dawn Russell ***/ -->`

    ### Code (lines 102-106)

`<!-- /*** edits Dawn Russell - Web Services Team - October 2017***/ -->`
`<div class="custom-sign-in-text">`
`<h3>Instructions for first time users:</h3>`
`<p>When making a reservation, in the sponsor field click on the search/spy glass and start typing the name of your department/organization. Choose the correct affiliation and click close. Then in the Sponsor field, click on the down arrow and select the sponsor name. If your name is not listed as a contact for that department/org, you can choose the option of "temporary contact" and fill in the appropriate fields.</p>`
`</div>`
    `<!-- /*** end of edits Dawn Russell ***/ -->`

