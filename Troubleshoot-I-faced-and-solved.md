1. (node:9896) DeprecationWarning: collection.ensureIndex is deprecated. Use createIndexes instead.
Pass
{
  useCreateIndex: true,
  useNewUrlParser: true
}
in mongoose.connect();

2. Error: No default engine was specified and no extension was provided
router.get('/', (req, res, next) => {
	//res.render('index', {title: 'Express'});
	res.send('Respond with a resource.');
});
Since, res.render() looks for view engine.

3. httts setup in localhost for MEAN stack [Running express.js localhost development server over HTTPS]



During Angular installation:

->Issue: could not find module @angular-devkit/build-angular from my-app

Install @angular-devkit/build-angular as dev dependency. This package is newly introduced in Angular 6.0

MEAN/Angular> `npm install --save-dev @angular-devkit/build-angular`



->Issue: ng command not found error

MEAN/Angular> `npm link @angular/cli`



->Issue: You seem to not be depending on "@angular/core" and/or "rxjs"

MEAN/Angular> `npm link`

MEAN/Angular> `ng serve`

