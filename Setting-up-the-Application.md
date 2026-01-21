Because the application is primarily written in Ruby, Windows users will need to first install Ruby onto their machines prior to cloning this repository onto it (i.e., Ruby should come as a pre-installed program for iOS users).  Not to worry though - those who need Ruby installed can install the said language on its [official homepage](https://www.ruby-lang.org/en/) (i.e., there should be a download button right smack in the middle of its homepage); simply follow the instructions that come with the installer and you should be set!  Otherwise, I've also gone ahead and listed out the necessary dependencies to configure for this project to function as expected:

| Dependency      | Purpose (of the Dependency)      |
| ------------- | ------------- |
| SQLitecloud | The database service used to log messages sent by the user and the chatbot |
| Gemini | The underlying AI model the chatbot is based off of|
| Sinatra | The application's framework |

If you are a collaborator of this project (i.e., either from SUTD's side of things and / or a newly-joined lab member who's now on this project), you should have also received an `.env` file containing important environment variables to be edited for your specific setup.  I will explain which values to change and how to change them for *your* specific setup!

## 