## File imports
Leave a new line between relative and absolute imports with absolute imports coming first e.g

```javascript
import Sequelize from 'sequelize';
import fs from 'fs';
import path from 'path';

import { config, url } from '../sequelize';
import users from '../models/users';
```

## Whitespace
Leave a new line before return statements e.g.

```javascript
export default (sequelize, DataTypes) => {
  const Bookmarks = sequelize.define(
    'Bookmarks', {
      id: {
        type: DataTypes.UUID,
        primaryKey: true,
        defaultValue: DataTypes.UUIDV4
      },
      articleId: DataTypes.UUID,
      userId: DataTypes.UUID
    }, {}
  );

  Bookmarks.associate = (models) => {
    Bookmarks.belongsTo(models.Users, {
      foreignKey: 'userId',
      onDelete: 'CASCADE'
    });
    Bookmarks.belongsTo(models.Articles, {
      foreignKey: 'articleId',
      onDelete: 'CASCADE'
    });
  };

  return Bookmarks;
};
```

Declare variables at the beginning of a function, leave a new line, write your logic, leave a new line and write the return statement

```javascript
  async sendMail(type) {
    const payload = { ...type, read: false };

    this.emit('notificationSent', { type, payload });

    return { status: 'sent' };
  }
```

Leave new lines around keys that occur multiple times in JSDoc. Also, leave new lines after function definitions

```javascript
  /**
   * Handles notification for account activation
   *
   * @class
   * @extends EventEmitter
   * @exports Notification – A notification instance to ensure singleton pattern
   *
   * @param {string} type - type of mail being sent.
   * @param {Array} payload - message data.
   *
   * @return {object} - status of event executed
   */
```

## JSDoc
* Primitive types e.g. string, boolean etc, should be in lowercase while object types e.g. Arrays and Objects should be in sentence case
* Doc should have a description e.g. `Handles notification for account activation`
* Function type should be declared e.g `@class` and `@function`
* There should be a new line before every JSDoc.

```javascript
  /**
   * Handles notification for account activation
   *
   * @class
   * @extends EventEmitter
   * @exports Notification – A notification instance to ensure singleton pattern
   *
   * @param {string} type - type of mail being sent.
   * @param {Array} payload - message data.
   *
   * @return {Object} - status of event executed
   */
```

* Return key must always be declared. Functions that don't return anything should return `void`. In javascript, functions return `undefined` by default, in our JSDoc, we'll call it `void`

```javascript
  /**
   ...
   *
   * @return {void} - undefined
   */
```
## Logic
* Comparing values to null

```javascript
if (createdUser === null)
```
and

```javascript
if (createdUser !== null)
```
make no sense except you want `undefined` to pass the test.

Use

```javascript
if (!createdUser)
```
and

```javascript
if (createdUser)
```
instead.

* Use destructuring as much as possible.
* If something needs to be done before a value is inserted in the database, use hooks. For instance, encrypting passwords before inserting a user into the database can be done in a Sequelize hook.
* Error messages should be in Sentence case, not lowercase e.g `You are not yet registered` over `you are not yet registered`.
* Anything that takes in `request`, `response`, and `next` is a middleware, not a service.

## Miscellaneous
* All `async` functions must be in a `try/catch`. Also, use `async/await` throughout the codebase. `.then` isn't allowed.
* The `.env` file should be updated with most recent values before each commit. I don't want to see stripped values in the `.env.example` file.
* Codeclimate maintainability score should be taken into consideration for every PR raised. You are not allowed to ignore any file without my permission. You are also not allowed to ignore any error from Codeclimate itself. TLDR; Fix your Codeclimate warnings from your code.
