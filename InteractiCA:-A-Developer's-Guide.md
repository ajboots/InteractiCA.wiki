This guide details how to setup, run, and continue to develop parts of InteractiCA.

Looking for something specific? Navigate through the different sections below:

- [Setting Up Your Development Environment](#setting-up-your-development-environment)
- [Running InteractiCA](#running-interactica)
- [InteractiCA Project Structure](#interactica-project-structure)
- [Creating New Pages](#creating-new-pages)
- [Creating New P5JS Sketches](#creating-new-p5js-sketches)

## Setting Up Your Development Environment

In order to set up InteractiCA for development, first clone the main branch of this GitHub repository on your local computer. This will get you set up with the correct [Project Structure](#interactica-project-structure) required for developing. Once you have this installed, open this folder in the IDE or text editor of your choice ([Visual Studio Code](https://code.visualstudio.com/) is a good option).

After you have the project up and running, you will also want a terminal window to run commands necessary for developing InteractiCA. In VS Code, you can make a new terminal window by navigating to Terminal > New Terminal Window. Change directories to the directory containing the Git Repo you cloned.

Finally, if you do not already, make sure you have [NodeJS](https://nodejs.org/en), a server environment for JavaScript, installed on your computer. This will be simply provide ease-of-use developing locally.

## Running InteractiCA

Running InteractiCA for the first time, you will want to first run the following command:

`npm install`

This will install all relevant packages needed for the project. You will only need to do this immediately after you have cloned the project. Now, you can run:

`npm start`

The server will now be started and hosted on your local computer using port 3000. Now, navigate to your web browser and go to [localhost:3000](localhost:3000). You should now see the home page of InteractiCA!

## InteractiCA Project Structure

InteractiCA is organized into directories with relevant files. The most important of these is the `docs` directory. This directory contains all files used for deploying the final site, and this is what is read by GitHub pages to determine what to serve and where to serve it. However, when developing, we have used npm, a part of NodeJS, to serve content (along with a package called Express, this should be automatically installed for you with `npm install`).

### Configuring NodeJS

The main configuration for how the server is run is within the file `server.js`. This gives an overview of the different `GET` endpoints that can be accessed and which file they should serve. Note again that this is used for *development only*. This is an artifact of our project development, but does allow for ease-of-use in development. If you want to [add a new page](#creating-new-pages) in development, you will want to add a new route to this file.

The other file for configuration is the `package.json` file. This outlines important information for the project, including its name, and defines the script necessary for running the project. You should not need to change this file.

### Navigating the `docs` Directory

Within the docs directory you will find relevant html files and directories for:

- `js`: contains all JavaScript files. Includes folders by lesson.
- `css`: contains all CSS files. CSS is broken up by lesson.
- `images`: contains all images (favicon, gifs, etc).

Other than these directories, the remaining information is the file structure served by GitHub pages. `html` files are pages to be served, and directories represent file paths under the path `https://ajboots.github.io/InteractiCA/`. For example the `index.html` file under the `1D-Automata` directory is served at `https://ajboots.github.io/InteractiCA/1D-Automata/`.

## Creating New Pages

To create a new page, simply add a new `html` file in the place you want the page to be served within the `docs` directory. We recommend that you use one of the existing pages in InteractiCA as a template for adding this page, since many of the elements are common between pages (like the navigation bar).

Next, you will want to serve that page in your local development environment. Simply add a new `app.get()` call in `server.js`, just like those already there. For example, the following serves the file `further-discovery.html` at `http://localhost:3000/InteractiCA/further-discovery`.

```
app.get('/InteractiCA/further-discovery', (req, res) => {

	res.sendFile(html_path + 'further-discovery.html');

});
```

## Creating New P5JS Sketches

You may notice that our project has both integrated P5JS Sketches and those hosted on CodeSandbox. Towards the end of the project, we decided that we wanted to move towards integrated sketches, since they have significantly less overhead in loading and look cleaner (though originally we planned to allow modification of source code in our lessons).

To add a new integrated P5JS sketch, first add the relevant file to contain that sketch. We recommend that you add this file into `/InteractiCA/docs/js/sketches`, for consistency. You have use one of the other sketches as a template for creating this file. Overall, you will need to create a function within the file acting as the sketch and a line `var  {name} = new  p5({sketch-object}, {css-container-id});`, replacing the relevant information within the curly brackets.

Finally, you can add the relevant imports to the top of the html file corresponding to the page you want to add this sketch to:

- `<script  src="https://cdn.jsdelivr.net/npm/p5@1.6.0/lib/p5.js"></script>  <!-- for p5.js library-->`  
- `<script  src="../js/sketches/{your-sketch-file-name}"></script>`