## 🚀 Quick start

### 1. **🔒 Add your env variables.**

    ```shell
    #Add your environement variables in the `.env` following the `.env.sample`
    
    # Prismic settings
    PRISMIC_REPOSITORY_NAME=
    PRISMIC_ACCESS_TOKEN=

    # Website information
    WEBSITE_BASE_URL= # This is your website url
    WEBSITE_NAME= # This is your website name
    WEBSITE_DESCRIPTION= # This is a short description used in the manifest file
    WEBSITE_THEME_COLOR= # This is the theme color used as custom color for browser tabs
    ```

    If you don't have the Prismic environment variables yet, follow [the Prismic setup steps documented here](https://github.com/Estayparadox/prismic-gatsby-boilerplate/wiki/How-to-setup-Prismic).

### 2. **👨‍💻 Start developing.**

***Gatsby develop***

Compiles and serves a development build of your site that reflects your source code changes in the browser in real time.

    ```shell
    cd prismic-gatsby-boilerplate/
    npm run dev
    ```

It should run at http://localhost:8000/
GraphQL is available in Gatsby without a special install: a schema is automatically inferred and created when you run gatsby develop or gatsby build. When the site compiles, the data layer can be [explored](https://www.gatsbyjs.com/docs/how-to/querying-data/running-queries-with-graphiql/) at: http://localhost:8000/___graphql


***Gatsby clean / build / serve***

Delete the .cache and public directories. Should be run from the root of your project.
Compiles your site for production so it can be deployed.
Then serves the production build of your site for testing prior to deployment.

    ```shell
    cd prismic-gatsby-boilerplate/
    npm run start
    ```

It should run at http://localhost:9000/

## 🧐 What's inside?

A quick look at the top-level files and directories you'll see in a typical Gatsby project.

    .
    ├── node_modules
    ├── src
         ├── components # your components
         ├── images # local images
         ├── pages # your pages
         ├── schemas # your Prismic data schemas
         ├── shared # constants, styles, components
         ├── templates # the structures of your pages
    ├── .gitignore
    ├── .env.sample
    ├── .prettierignore
    ├── .prettierrc
    ├── gatsby-config.js
    ├── package.json
    └── README.md

`/node_modules`: This directory contains all of the modules of code that your project depends on (npm packages) are automatically installed.

`/src`: This directory will contain all of the code related to what you will see on the front-end of your site (what you see in the browser) such as your site header or a page template. src is a convention for “source code”.

`.gitignore`: This file tells git which files it should not track / not maintain a version history for.

`.prettierrc`: This is a configuration file for [Prettier](https://prettier.io/). Prettier is a tool to help keep the formatting of your code consistent.

`.prettierignore`: This file tells prettier which files it should not format.

`gatsby-config.js`: This is the main configuration file for a Gatsby site. This is where you can specify information about your site (metadata) like the site title and description, which Gatsby plugins you’d like to include, etc. (Check out the [config docs](https://www.gatsbyjs.org/docs/gatsby-config/) for more detail).

`package-lock.json` (See package.json below, first). This is an automatically generated file based on the exact versions of your npm dependencies that were installed for your project. (You won’t change this file directly).

`package.json`: A manifest file for Node.js projects, which includes things like metadata (the project’s name, author, etc). This manifest is how npm knows which packages to install for your project.

`README.md`: A text file containing useful reference information about your project.

## 🎓 Learning Gatsby

Looking for more guidance? Full documentation for Gatsby lives [on the website](https://www.gatsbyjs.org/). Here are some places to start:

For most developers, it's recommended to start with the [in-depth tutorial for creating a site with Gatsby](https://www.gatsbyjs.org/tutorial/). It starts with zero assumptions about your level of ability and walks through every step of the process.

To dive straight into code samples, head [to the documentation](https://www.gatsbyjs.org/docs/). In particular, check out the Guides, API Reference, and Advanced Tutorials sections in the sidebar.