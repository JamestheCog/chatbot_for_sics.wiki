<p align = "center">
<img src = "https://drive.google.com/uc?export=view&id=1SzcqkL8D5Apb0mp8AOvF9eHAEY0S_ihw" align = "center"/>
</p>

If you recall from the [Setting Up the Application] page of this wiki, this project has numerous dependencies in and outside of Ruby's gem ecosystem.  However, the one thing I did not discuss over there (that I will here) is how the different components of the application work with one another to make the application what it currently is as of the time of writing - hence the above diagram!  Long story short:

1. **Application**: this is a web application built with Sinatra (i.e., Ruby) and hosted on Render.  It's also the only outward-facing component in the diagram - the only part caregivers and the rest of the internet will see should they chance across the application!
1. **Database**: this component serves to log any sent messages - either by the chatbot or the user.
1. **Gemini**: this is the underlying AI model (i.e., Google's [Gemini-2.5-Flash](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/2-5-flash)) that the entire chatbot depends on to be able to communicate with users.
1. **MailerSend**: this is the mail sending service that will be used to send conversations to the specified email address (in the `.env` file) for a particular day.
1. **Cronjob**: the only component of the application not previously mentioned in the wiki's other pages; this Cronjob prevents the chatbot from experiencing cold starts (i.e., Render spins down applications that have been inactive for 15 minutes), the database from becoming inactive (i.e., free SQLitecloud databases take a nap after 12 hours' worth of inactivity), and also ensures that that MailerSend point above is executed.

Each and every time that a user accesses the webpage and enters a message, the following happens:

1. The message is logged in the database via a helper function in the source code responsible for handling all message uploads.  
1. The message is then sent off to Gemini's servers through a hyper-specific JSON payload.  In doing so, the prompt (i.e., `base_bot_prompt.txt`) is also decoded and sent as part of the said payload to Gemini's servers.
1. The response from Gemini is then acquired before being extracted into a more appropriate (and simpler) JSON object for downstream
1. The said response is then logged in the database via the same helper function again
1. The response is then displayed to the user on the application's front-end.  

Otherwise, do note that the application is capable of internally tracking users' message history (via a user-defined class `MessageLogger`) - however, this does *not* include small image uploads (i.e., less than four kilobytes); mostly text for now!