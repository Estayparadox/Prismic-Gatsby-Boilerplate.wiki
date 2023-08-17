## 🚀 Quick start

Deploy this starter with one click on [Netlify](https://app.netlify.com/signup) by creating your account and connect your repository:

[<img src="https://www.netlify.com/img/deploy/button.svg" alt="Deploy to Netlify" />](https://app.netlify.com/start/deploy?repository=https://github.com/gatsbyjs/gatsby-starter-default)

### 1. **Connect your repository**

   Connect your Github repository when creating your Netlify project
    

<img width="700" alt="connect github" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/4ee28e4d-b873-4b87-bfd8-41f8b03dd5df">


### 2. **Add your environment variables**

<img width="700" alt="create env" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/866fc371-6029-4bc5-8818-713c645618cf">


   Make sure you have all the following variables. 
    If you don't have your Prismic secrets yet, you can follow [the Prismic setup steps documented here](https://github.com/Estayparadox/prismic-gatsby-boilerplate/wiki/How-to-setup-Prismic).

<img width="700" alt="env variables" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/a48d7160-eb8e-4781-8bc5-d3b8567d165f">


### 3. **Build commands**

   Define your build command as follow:

<img width="700" alt="Capture d’écran 2023-08-17 à 16 58 38" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/be90fceb-96df-4505-8f14-38db66564d6c">


### 4. ***Create a Webhook (optional)***

  In order to trigger a deployment every time you update your content on Prismic, you need to create a webhook. To do so, create one in the continuous deployment section.

<img width="700" alt="create webhook" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/c368834e-7fe8-4c2a-9593-549afd1f7f76">


<img width="700" alt="webhook" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/310e7af0-629d-46d6-abc1-ac9eb1309c7b">


  You can name it "Prismic" and copy the generated url then paste it on Prismic in the webhook section.

<img width="700" alt="Capture d’écran 2023-08-17 à 17 02 42" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/4b71b723-6648-434c-9ea8-2ca54314ea7f">


  If it's correctly connected, once you click on the trigger button, a deployment should start on Netlify and you should get a 200 status code in the Prismic webhook logs.

<img width="700" alt="Prismic webhook" src="https://github.com/Estayparadox/prismic-gatsby-boilerplate/assets/19834789/7da215cc-acf4-45fe-8cdb-0667038172bb">


