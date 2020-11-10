**Project is explained in detail :**

* Step 1 : Sign in to Google Cloud Console and create a new project. You will be provided with a unique Project_ID.


![https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_2.png](https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_2.png)


* Step 2 : Activate Google Cloud Shell and run the following command to confirm your authentication -

           **_gcloud auth list_** // shows the active account whose credentials have been obtained.

           **_gcloud config list project_** // shows the Project_ID and active configuration. 


* Step 3 : Next step is to confirm Java environment for the exercise.


* Step 4 : Next we must Enable Vision API either from cloud console or cloud shell.
From the Cloud Console, go to API Manager and select, "Library." Then search and select Vision API.


![https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_3.png](https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_3.png)


Now Enable Vision API.


![https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_4.png](https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_4.png)

* Step 5 : Now we have to authorize API requests. We can use gcloud commands in cloud shell. First you will set an environment variable with your PROJECT_ID using - 

$ export PROJECT_ID=$(gcloud config get-value core/project)

Next, we need to create a new service account to access the Vision API by using:

$ gcloud iam service-accounts create saas-exercise-vision

Next, we create the private key credentials that our code will use to log in as our new service account. Create these credentials and save it as JSON file. To create service account, navigate to credentials -> Service Accounts -> Create Service account.

![https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_5.png](https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_5.png)



* Step 6 : Created new project (saas-exercise)  in Eclipse using Google App Engine plugin. 

* Step 7 : Included Cloud vision dependency in the project.

* Step 8 : Implemented image Upload functionality using BlobStore.

* Step 9: Integrated with Vision API to analyze the image, retrieve labels and display them in a HTML view.

* Step 10: Configure environment variable GOOGLE_APPLICATION_CREDENTIALS with the service account credentials JSON.

* Step 11: Run the application locally.

* Step 12 : Deploy the app to locally.

![https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_10.png](https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_10.png)



