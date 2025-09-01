# Set up local environment
 * Create jammming folder for project `mkdir jammming`
* Locate folder using Git Bash `cd jammming`
* Check node version `node -v` and npm version `npm -v`
> Node v22.17.1
> npm v10.9.2
*  Boilerplate setup with vite `npm create vite@latest jammming -- --template react`
*  Initialize app `cd jammming` `npm install` `npm run dev`
* Resources:
> https://www.codecademy.com/paths/build-web-apps-with-react/tracks/bwa-intro-to-react/modules/ravenous-part-one/articles/how-to-create-a-react-app
> https://www.codecademy.com/projects/practice/create-prj-components

# Import and set up React Router DOM
* `npm install`
* `npm install --save react-router-dom@6` on the command line - v6 for educational purposes
* Imports: `import { RouterProvider, createBrowserRouter, createRoutesFromElements, Route } from 'react-router-dom';` --> createRoutesFromElements to use router with JSX.

# Dependencies
* Check json.package and json.package.lock files

# Set up React Dev Tools
* Use Chrome dev tools - components and profiler
* To see the elements within a component go to - Components > Settings > Component > Disable filter: Type equals DOM nodes)
* Resources:
> https://react.dev/learn/react-developer-tools
> https://www.codecademy.com/paths/web-development/tracks/front-end-applications-with-react/modules/react-development-setup-and-ravenous-part-1/informationals/ready-react-developer-tools

# Set up Git versioning / Github repository
* Create Git repository `git init`
* Sync remote origin for Github repository `git remote add origin https://github.com/georgemals92/jammming`
* Resources: 
> https://education.github.com/git-cheat-sheet-education.pdf
