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

// Code to start the server
`app.listen(process.env.PORT, () => console.log(`Server started at port : ${process.env.PORT}`));//For http`
