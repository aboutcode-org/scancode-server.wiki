Building Scancode Server
 
THE PROPOSAL

Ranvir’s Plan

About the proposal
Title: Building a web app for online code base scanning 

An overview:

This project is based on the building a web app that can take the user input of the plain-text code or it can take the input as the URL from where the code can be downloaded into the proper directories. 

Once the user enters the information, the automating scripts will get the code. Further, the scancode library can be used to analyse the user code. Finally, the analysed information will be stored in the database. The data exchange between the scancode and the web app is done using ABCD format as specified by the scancode documentation.

Detailed description:
We are going to build a simple web app that will ask the user either to type the plain-text code or for the URL where the code that the user wants to scan is present. When the user clicks on submit button we will apply our algorithms/validations to check whether the URL provided/plain-text code provided is correct or not. We will also check whether the files are present in the given URL or not.
We will have to make sure that only the authenticated user is allowed to run the scans. We can use OAuth for this purpose. Allowing the authentication through GitHub and Google is the least that should exist.
Tests: 
These are a few tests that are going to happen before the scan is really going to start.
Check if URL is correct or not.
Check if some other user have made the request for same code.
After passing all the tests and validations we will go forward and run a progress bar on the browser screen to show that the scan has been started. In the backend, we can apply bash commands that will get the code from the given URL. We can use wget here. After that, the code will get downloaded in a directory. Finally, we will run the JSON bash command to get the results in JSON and save them in a file. 
We will then have to parse the JSON output produced so that we can save the output in the ABC Data format, as specified by the Aboutcode. After the completion of the scan, the user will be notified that the scans have been completed. As the time taken for the process is large we can use email server to send the email to the user telling them that the scans have been completed.
Along with this, we can also ask the user to upload files from his/her system. To save the server space we have to limit the upload size. We can also ask for paid services if they want to increase the space they can upload in one go.
Procedure:
First of all, during the community Bonding period, I will try to learn the existing code and put efforts to handle as many issues as possible to learn the code base quickly.
Creating the models in the format the data for the scans made by different users is going to be saved.(2-weeks)

A sample for the models is here:

class info_of_code(models.Model):
    code_id = models.AutoField(
        primary_key = True,
        verbose_name = "ID of codebase"
    )
    code_url = models.CharField(
        verbose_name = "URL", 
        max_length = 100
    )
    size_of_code = models.IntegerField(
        verbose_name = "Code Size in MB"
    )
    number_of_files = models.IntegerField(
        verbose_name = "Total number of files in codebase"
    )
    #... Some other information about code.

class scanned_results(models.Model):
    code_id = models.ForeignKey(
        info_of_code,
        on_delete = models.CASCADE
    )
    time_taken = models.IntegerField(
        verbose_name = "Time taken in seconds"
    )
    errors_detected = models.IntegerField(
        verbose_name = "Number of errors detected"
    )
    files_scanned = models.IntegerField(
        verbose_name = "Total number of files scanned"
    )

# We can use code_id and files_scanned
# to get exactly same amount of results 
# as there are in the a codebase
class scanned_info(models.Model):
    code_id = models.ForeignKey(
        verbose_name = "info_of_code",
        on_delete = models.CASCADE    
    )  
    file_name = models.CharField(
        verbose_name = "File name"
    )
    # and some other information about code.


Taking the feedback from the community on the structure of models and handling (1-week).
Serializing the data set that is saved in the models.(1-week)
After serializing the models will be converted into corresponding JSON formats.
Creating views for the serialized data in the way we want to show it for different people according to the authentication.(4-weeks)
If we will be using the user logins than the scan results must be shown to the main user who asked for the scan. This part can be controlled by using the USERID as discussed in the models. The different views are explained with much details in next section.
Creating the templates with good HTML UI. (3-weeks)


The following page can be the home page of the scancode website. The main components to the homepage are:
Header:
The homepage starts with a fixed header. On left there is space for the logo or the name of the website. On the right corner we get the options to LOGIN and SIGNUP.  
A quote:
A quote that describe what we are trying to achieve using this website. 
Buttons:
These buttons are the main action buttons for the user. For now we can add three options and later on we can add another option for the user who can choose a list. The three main options for now can be:
Scan from a URL.
Upload files from the PC.
Write your code.
There is a separate line of action when user chooses a different option.
Footer: 
The page ends with a footer which will contain the copyright notice and the name of the parent company along with some reference to the important information. 

Now this page will be opened if the user clicks on the scan an URL button. Most of the part will remain same. The only change that will come is in the centre where there will be a input box and label on the left saying: Enter the URL. Finally there is an option to submit the code. 

This page will be opened when the user clicks on the button saying UPLOAD files from local. Once user selects the directories and clicks on the submit button, a progress bar will start and files will start uploading to the server.
For the third part we will add a text-editor where the user can enter or paste the code. When the user submits the code, we can add a feature to represent the different part of code with different colors is a good option. We can represent the author and licence information with some different colors that differentiate it from the other part of code.
Writing and defining JavaScript to make the validations and finally writing CSS to make the views responsive. (2-weeks)
We will use bootstrap for the responsiveness. 
Documenting whole of the code written after each step. (1-week)
Testing.(till the end)
 
