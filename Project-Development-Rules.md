# Naming Conventions
- The name of any class should be in PascalCase.
- Variable and function names should be in camelCase.
- Descriptive names should be used for variables and functions/methods.
- All code must be written in English.

# Access Methods
- Each controller must define getters and setters for any data it handles and put it in the views access to garantize consistency and maintainability
- All routes must follow a standardized format as it follows:
```
Route::get('/admin/games', 'App\Http\Controllers\AdminGameController@index')->name('admin-game.index');
```
- The request data passed to views should always be stored in an array named viewData, regardless of which controller is handling the request, for example:
```
return view('game.show')->with('viewData', $viewData);
```
# Formating and structure
- The project should use [Pint](https://github.com/laravel/pint) for automated code formatting
- The project should use [Languages Files](https://laravel.com/docs/11.x/localization) lang to store translations centralizing the text management to support better multilingual and text updates
