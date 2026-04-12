To transcribe speech from the Discord voice channel, the application uses **Google Cloud Speech-to-Text**.

 - For **v1**, an API key is enough.  
 - For **v2**, a service account is required.

We recommend **v2** because the speech recognition quality is significantly better.

---

# Enable the API for your project

<img width="533" height="273" alt="image" src="https://github.com/user-attachments/assets/d809d456-69f6-4ba7-b5a0-915f5afea37c" />

If you have not already created a project, create one now.

After that go to: https://console.cloud.google.com/speech/overview

And enable the API for the project.

---

# Speech-to-Text v1

<img width="879" height="232" alt="image" src="https://github.com/user-attachments/assets/581ac7e5-2ed3-4664-b25d-db374e47287b" />

Go to:  
https://console.cloud.google.com/apis/credentials

Create a new project or choose an existing one.

<img width="1134" height="419" alt="image" src="https://github.com/user-attachments/assets/535546de-2eec-4941-86a5-ed86f0295068" />

Then press **Create Credentials** $\rightarrow$ **API Key**.

<img width="722" height="727" alt="image" src="https://github.com/user-attachments/assets/e06f5cdf-c4e7-4867-b2eb-9c0514b8862a" />

Set the API restriction to **Cloud Speech-to-Text API**.

After the API key has been created, copy it into the application settings.

- In the program settings, use it as your Google Speech-to-Text API key
- Or, in a `.env` file, use:

```env
GOOGLE_STT_SPEECH_BACKEND=v1
GOOGLE_STT_API_KEY=your_api_key_here
```

---

# Speech-to-Text v2

<img width="852" height="565" alt="image" src="https://github.com/user-attachments/assets/e7d3b598-eb39-4a54-a7ce-066b18d14ea1" />

Speech-to-Text v2 uses a **service account** instead of an API key.

<img width="1136" height="413" alt="image" src="https://github.com/user-attachments/assets/bfb3cc01-cb19-4ae1-94cd-5baacdc1937a" />

First, create a service account and give it a name.

<img width="677" height="495" alt="image" src="https://github.com/user-attachments/assets/d3ef4d14-e455-4c9e-a28d-59ca27aec9ec" />

Press **Create and Continue** and grant it the role **Cloud Speech Client**.

<img width="617" height="523" alt="image" src="https://github.com/user-attachments/assets/57ec29cf-fb2b-4af4-bfc0-e16d0ff01aba" />

Then press **Done**.

<img width="746" height="342" alt="image" src="https://github.com/user-attachments/assets/57ce2b2d-af90-4fa6-9f78-68c05fd23bb7" />

Click the newly created service account to open its details.

Go to the **Keys** tab.

<img width="776" height="366" alt="image" src="https://github.com/user-attachments/assets/f1bd9c47-cb17-412a-9278-68ca4f6a1e85" />

Press **Add Key** $\rightarrow$ **Create new key**.

<img width="721" height="442" alt="image" src="https://github.com/user-attachments/assets/3c6e1a08-59fe-4ff5-bfea-9c2597c16363" />

When creating the private key, choose **JSON** as the key type and press **Create**.

This will download the JSON credentials file used for authentication, save it in a secure place.

## Get the project ID

<img width="1017" height="638" alt="image" src="https://github.com/user-attachments/assets/0cf6ed52-63ee-402c-81f0-89225955f610" />

Copy the **Project ID** from the project selection dialog in Google Cloud.

## Configure the application

You now have:

- the `service-account.json` file
- the Google Cloud project ID

You can now configure Speech-to-Text v2 in the application UI or in a `.env` file.

`GOOGLE_STT_LOCATION` should be either `eu` or `na`.

```env
GOOGLE_STT_SPEECH_BACKEND=v2
GOOGLE_APPLICATION_CREDENTIALS=C:\path\to\service-account.json
GOOGLE_STT_PROJECT_ID=your_gcp_project_id_here
GOOGLE_STT_LOCATION=eu
```

---

You now have the credentials needed for Google Cloud Speech-to-Text.

For best recognition quality, use **Speech-to-Text v2**.

---