**Raju’s plan**
**Proposal**
Title : Building ScanCode live scan server

An Overview :
Building a project which uses ScanCode as a library in a web and REST API application that allows you to scan code on demand by entering a URL and then store the scan results. Travis or Github integration to scan on commit with webhooks. Including the  feature to scan based on a received tweet of similar IRC or IM integration.



Goals
Building a project (a web application) which uses ScanCode as a library in a web and REST API application that allows you to scan code on demand by entering a URL and then store the scan results.
Improved validation techniques for URL validation.
Analysis of dependencies.
Improving performance for scanning of larger codebases.
New and improved license and detection rules..
Enhanced HTML app UI which is responsive.
Adding support for composite license
Including the  feature to scan based on a received tweet of similar IRC or IM integration.
Set up Travis CI for running tests and deploying the app.
Detailed Explanation
A django based web application which will receive an URL and scan the code using the REST API’s. The result would be provided in the form of a ABCD format as specified by the AboutCode documentation and the following results would be saved in the ORM’s. The app would be provided with the push/tag webhooks for scanning the push codes and basically providing  Github Integration to the app. Including the  feature to scan based on a received tweet of similar IRC or IM integration.



Proposed Models - 

The ‘User’ model would be inherited from the Django administration which would be helpful for authentication and user profile which would have the users scan history.
The ‘UserInfo’ model would have the users scan history.


class UserInfo(models.Model):

   def __str__(self):
       return self.user.username

   user = models.OneToOneField(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
   age = models.PositiveIntegerField(default=0)
   total_files_scanned = models.PositiveIntegerField(default=0)


@receiver(post_save, sender=settings.AUTH_USER_MODEL)
def create_auth_token(sender, instance=None, created=False, **kwargs):
   if created:
       Token.objects.create(user=instance)


class codebase(models.Model):

   def __str__(self):
       return self.url

   user = models.OneToOneField(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
   url = models.CharField(max_length=3000)
   file_number = models.IntegerField(null=True, blank=True)
   codebase_size = models.IntegerField(null=True, blank=True,default=0)


class results(models.Model):

   def __str__(self):
       return self.total_errors

   codebase = models.ForeignKey(codebase)
   scanned_files = models.IntegerField(null=True,blank=True,default=0)
   total_errors = models.IntegerField(null=True,blank=True,default=0)
   scan_time = models.IntegerField(null=True, blank=True, default=0)
   scan_info = models.CharField(max_length=3000)



class file_scanned_info(models.Model):

   def __str__(self):
       return str(self.user_one) +'-' + str(self.user_two)

   codebase = models.ForeignKey(codebase)
   file_name = models.CharField(max_length=3000)
   file_scanned_info = models.CharField(max_length=3000)


class license_and_copyrights(models.Model):

   def __str__(self):
       return str(self.license_name.count())

   file_scanned_info = models.ForeignKey(file_scanned_info)
   license_name = models.CharField(max_length=3000)
   license_info = models.CharField(max_length=3000)





Views

A REST API would be written which would take in the request of a URL and return the JSON of the scanned results and the following results would be saved in the ORM’s.
A view to review where in the code a license or copyright was found would be achieved by the ‘license_and_copyrights(models.Model)’ model .

Template

A minimalistic responsive UI would be designed for accepting in the URL and to display the scanned result.
A view to review where in the code a license or copyright.


The app would be provided with the push/tag webhooks for scanning the push codes and basically providing  Github Integration to the app. Including the  feature to scan based on a received tweet of similar IRC or IM integration.








Timeline

Community Bonding (May 05 - May 29)
May 05 - May 09 05

Document schema for the scan code server

May 09 - May 14 06
Configure models.py for the decided schema

May 14 - May 19 07
Configure templates

May 19 - May 25 07
*Attending the PyCon 2017 Portland, Oregon

May 26 - May 28 03
Set up Travis-CI
Coding (May 30 - Aug 21)

May 27 - Jun 13 18
Create API endpoints

Jun 14 - Jun 15 02
Working on views 

Jun 16 - Jun 16 01
Write API documentation

Jun 17 - Jun 18 02
Write tests

Jun 19 - Jul 08 20
Create web app to display statistics of scanned codes of a user

Evaluation 1 (Jun 26 - Jun 30)

Jul 09 - Jul 10 02
Improve API

Jul 11 - Jul 22 12
Including the  feature to scan based on a received tweet of similar IRC or IM integration

Jul 23 - Jul 24 02
Write tests

Evaluation 2 (Jul 24 - Jul 28)
Jul 25 - Jul 26 02

Work on Integration of IRC
Jul 27 - Jul 27 01

Write API documentation
Jul 28 - Aug 02 06

Update web app to use this API
Aug 03 - Aug 19 17

Fix bugs and write tests
Aug 20 - Aug 21 02

Write project documentation
Final Submission


**Common plan**


Goals

* Create a backend server in Django to run ScanCode.

* Add helpful features to ScanCode server and implement storage.

* Create GitHub integration feature in the server.

* *Create Twitter bot to scan code and return result.

* *Create Slack bot to scan code and return result.

* Create a nice website for the project.


 The starred goals could be carried out if there are no time constarints.


