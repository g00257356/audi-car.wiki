
This year I had to make a Single Page Application which had to have the CRUD functionality.
For this I needed a client, server, and a database to store all of my info, and have them talking HTTP end to end to each other.  MongoDB is a bn SQL document database with the scalability and flexibility that you want with the querying and indexing that you need.  Express, a web server built on Node.js, formed the middle tier, or the web server.  Angular, a JavaScript frontend MVC framework and NodeJs, a server-side JavaScript runtime environment.  I based mine around an AUDI car dealership, with all the CRUD working, you can create, read, update and delete 'Cars In Stock'.  This is done in a form format with different fields.

Here a snippet of code on the create page, its where you enter he model field of the car form.

<mat-card>
  <form (submit)="onAddaudi(audiForm)" #audiForm="ngForm">
    <mat-form-field>
      <input
        matInput
        type="text"
        name="model"
        ngModel
        required
        placeholder="Enter a car model"
        #model="ngModel">
      <mat-error *ngIf="model.invalid">Please enter a car model.</mat-error>
    </mat-form-field>

I kept the style simple, just a nice Audi car and an Audi image. With the form style underneath.

Some more code used:

Importing Audi logo, all images were stored in assets folder.  <img class="audi-logo" src="/assets/audi.png">

Here is where i connected the MongoDB and the server in the server.js file, I also set the strings in which I wanted to 
use.      

var mongoose = require('mongoose');
var mongoDB = 'mongodb://bg:db12345@ds211774.mlab.com:11774/bg';

mongoose.connect(mongoDB);

var Schema = mongoose.Schema;
var audiSchema = new Schema({
    model: String,
    colour: String,
    condition: String,
    mileage: String

Altogether I enjoyed completing this project and have a much bettter understanding about this type of application works along effective HTTP is.
