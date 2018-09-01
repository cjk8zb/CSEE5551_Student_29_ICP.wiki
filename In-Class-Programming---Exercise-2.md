# Weather
## Objective
Create a single page site with Bootstrap and AngularJS to lookup 5 hour weather forecasts.

## Approach
I used an iterative approach by starting with the provided example, and incrementally adding features.


## Screenshots & Video

[YouTube Video](https://youtu.be/0n8ZaylGo8w)

### Initial State

The user is presented with a simple dialog centered in the page.

![Initial](Screenshots/ICP2/Initial.png)

### Results

Searching with a valid city, and state results in a 5 hour forecast.

![Success](Screenshots/ICP2/Success.png)

### Close Call

A list of suggestions are provided if the state was entered incorrectly.

![Warning](Screenshots/ICP2/Warning.png)

### Failure

An error displayed if the city cannot be found.

![Error](Screenshots/ICP2/Error.png)

## Code Explanation

### HTML

A `form` tag is used to handle submit.

```html
<form ng-submit="getWeather()" class="mx-auto my-4 card bg-light">
    <div class="card-body">
        <div class="input-group ">
            <input type="text" aria-label="City" class="form-control" ng-model="location.city"
                   placeholder="Enter Your City">
            <select ng-model="location.state" class="custom-select">
                <option selected disabled hidden value="">Select Your State</option>
                <option ng-repeat="state in states" ng-value="state.abbreviation">
                    {{state.abbreviation}} - {{state.name}}
                </option>
            </select>

            <div class="input-group-append">
                <button class="btn btn-primary" type="submit" ng-disabled="searching">Search</button>
            </div>
        </div>
    </div>
</form>
```

Using bootstrap's `card-group` feature provides a nice UI.

```html
<div class="card-group" ng-show="forecasts">
    <div class="card text-center" ng-repeat="forecast in forecasts">
        <div class="card-header">
            <small class="text-muted">{{forecast.FCTTIME.civil}}</small>
        </div>
        <div class="card-body">
            <h5 class="card-title">{{forecast.temp.english}}&deg;</h5>
            <img class="" ng-src="{{forecast.icon_url}}" alt="Card image cap">
            <p class="card-text">{{forecast.condition}}</p>
        </div>
    </div>
</div>
```

Clicking on a match will populate the form and submit.

```html
<div class="alert alert-warning mx-auto" ng-show="matches">
    <p class="">Do you mean:</p>
    <ul>
        <li ng-repeat="match in matches"><a href="#" ng-click="selectMatch(match)">{{match.city}},
            {{match.state}}</a></li>
    </ul>
</div>
```

### JavaScript

Three methods are defined on `$scope`:

1. **Set Searching:** Used to enable/disable the search button, and reset the UI.

	```javascript
	$scope.setSearching = function (searching) {
		$scope.searching = searching;
		if (searching) {
			$scope.forecasts = undefined;
			$scope.matches = undefined;
			$scope.error = undefined;
	    }
	};
	```

2. **Get Weather:** Handles the api request.

	```javascript
	$scope.getWeather = function () {
		$scope.setSearching(true);
		$http.get(_url($scope.location), {transformResponse}).then(({data}) => {
			Object.assign($scope, data);
			$scope.setSearching(false);
		}, response => {
			$scope.error = {description: `An unknown error has occurred.`};
			$scope.setSearching(false);
		});
	};
	```

3. **Select Match:** Allows a user to select a match.

	```javascript
	$scope.selectMatch = function (match) {
		$scope.location = match;
		$scope.getWeather();
	};
	```

Additional utility methods are defined globally.

1. **Transform Response:** Maps the returned data to a format that the site will use.

	```javascript
	function transformResponse(response) {
		const {
			response: {
				results: matches = null,
				error = null
			} = {},
			hourly_forecast = []
		} = angular.fromJson(response);
		const forecasts = hourly_forecast.slice(0, 5);
		return {forecasts, matches, error};
	}
	```
	
2. **Encode:** Applies URL encoding to the provided parameters.

	```javascript
	function _encode({city, state}) {
		return {
			city: encodeURIComponent(city),
			state: encodeURIComponent(state),
		}
	}

3. **Build URL:** Extracts the parameters and uses string interpolation to return the desired URL.

	```javascript
	function _url(location) {
		const {city, state} = _encode(location);
		return `http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/${state}/${city}.json`;
	}
	```

## Conclusion

Bootstrap provides a great starting point for designing websites. Many of AngularJS's features have been made obsolete by advances in JavaScript -- `Object.assign` replaces `angular.extend`, `fetch` replaces `$http`.

## References

- [AngularJS API Docs](https://docs.angularjs.org/api)

- [Bootstrap Documentation](https://getbootstrap.com/docs/4.1/getting-started/introduction/)

- [Weather Underground Documentation](https://api.wunderground.com/weather/api/d/docs)

- [AngularJS Tutorial](https://www.w3schools.com/angular/)
