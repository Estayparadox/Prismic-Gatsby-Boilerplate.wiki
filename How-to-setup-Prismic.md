Add and manage your content easily with Prismic by creating an account [here](https://prismic.io)!

## 1. **🚀 Create your project.**

  On Prismic, create a new project and select the Gatsby as the technology used in the codebase.

<img width="700" alt="Capture d’écran 2023-08-17 à 17 15 38" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/c83a1124-595b-4b32-a728-54eb86231c7d">


## 2. **📑 Add your first document type.**

  Create your first document type and name it `homepage`. To quickly get through the page creation, copy the entire content of the `src/schemas/homepage.json` file in the JSON editor side panel then save it.

<img width="700" alt="Copy json" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/025cb3f0-21d3-4ffd-90ef-c114b35f0381">

## 3. **🖋️ Add your homepage content.**

  Navigate through the `Documents` section and create your first document. It should be a `homepage` document as you previously created its document type. Then you can add some content in the empty fields. Once it's done, you can save and publish your changes.

<img width="700" alt="Capture d’écran 2023-08-17 à 17 25 10" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/37d24cb7-6d11-48da-b521-0c1c6859dd17">


## 4. **🔒 Create the API secrets.**

  In order to be able to query your content from the front-end of your app you'll need the Prismic secrets of your project. To create them, navigate to the `API and Security` section and generate an access token by adding the name of your application name (no need to add a Callback URL) then click on the `Add this application` button.

<img width="700" alt="create Prismic secrets" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/ab7ee306-53dc-4fd0-990d-383b397771ee">

  You should now have a permanent access token. Copy it and past it in your `.env` file for the `PRISMIC_ACCESS_TOKEN` key. Don't forget to also add the `PRISMIC_REPOSITORY_NAME` in your .env too.

  If you already have (or haven't) created your Netlify account and connected your Github project, you can also add these environment variables following [this documentation](https://github.com/Estayparadox/prismic-gatsby-boilerplate/wiki/How-to-setup-Netlify).
