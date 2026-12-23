# Task manager API

A REST API for personal to-do lists. Users register, log in and manage their own tasks.

**Stack:** Node.js · Express · MongoDB (Mongoose) · JSON Web Tokens

## Run it

You need MongoDB running on `localhost:27017`. Set your own `JWT_SECRET` in `.env`, then:

```bash
npm install
node app.js        # http://localhost:3030
```

## Endpoints

Every `/todos` route needs an `Authorization: Bearer <token>` header and only returns the caller's tasks.

| Method | Path | |
|---|---|---|
| POST | `/users/register` | Create an account (`name`, `email`, `password`) |
| POST | `/users/login` | Get a token, valid for one hour |
| GET | `/users/profile` | Current user |
| GET / POST | `/todos` | List or add tasks |
| PUT / DELETE | `/todos/:id` | Edit or delete a task |
| PUT | `/todos/complete/:id` | Mark a task as done |
| GET | `/todos/completed`, `/todos/uncompleted` | Filter by status |
| GET | `/todos/search?term=` | Search titles |
| GET | `/todos/titlesortasc`, `/todos/titlesortdesc`, `/todos/limitDatesortasc`, `/todos/limitDatesortdesc` | Sort by title or due date |
| GET | `/todos/graphstats` | Completed and open counts |

## Limits

This is a learning project, not production-ready: passwords use unsalted SHA-256, and the user list, update and delete routes have no access check yet.

Built with [Abderafie Chairi](https://github.com/APOCALYPSIOUS/tachesapp/graphs/contributors).
