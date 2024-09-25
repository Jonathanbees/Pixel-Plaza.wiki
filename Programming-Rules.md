## Naming Conventions
- The name of any class should be in PascalCase.
- Variable and function names should be in camelCase.
- Primitive atribute names should be in snake_case, like in database columns.
- Descriptive names should be used for variables and functions/methods.
- All code must be written in English.
- The author of the code must be included at the top of every newly created file.

## Access Methods
- Each controller must define getters and setters for any data it handles and put it in the views to guarantee consistency and maintainability.
- For relationships towards many instances of a model, a setter is not enough. Instead, there should be an `add` and `remove` method.
- Every relationship must ensure that both related models have an attribute linking them to each other.
- All data will be sent to the front (Blade) using a dictionary-like structure named `viewData`.
- The request data passed to views should always be stored in the `viewData` array for consistency.
- All routes must follow a standardized key-value format. For example:
    ```php
    Route::get('/admin/games', 'App\Http\Controllers\AdminGameController@index')->name('admin-game.index');
    ```

## Example of Key-Value Syntax in Routes
- When redirecting or accessing a route from the frontend, the syntax should use key-value pairs, especially when passing attributes like `id`. Example:
    ```php
    return redirect()->route('game.show', ['id' => $game->getId()]);
    ```
    This ensures that routes are clean and model attributes are accessed via their getters.

## Model Rules
- Every model will include a comment listing all of its attributes, including relationships.
- Each model should have a factory to allow database seeding.
- Intermediate tables (from many-to-many relationships) should not have a model or controller if the table has no additional attributes (e.g., `game_category` between games and categories).

## Controllers
- Each function must be placed in a controller where the corresponding model has the most relevant information for scalability purposes.
- Every possible effort should be made to adhere to the **Single Responsibility Principle** in controllers.
- There will be a dedicated controller for error handling.
- Sessions will be handled globally within the controllers rather than being extracted from requests. This reduces unnecessary parameters and ensures consistency.
- Flash messages will be used for success notifications after creating, updating, or generating something successfully.
- Form validation should always be handled at the model level.

## Views
- All views must extend the `app` layout.
- All views should be written in Blade (`.blade.php`).
- No PHP open and close tags (`<?php ?>`) should be used within views.
- Views for `index`, `show`, `create`, and `edit` in the admin panel should maintain the same format, structure, and style, using `admin-game` as a reference.
- Validation for admin access or user authentication (`auth`) should be handled by grouping routes in `web.php`, not in individual controllers.

## Routes
- Every route should be associated with a controller.
- Routes should not include logic directly but only direct to the appropriate controllers.
- After creating new routes, the following Artisan commands should be run to ensure cache is cleared and avoid any potential issues:
  ```bash
  php artisan config:cache
  php artisan route:cache
  php artisan view:cache
  php artisan cache:clear
  ```

## Utils
- If any function or piece of logic can be reused between multiple models or controllers, it should be placed in `app\Utils` to maintain code reuse and avoid duplication.

## Formatting and Structure
- The project should use [Pint](https://github.com/laravel/pint) for automated code formatting.
- The project should use [Languages Files](https://laravel.com/docs/11.x/localization) to store translations, centralizing text management to support better multilingual and text updates.
- All functions should include parameter types and return types for clarity and consistency.

## Deployment and Cloning
- Follow the deployment or cloning guide provided in the `README` file to ensure consistency across environments.

## Branching Strategy
- The project will follow a three-branch workflow: `main`, `develop`, and personal branches.
  - Work will be done in personal branches.
  - Personal branches will merge into `develop`.
  - A consensus among all three members is required before merging from `develop` into `main`.
- The standard workflow is:
  1. Work in your personal branch and push changes.
  2. Merge personal branch into `develop`.
  3. Merge `develop` into your personal branch to bring in changes from others.
  4. Once approved by all, merge `develop` into `main`.

## Documentation and Comments
- There are guides available in the `/GUIDES/` folder. Refer to them if you are unsure how to implement something.
- Comments should only be added when absolutely necessary to understand the code.
