# Welcome to the laravel-inertia-vue-spa wiki!

Here I will explain how to build a simple web application with Laravel 8 on windows 10 using Homestead. This project implements laravel, inertia and vue **without** _jetstream_. [Jetstream](https://jetstream.laravel.com/1.x/introduction.html) seems a good implementation if you need to manage security in your application. But I find it hard to adapt if you only need a simple application wihtout the **security** part.

## Index
1. [Setup the project](https://github.com/marcoandre1/meeting-API/wiki/Setup-process)
2. [Connecting to database](https://github.com/marcoandre1/meeting-API/wiki/Database-connection)
3. [Add controllers](https://github.com/marcoandre1/meeting-API/wiki/Resource-controllers)
4. [Add routes](https://github.com/marcoandre1/meeting-API/wiki/Routing)
5. [Add models and migration files](https://github.com/marcoandre1/meeting-API/wiki/Migrations-and-model)
6. [Add relations](https://github.com/marcoandre1/meeting-API/wiki/Relations)
7. [Add mass assignment for Meeting model](https://github.com/marcoandre1/meeting-API/wiki/Mass-assignment)
8. [Requests and responses](https://github.com/marcoandre1/meeting-API/wiki/Request-handling-&-responses)
9. [Stateless authentication](https://github.com/marcoandre1/meeting-API/wiki/Authentication)
10. [Authentication with Sanctum](https://github.com/marcoandre1/meeting-API/wiki/Sanctum-API-Token-Authentication)
11. [Test the API](https://github.com/marcoandre1/meeting-API/wiki/Testing)

> **Note**: to enable **cors** you will need to add a third party package. Take a look at the question in [Stackoverflow](https://stackoverflow.com/questions/55346154/how-to-enable-cors-in-laravel).

## Meeting Scheduler API
The idea of this project, is to design and structure a RESTful service where users can create, update, and delete meetings. Users should be able to register and unregister for any created meetings. Finally, it should be possible to retrieve a list of all meetings and info about an individual meeting.

### Meeting Scheduler: Requests & Responses
- To implement this functionnalities, we will need the following actions:

| Authentication required                                                   | No authentication required                                 |
| ------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Create Meeting** _(POST)_ to `/api/v1/meeting`:                         | **Create User** _(POST)_ to `/api/v1/user`:                |
| - Receive: Title, Description, Time, User ID                              | - Receive: First name, Last name, e-mail, password         |
| - Send: Message, Summary, Meeting URL, Participants                       | - Send: Message, Summary                                   |
| **Update Meeting** _(PATCH)_ to `/api/v1/meeting`:                        | **Get List of all Meetings** _(GET)_ to `/api/v1/meeting`: |
| - Receive: Title, Description, Time Meeting ID, User ID                   | - Receive: (no data)                                       |
| - Send: Message, Summary, Meeting URL, Participants                       | - Send: Meetings info, Links to individual Meetings        |
| **Delete Meeting** _(DELETE)_ to `/api/v1/meeting`:                       | **Get Data about individual Meeting** _(GET)_ to `/api/v1/meeting`: |
| - Receive: Meeting ID, User ID                                            | - Receive: Meeting ID                                      |
| - Send: Message                                                           | - Send: Meeting info, Link to list of meetings             |
| **Register for Meeting** _(POST)_ to `/api/v1/meeting/registration`:      | **User signin** _(POST)_ to `/api/v1/user/signin`:         |
| - Receive: User ID, Meeting ID                                            | - Receive: e-mail, password                                |
| - Send: Message, User info, Meeting info, Unregistration link             | - Send: token (Sanctum)                                    |
| **Unregister from Meeting** _(DELETE)_ to `/api/v1/meeting/registration`: |
| - Receive: User ID, Meeting ID                                            |
| - Send: Message, User info, Meeting info, Registration link               |

### PhpStorm (optional)
Before you start working with Laravel, make sure that either the Laravel (free) or Laravel Idea (paid) plugins are installed and enabled. Both plugins additionally require installing the Laravel IDE helper tool. For more info, see [Laravel - Help | PhpStorm](https://www.jetbrains.com/help/phpstorm/laravel.html).

