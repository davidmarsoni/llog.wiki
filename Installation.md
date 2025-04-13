# :computer: Installation

To be able to start and install the project, you will have to  follow the main readme file of the project. This file will explain how to install the project and how to run it on your local machine.

[https://github.com/davidmarsoni/llog](https://github.com/davidmarsoni/llog)

## :cloud: Setup of the cloud part

The folowing section is a futher explanation of the setup of the cloud part of the project. This part is going more deeply into the step neededt to setup the google cloud part of the project.

### :bucket: Create a google cloud storage bucket

To be able to have a working project you will need to setup a google cloud storage bucket. This bucket will be used to store the files that you will upload to the project.

To do this you will have to follow the steps below:

1. First you need to select the google project that you want to use. You can do this by going to the [Google Cloud Console](https://console.cloud.google.com/). then you can click on the project name and choose the project that you want to use.

    ![Google cloud choose project](img/google-cloud-choose-project.png)

    If you don't have a project you can create one by clicking on the `New project` button and follow the steps to create a new project.

2. Once you have select your project you need to search for the cloud storage on the search bar then click on `create bucket`.

    ![Google cloud create bucket](img/google-cloud-create-bucket.png)

3. Follow the steps to create the bucket. You can choose the name of the bucket that you want to use. The name of the bucket must be unique across all google cloud projects. You can choose any name that you want to use.

4. Once you have created the bucket you will be able to go on the bucket page and see all the files that you have uploaded to the bucket.

    ![Google cloud bucket view](img/google-cloud-bucket-view.png)

## :key: create a service account

To be able to use the google cloud bucket when you will deploy your project you need to setup a service account that will be used to access the bucket. To do this you will have to follow the steps below:

1. create your service account by running the command below in your terminal.

```bash
# Grant Storage Object Admin role (for managing objects in buckets)
gcloud projects add-iam-policy-binding your-project-id \
  --member="serviceAccount:flask-app-sa@your-project-id.iam.gserviceaccount.com" \
  --role="roles/storage.objectAdmin"

# Grant Storage Admin role (for managing buckets)
gcloud projects add-iam-policy-binding your-project-id \
  --member="serviceAccount:flask-app-sa@your-project-id.iam.gserviceaccount.com" \
  --role="roles/storage.admin"

# Grant service account user role to yourself
gcloud iam service-accounts add-iam-policy-binding \
  flask-app-sa@your-project-id.iam.gserviceaccount.com \
  --member="user:your-email" \
  --role="roles/iam.serviceAccountUser"
```
N.B: you will need to have the google cloud sdk installed on your machine to be able to run the command above.

Then you will have to create the credentials for the service account. To do this you can follow the steps below of the link below:

[Google cloud create service account](https://developers.google.com/workspace/guides/create-credentials#create_credentials_for_a_service_account)

Once created you will have to download the json file that contains the credentials of the service account. This file will be used to authenticate the service account when you will deploy your project. you must put this file in the root of the project and rename it to `credentials.json`.
