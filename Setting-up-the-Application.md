Because the application is primarily written in Ruby, Windows users will need to first install Ruby onto their machines prior to cloning this repository onto it (i.e., Ruby should come as a pre-installed program for iOS users).  Not to worry though - those who need Ruby installed can install the said language on its [official homepage](https://www.ruby-lang.org/en/) (i.e., there should be a download button right smack in the middle of its homepage); simply follow the instructions that come with the installer and you should be set!  Otherwise, I've also gone ahead and listed out the necessary dependencies to configure for this project to function as expected:

| Dependency      | Purpose (of the Dependency)      |
| ------------- | ------------- |
| SQLitecloud | The database service used to log messages sent by the user and the chatbot |
| Gemini | The underlying AI model the chatbot is based off of|
| Sinatra | The application's framework |

If you are a collaborator of this project (i.e., either from SUTD's side of things and / or a newly-joined lab member who's now on this project), you should have also received an `.env` file containing important environment variables to be edited for your specific setup.  I will explain which values to change and how to change them for *your* specific setup in a table!

## SQLitecloud

| Environment Variable to Change | Purpose |
| - | - |
| `SQLITECLOUD_CONNECTION_STRING` | The connection string needed to be used to connect to your SQLitecloud database |
| `SQLITECLOUD_API_KEY` | The `apikey` value in the connection string - the string of numbers and characters after the `?apikey=` part of the connection string|
| `SQLITECLOUD_PROJECT_ID` | Another part of your connection string - this should appear at the beginning of your connection string in the following format `sqlitecloud://<project ID>.g2.sqlite.cloud:<rest of the connection string>...` |

First things first, head onto SQLitecloud's [official webpage](https://dashboard.sqlitecloud.io/) and create an account with them if you don't already have.  Then, perform the following:

1. Create a new project with the dark blue "Create Project" button on the upper right hand corner of the UI.  Ensure that your project is of the "free" type before giving it a name of your choice (e.g., I named mine `sic_conversations`)!
1. Click into the project that you've just created above - in it, create a new database with "Create Database" in the upper right hand corner.  Do also give your database an appropriate name (I named