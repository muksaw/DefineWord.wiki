# Notes for Design

## Tasks
- Create manifest.json, popup.js, popup.html, and background.js as a baseline for the extension (Completed, Mukul + Johnston)

    - Option successfully appears in context menu, but is faulty.


- Add a service worker for the extension, to run the actual functionality. (Completed, Mukul + Johnston)


- Create icon (Incomplete)

## For next time...

- Fix the functionality of the context menu button ( **Important to note, that issues with this will be heavily concentrated in background.js** )


    - Current issue is that, upon trying to fetch the definition of the word from the API library, it will not create a pop up window, unless using the "alert" function. Even when using the alert function, it is formatted like raw data from a json file.


    - When trying to test by viewing the service worker while running the extension, unable to use console.log from within functions currently... Once we're able to start testing, we can diagnose the issues with fetching from API, or completely rule it out and instead just have the word defined through similar format as the option in google docs.


- Decide on how the popup window will appear (Either new tab, appear from extensions tab, or a pop up window)

    -  After fixing the issues, within this popup, we can potentially add functionality of prompting AI for the definition for a more nuanced response. Keeping the definition of a word similar to how google docs does it (image attached below) may look better, however.


***


![Google Docs Define](https://github.com/muksaw/DefineWord/blob/main/images/Defineexample.PNG?raw=true)