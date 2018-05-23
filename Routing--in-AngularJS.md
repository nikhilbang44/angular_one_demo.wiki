
# routeProvider
`var app = angular.module('main', []);`

`app.config(['$routeProvider',`
  `function($routeProvider) {`
    `$routeProvider`
      `.when('/viewA', {`
        `templateUrl: 'view.html',`
        `controller: 'ctrlA',`
      `})`
      `.when('/viewB', {`
        `templateUrl: 'view.html',`
        `controller: 'ctrlB',`
      `});`
  `}`
`]);`

`app.controller('MainCtrl', function($scope, $location) {});`

`app.controller('ctrlA', function($scope) {`
  `$scope.val = 'CtrlA';`
`});`

`app.controller('ctrlB', function($scope) {`
  `$scope.val = 'CtrlB';`
`});`


# stateProvider

$stateProvider allows us to give names for routes. Having a name we can duplicate the route with another name assign different controller, view, well.. we can do whatever we want! It means… with this approach we have different states of the route, thats why its called $stateProvider.
### ref:
[State Provider Routing](https://scotch.io/tutorials/angular-routing-using-ui-router)

`var app = angular.module('main', ['ui.router']);`

`app.config(['$stateProvider',`
  `function($stateProvider) {`
    `$stateProvider`
    `.state("viewA", {`
        `url:'/viewA',`
        `templateUrl: 'view.html',`
        `controller: 'ctrlA',`
      `})`
    `.state("viewB", {`
        `url:'/viewB',`
        `templateUrl: 'view.html',`
        `controller: 'ctrlB',`
      `});`
  `}`
`]);`

`app.controller('MainCtrl', function($scope, $location) {});`

`app.controller('ctrlA', function($scope) {`
  `$scope.val = 'CtrlA';`
`});`

`app.controller('ctrlB', function($scope) {`
  `$scope.val = 'CtrlB';`
`});`
