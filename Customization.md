Actually, Lantern was created for secondary development, developer can do customization work for own web service which is based on this project.

## Settings

See [Customize Settings](https://github.com/cfsghost/lantern/wiki/Customize-Settings) for details.

## Database (Models)

You can modify the database schema to fit for purpose what you want. All of the schema files are store in the `./models` directory which contains `member`, `permissions` and `role` by default.

## Routes

You must make it divided into two groups of routes, **Restful APIs** and **Pages**. 

### Restful APIs
We usually put all of restful APIs in the `./routes` folder.

### Pages

For isomorphic application, React is doing the page rendering work on client-side and server-side with own route settings. The routes relates to page is set in `./src/js/routes.js`

## Library

`./lib` stores all common functions you might use in the development.

## Rendering

All of pages need to be rendered on server and client both are put in the `./src` directory. It includes `less`, `Images`, `JavaScript` and `Translations`.

The folder structure:
* js
* images
* less
* translations

### React
