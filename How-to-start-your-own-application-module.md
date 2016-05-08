1 Create a folder with your module's name in **AppModules** directory 
      inside there should be three directories 
+ controllers: 
    contains controller .js file eg. **BlogController.js**, with this naming convention the controller name starts with a capital letter then **Controller.js**
+ views:
    an assets directory to hold ur css and images, all your html andgular templates -in camelToe-, and your angular app code eg. **blogApp.js**, also in camelToe
+ models:
    contains your module models eg. **Blog.js**, the singular entity name starting with a capital letter


2 Linking your module to the main application, in order for incoming requests to reach your application, and be able to connect to the application database these connections are crucial 
+ in root directory:
    **routes.js** add a line to tell the application which controller to handle a specific url is request eg. 
    `'blogs': require('./AppModules/Blog/controllers/BlogController')`
+ in root directory:
    **models_index.js** add a line to make your model accessible throughout the application eg. 
    `Blog: require('./AppModules/Blog/models/Blog')`
+ in root directory:
    **/public/js/mainApp.js** add your angular application name to the angular module dependency ( eg. first line of the file add **'blogApp'** to the dependency array), also if you need to make use of angular routing, your client side route url, argument, html template and handler controller should be added to the end of the route provider eg. 
`    $routeProvider.when(....).when('/blog/:blogId', { templateUrl: '/partials/Blog/blog.html', controller: 'blogController' });` 

3 if you want to add a node module modify the **package.json** file then npm install

4 bootstrap is allready included and referenced in the application along with jquery and angularjs so just start coding no need to include them or link them

for more details check the METBlog application there is an example to every possible link (linking between application parts) , to the implementation of the CRUD functionalities (in the controllers) , calling the backend CRUD APIs from angular and even creating models 