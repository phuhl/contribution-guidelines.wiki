# Node Challenge: Food diary

This challenge has the goal of providing a simple REST API that allows you to store your latest food discoveries with a text and a rating. It could power a little diary frontend for keeping track of what you ate.

- Create a new project with `npm init` (or something similar)
- Use a relational database, e.g. [sqlite3](https://www.npmjs.com/package/sqlite3) (in memory is sufficient for this demo).
- Use [express](https://expressjs.com/) (or something similar)
- Check out the Foodish API: https://github.com/surhud004/Foodish#readme
- Create three routes:
  - One for storing your newest discovery
    - The user should submit a food category, a title, a description, and a rating (between 1 and 5)
    - The API should automatically add a picture fitting to the food category
    - The API should store the data in a database
  - One for updating one of your discoveries
    - The user should be able to update the rating, title, and description
  - One for retrieving your discoveries
- If you are fast, here is a bonus task:
  - Use [jest](jestjs.io/) (or something similar) to create automated tests

## Keep it simple!

- You don’t have to use any libs (e.g. for data fetching), but you can if you want :)