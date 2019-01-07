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



