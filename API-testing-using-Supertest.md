# Supertest

SuperTest is a library that works with any test framework.

## Installation

npm install supertest --save-dev

## Running tests

We can find in out project a package.json file that contains a subpart that corresponds with running scripts, in this case, testing scripts as we can see in the example below.

	"scripts": {
  		...
  		"test": "test/apiTest.js", //path to the test file desired
  		...
	}

In the console / terminal we can see its output. But how can we write a test script is described in the next section.

## Writting tests and examples.

	const request = require('supertest'); // reference to import the module

	const app = require('../app'); // reference to import the app

	// testing if we can get the list of friends correctly

	// it is a very simple example

	describe('GET /friends', function () {

    		it('respond with json containing a list of all user's friend', function (done) {

       			request(app)

            			.get('/friends')

            			.set('Accept', 'application/json')

            			.expect('Content-Type', /json/)

           			.expect(200, done);

    		});

	});

**describe** specifies the endpoint as the first argument and the second argument is the function to write the test case. Its purpose is to group test cases.

**it()** specifies the real test cases.

**request()** needs the HTTP server so we pass our webapp.

**get()** contains the route endpoint. As we are in the app we can omit writting http://localhost:3000/, for example.

**set()** sets HTTP header attributes.

**expect()** checks the returned values including header and body ones. With this methos HTTP errors can be detected as they are different from 2XX response code. Finally, we end the test by calling **done**.

There is an **auth** method that can be used to pass HTPP username and password. It is ussuarlly written **after the get method**.

	.auth('username', 'password')

If we use **.end()**, expected assertions that fail will not be throwned, they will be returned as errors to the .end() callback. In order to fail the test case, we need to rethrow or pass err to done().

	.expect(200)

	.end(function(err, res) {

       	if (err) return done(err);

        	return done();

      	});

We can also use promises:

	.expect(200)

	.then(response => {

        	assert(response.body.email, '...@...')

        	done();

      	})

      	.catch(err => done(err))
	  
## Bibliography

https://www.npmjs.com/package/supertest

https://hackernoon.com/api-testing-using-supertest-1f830ce838f1

https://rahmanfadhil.com/test-express-with-supertest/

The previous links were used to research about this topic. On them we can find the complete explanations, more details and more complex test examples.