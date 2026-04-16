For multi-turn character conversation you need a Gemini API key.

# API Key

<img width="877" height="111" alt="image" src="https://github.com/user-attachments/assets/130d38fd-045a-444e-b0ab-64e7dc07b7c8" />

To use Google GenAI, you need an API key.

You can create one either through **Google AI Studio** or **Google Cloud**.

## Google AI Studio

Go to:  
https://aistudio.google.com/api-keys

<img width="338" height="118" alt="image" src="https://github.com/user-attachments/assets/ec663ba4-1f5b-4b81-921e-739384b97d85" />

Click **Create API Key**.

<img width="481" height="247" alt="image" src="https://github.com/user-attachments/assets/07d4faa8-c8bc-41a4-907b-9b0b1314375e" />

Press Create key and Copy the API key into the application settings.

- In the program settings, use it as your Google GenAI API key
- Or, in a `.env` file, use:

```env
GOOGLE_GEMINI_API_KEY=your_api_key_here
```

## Google Cloud

If you have not already created a project, create one now.

After that go to: https://console.cloud.google.com/marketplace/product/google/generativelanguage.googleapis.com

<img width="780" height="280" alt="image" src="https://github.com/user-attachments/assets/e3a416e1-1d1b-4083-b042-0842a95312fe" />

And enable the API for the project.

Then go to:  
https://console.cloud.google.com/apis/credentials

Create a new project or choose an existing one.

<img width="1134" height="419" alt="image" src="https://github.com/user-attachments/assets/535546de-2eec-4941-86a5-ed86f0295068" />

Then press **Create Credentials** $\rightarrow$ **API Key**.

<img width="730" height="713" alt="image" src="https://github.com/user-attachments/assets/1a5a42be-552d-472b-8499-1a5c1328cf62" />

When creating the key:

- enable **Authenticate API calls through a service account**
- set **API restrictions** to **Gemini API**

If you do not already have a service account, create one first. It does not need any special configuration for this use case.

After the API key has been created, copy it into the application settings.

- In the program settings, use it as your Google GenAI API key
- Or, in a `.env` file, use:

```env
GOOGLE_GEMINI_API_KEY=your_api_key_here
```

---

You now have the Google GenAI API key needed by the application.

---