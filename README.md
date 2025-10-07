# WTK
WTK - "What To Cook" is a webapp to help store, find and create recipes for your best meals. <br>
<br>A website for searching recipes, with advanced filters and features. The main difference from ordinary culinary websites is that you can search not only by the name of the dish, but also by its ingredients or the tools used to prepare it (for example, if you only have potatoes in your refrigerator, you can find recipes that contain potatoes, or add an advanced filter so that the recipe contains only potatoes). Similarly, you can filter the recipes you find by the tools used to prepare them (if you only have a frying pan at home and recipes that are prepared in a saucepan are not suitable for you, select the “frying pan” filter). All recipes are divided into categories, which you can also search by. Authorized users can add their comments to existing recipes and save these recipes. Each user can log in and then have a personal page with personal information and saved recipes. 

## Rest API<br>

| Endpoint | Usage | Request Method | Request Body/Parameters | Response Status | Response Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/api/v1/auth/register` | Register a new user. | `POST` | `{“username”: “...”, “email”: “...”, “password”: “...”}` | `201 Created` | `{“user_id”: 1, “username”: “...”, ‘token’: “...”}` |
| `/api/v1/auth/login` | User login and token retrieval. | `POST` | `{“email”: “...”, “password”: “...”}` | `200 OK` | `{‘token’: “...”}` |
| `/api/v1/users/me` | Obtaining data of the currently authorized user. | `GET` | *(Auth Header required)* | `200 OK` | `{“id”: 1, “username”: “...”, ‘email’: “...”}` |
| `/api/v1/auth/login` | User login and token retrieval. | `POST` | `{“email”: “...”, “password”: “...”}` | `200 OK` | `{‘token’: “...”}` |
| `/api/v1/users/me` | Get data for the currently authorized user. | `GET` | *(Auth Header required)* | `200 OK` | `{“id”: 1, “username”: “...”, ‘email’: “...”}` |
<br>

| Endpoint | Usage | Request Method | Request Body/Parameters | Response Status | Response Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/api/v1/recipes` |    Get a list of recipes (for the home page/search). |	`GET`    | `{category_id=1} or {sort=difficulty}...`| `200 OK` | `[{“id”: 1, “title”: “...”, ‘photo_url’: “...”, “difficulty”: 3}, ...]` |
| `/api/v1/recipes` |	Add a new recipe (authentication required). |	`POST` |    `{“title”: “...”, “description”: “...”, “category_ids”: [1, 5], “ingredients”: [{“name”: “...”, ‘quantity’: “...”}], “filter_ids”: [2], “difficulty”: 4, “author_notes”: “...”}` | `201 Created` | `{“id”: 100, ‘title’: “...”, “user_id”: 1}` |
| `/api/v1/recipes/{id}` |    Get details for a specific recipe. |     `GET`    |   | `200 OK` | `{“id”: 1, “title”: “...”, “description”: “...”, “ingredients”: [...], ‘author_notes’: “...”, “difficulty”: 3}` |
| `/api/v1/recipes/{id}` | Update an existing recipe (authentication required).    | `PUT/PATCH` | `{“title”: “new title”}` (Partial or full update) |	`200 OK` | `{“id”: 1, ‘title’: “new title”}` |
| `/api/v1/recipes/{id}` |    Delete recipe (authentication required, only for author). |    `DELETE` |    |     `204 No Content`    | |

| Ендпоінт | Опис Використання | Request Method | Request Body/Параметри | Response Status | Response Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/api/v1/recipes/{id}/comments`    | Get all comments for a recipe. |    `GET`    | `{limit=10&offset=0)}` |    `200 OK` |	`[{“id”: 1, “user”: “Ivan”, “text”: “...”, ‘created_at’: “...”}, ...]` |
| `/api/v1/recipes/{id}/comments` |    Add a new comment (authentication required). |	`POST` |    `{“text”: “Comment text”}` |    `201 Created` |    `{“id”: 5, ‘text’: “...”, “user_id”: 1}` |
| `/api/v1/comments/{comment_id}` |	Delete comment (authentication required). |    `DELETE`    | |    `204 No Content` |    |

| Ендпоінт | Опис Використання | Request Method | Request Body/Параметри | Response Status | Response Body (JSON) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/api/v1/categories` |    Get a list of all categories (to display squares). |    `GET` | |     `200 OK` |    `[{“id”: 1, “name”: “Desserts”, ‘slug’: “desserts”}, ...]` |
| `/api/v1/filters`	| Get a list of all possible filters.    | `GET` |    |    `200 OK` |    `[{“id”: 1, “name”: “Lactose-free”}, {“id”: 2, ‘name’: “Oven”}, ...]`|
| `/api/v1/ingredients/search` |	Search/autocomplete ingredients.    | `GET` | | `200 OK` |    `[{“id”: 42, “name”: “Potatoes”}, {“id”: 43, ‘name’: “Cardamom”}, ...]`|



## DataBase schema
<img width="2084" height="855" alt="image" src="https://github.com/user-attachments/assets/41b58385-9953-4a27-ac4c-476db6ffdc57" />

