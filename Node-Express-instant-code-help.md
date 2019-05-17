// error handler
`app.use((err, req, res, next) => {`
    `if (err.name === 'ValidationError') {`
        `var valErrors = [];`
        `Object.keys(err.errors).forEach(key => valErrors.push(err.errors[key].message));`
        `res.status(422).send(valErrors)`
    `}`
    `else{`
        `console.log(err);`
    `}`
`});`

// Code to start the server : http
`app.listen(process.env.PORT, () => console.log(`Server started at port : ${process.env.PORT}`));//For http`

/* Code to make https compatible 
var https = require('https');
var privateKey  = fs.readFileSync(process.env.SSL_KEY);
var certificate = fs.readFileSync(process.env.SSL_CERT);
var httpsOptions = {
    key: privateKey,
    cert: certificate,
	rejectUnauthorized: false,
	requestCert: false,
	agent: false
};
var httpsServer = https.createServer(httpsOptions, app);
httpsServer.listen(process.env.PORT, () => console.log(`Server started at port : ${process.env.PORT}`));
*/