# Food Talk
## Objective
Create a mashup that combines multiple APIs in a single app.

## Approach
I used [angular-seed](https://github.com/angular/angular-seed) as a starting point for this assignment, which provides "an application skeleton for a typical AngularJS web app."

Unfortunately, angular-seed has not been updated in awhile and it has a few short commings.

- **AngularJS** - The provided version is 1.5.0, the latest is 1.7.3
- **bower** - Author message:

	> We don't recommend using Bower for new projects. Please consider Yarn and Webpack or Parcel.

- **JSLint** - JSLint is a fine code quality tool, but in my opinion, it has been surpassed by JSHint and ESLint.

## Screenshots and Video

**See *and hear* the finished site on [youtube](https://youtu.be/rpaNUGxSXEs).**

### Results

The user's search term is spoken out-loud and the nutritional facts are displayed.

![Results](Screenshots/ICP3/Results.png)

## Code Explanation

### HTML

The html is very simple, the UI is primarily specified by [bootstrap 4](https://getbootstrap.com)'s css classes.

- **index.html**

	```html
	<!doctype html>
	<html lang="en" ng-app="icp3app" class="h-100">
	<head>
	    <meta charset="utf-8">
	    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
	    <title>ICP 3</title>
	    <link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap.css">
	    <link rel="stylesheet" href="app.css">
	</head>
	<body class="d-flex h-100 align-items-center">
	
	<div class="container">
	    <h1>ICP 3</h1>
	    <div ng-view></div>
	</div>
	
	<script src="bower_components/angular/angular.js"></script>
	<script src="bower_components/angular-route/angular-route.js"></script>
	<script src="bower_components/jquery/dist/jquery.slim.js"></script>
	<script src="bower_components/bootstrap/dist/js/bootstrap.bundle.js"></script>
	<script src="app.js"></script>
	<script src="food/food.js"></script>
	</body>
	</html>
	```

- **food.html**

	```html
	<form ng-submit="findAndSpeak()" class="input-group mb-4">
	    <input type="text" ng-model="term" class="form-control">
	    <div class="input-group-append">
	        <button type="submit" class="btn btn-outline-secondary">Go</button>
	    </div>
	</form>
	
	<ul class="list-group">
	    <li ng-if="calories !== undefined" class="list-group-item">Calories: {{calories}}</li>
	    <li ng-if="weight !== undefined" class="list-group-item">Serving Weight: {{weight}} g</li>
	</ul>
	```


### JavaScript

Methods are designed top to bottom:

1. **Find Nutrition and Speak Term:** Calls the two APIs concurrently.

	```javascript
	$scope.findAndSpeak = function () {
		Promise.all([$scope.getAudio(), $scope.getNutrition()]);
	};
	```
	
2. **Get Audio:** Uses [Watson text-to-speech](https://www.ibm.com/watson/services/text-to-speech/) to generate an audio file, and plays it using an `Audio` object.
	
	```javascript
	$scope.getAudio = function () {
		return $scope.getToken().then(token => $scope.buildUrl({
			host: 'stream.watsonplatform.net',
			path: 'text-to-speech/api/v1/synthesize',
			query: {
				accept: 'audio/mp3',
				voice: 'en-US_AllisonVoice',
				text: $scope.term,
				'watson-token': token
			}
		})).then(url => {
			const audio = new Audio(url);
			return audio.play();
		});
	};
	```

3. **Get Nutrition:** Loads the nutrition facts from [nutritionix](http://nutritionix.com) and saves them to the `$scope`.

	```javascript
	$scope.getNutrition = function () {
		return $http.get($scope.buildUrl({
			host: 'api.nutritionix.com',
			path: `v1_1/search/${encodeURIComponent($scope.term)}`,
			query: {
				results: '0:1',
				fields: 'nf_calories,nf_serving_weight_grams',
				appId: NUTRITIONIX_APP_ID,
				appKey: NUTRITIONIX_APP_KEY
			}
		})).then(results => {
			// Overly complex way of extracting parameters without needing to check for null
			const {
				data: {
					hits: [{
						fields: {
							nf_calories: calories,
							nf_serving_weight_grams: weight
						} = {}
					} = {}] = []
				} = {}
			} = results || {};

			Object.assign($scope, {calories, weight});
		});
	};
	```
	
4. **URL Builder:** Combine URL Components to form a url, also converts simple query params to a url encoded query string.

	```javascript
	$scope.buildUrl = function ({protocol = 'https', host, port = 0, path, query = {}}) {
		const portStr = port ? `:${port}` : '';
		const queryParts = Object.entries(query)
			.map(([key, value]) => `${encodeURIComponent(key)}=${encodeURIComponent(value)}`);
		const queryString = queryParts.length ? `?${queryParts.join('&')}` : '';
		return `${protocol}://${host}${portStr}/${path}${queryString}`;
	};
	```
	
#### Tokens!

The Watson APIs are not designed to be authenticated on the client side. This is for security purposes and to keep the api key/secret data private.

In order to work around this *feature*, I created a simple token authentication server.

The client side calls are as follows:

1. **Get Token:** Returns a cached token, or loads a new one if not found or invalid.

	```javascript
	// Token management.

	$scope.getToken = function () {
		if ($scope.validToken()) {
			return Promise.resolve($scope.auth.token);
		}

		return $scope.loadToken();
	};
	```
	
2. **Check Token Validity:** The token must be present, and not expired.

	```javascript
	$scope.validToken = function () {
		return $scope.auth && $scope.auth.token && Date.now() < $scope.auth.expires;
	};
	```
	
3. **Load Token:** Retrieves a new token from the local token server:

	```javascript
	$scope.loadToken = function () {
		return $http.get($scope.buildUrl({
			protocol: 'http',
			host: 'localhost',
			port: 3000,
			path: 'token'
		})).then(results => {
			$scope.auth = results.data;
			return $scope.auth.token;
		});
	};
	```

### Token Server

I implemented the token server using [Express](https://expressjs.com/). The server is just a wrapper around the Watson token authorization api.

```javascript
'use strict';

const WATSON_USERNAME = '00000000-0000-0000-0000-000000000000';
const WATSON_PASSWORD = 'YOUR PASSWORD HERE';

const url = 'https://stream.watsonplatform.net/authorization/api/v1/token?url=https://stream.watsonplatform.net/text-to-speech/api';
const auth = 'Basic ' + Buffer.from(WATSON_USERNAME + ":" + WATSON_PASSWORD).toString('base64');

const express = require('express');
const https = require('https');

const app = express();

app.use(function (req, res, next) {
	res.header("Access-Control-Allow-Origin", "http://localhost:8000");
	res.header("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept");
	next();
});

app.get('/token', (req, res) => {
	https.get(url, {headers: {Authorization: auth}}, response => {
		let token = '';
		response.on('data', function (chunk) {
			token += chunk;
		}).on('end', function () {
			res.json({token: decodeURIComponent(token), expires: Date.now() + 36e5});
		});
	});
});

const port = 3000;
app.listen(port, () => console.info('Listening on port', port));
```

## Conclusion

Using frameworks greatly reduces the upfront effort, but maintaining an abandoned or neglected framework can be a challenge.

In addition, calling APIs using client side javascript is great, but it creates security concerns.

## References

- [`angular-seed` — the seed for AngularJS apps](https://github.com/angular/angular-seed)
- [Nutritionix API v1.1 Documentation](https://developer.nutritionix.com/docs/v1_1)
- [Express "Hello World" example](https://expressjs.com/en/starter/hello-world.html)
- [Watson Text-to-speech API reference](https://www.ibm.com/watson/developercloud/text-to-speech/api/)
- [Node.js v10.10.0 Documentation](https://nodejs.org/dist/latest-v10.x/docs/api/)
