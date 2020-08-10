1. Download the newest LTS version of Node.js.
2. Download an IDE or text editor that feeds your needs. (We recommend either Sublime Text, Visual Studio Code or Jetbrains WebStorm).
3. Get a [Google Maps API key](https://developers.google.com/maps/documentation/javascript/get-api-key) and enable the `Places` & `Directions` Libraries (If you don't have an API key).  
Create a file named `api_keys.ts` with the format like below and put it in the folder `~/src/app/3rdparty`.
```ts
export const keys = {
  google_maps: '[API key]'
}
```
4. Install the Angular CLI (globally)
```bash
npm install -g @angular/cli
```
5. Install the project dependencies
```bash
npm install
```
6. If you are using Sublime or VSCode run the command below. if you are using WebStorm, just press the play button in the IDE.
```bash
ng serve
```
7. You have to run the back end with the front end if you want to have the api to work in your front-end project.
8. The Front-end will run at `localhost:4200` and tries to communicate with the back-end API at `localhost:8080`.