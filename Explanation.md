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

Next, we create the private key credentials that our code will use to log in as our new service account. Create these credentials and save it as JSON file ~/key.json by using the following command:

$ gcloud iam service-accounts keys create ~/key.json

--iam-account saas-exercise-vision@$(saas-exercise-1).iam.gserviceaccount.com


![https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_5.png](https://github.com/rinypanoop/saas-exercise/blob/main/screenshots/saas_5.png)



* Step 6 : We created the project in Eclipse using Java and later included the Vision API to this

