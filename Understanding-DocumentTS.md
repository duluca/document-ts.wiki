_The following is an excerpt from, Angular for Enterprise-Ready Web Applications, 2nd Edition. You can buy the newest edition of the book at [AngularForEnterprise.com](https://AngularForEnterprise.com)._

***

**Pre-requisite:** Clone and build the solution at [https://github.com/duluca/lemon-mart-server](https://github.com/duluca/lemon-mart-server).

# MongoDB ODM with DocumentTS

DocumentTS acts as an ODM, implementing a layer of models to enable rich and customizable interaction with database objects. ODM is the document-based database equivalent of an **Object Relational Mapper** ( **ORM** ) in relational databases. Think Hibernate or Entity Framework. If you're not familiar with these concepts, I recommend that you do further research before moving on.

At its core, DocumentTS leverages the Node.js driver for MongoDB. This driver is implemented by the makers of MongoDB. It guarantees to offer the best performance and feature parity with new MongoDB releases, whereas third-party libraries often lag in supporting new features. Using the database.getDbInstance method, you can get access to the native driver directly. Otherwise, you will be accessing Mongo through models that you implement. Refer to the following diagram for an overview:

![DocumentTS Overview](https://github.com/duluca/document-ts/assets/822159/1e2d8d93-9c11-479c-a47e-5a247d727918)
Figure 10.8: DocumentTS overview

You can read more about MongoDB's Node.js driver at https://mongodb.github.io/node-mongodb-native/.

## About DocumentTS

DocumentTS provides three major features:

- `connect()`: A MongoDB async connection harness
- `Document` and `IDocument`: A base class and interface to help define your own models
- `CollectionFactory`: Defines collections, organizes indexes, and aggregates queries alongside collection implementations

Here are the convenience features that a DocumentTS collection provides:

- `get collection` returns the native MongoDB collection, so you can operate on it directly:

```typescript
get collection(): ICollectionProvider<TDocument>
```

- `aggregate` allows you to run a MongoDB aggregation pipeline:

```typescript
aggregate(pipeline: object[]): AggregationCursor<TDocument>
```

- `findOne` and `findOneAndUpdate` simplify the operation of commonly used database functionality, automatically hydrating the models returned:

```typescript
 async findOne(
  filter: FilterQuery<TDocument>, 
  options?: FindOneOptions
): Promise<TDocument | null> 
async findOneAndUpdate(
  filter: FilterQuery<TDocument>,
  update: TDocument | UpdateQuery<TDocument>,
  options?: FindOneAndReplaceOption
 ): Promise<TDocument | null>
```
- `findWithPagination` is by far the best feature of DocumentTS, allowing you to filter, sort, and paginate large collections of data. This function is geared toward use with data tables, so you specify searchable properties, turn off hydration, and use a debug feature to fine-tune your queries:

```typescript
async findWithPagination<TReturnType extends IDbRecord>(
  queryParams: Partial<IQueryParameters> & object,
  aggregationCursorFunc?: Func<AggregationCursor<TReturnType>>,
  query?: string | object,
  searchableProperties?: string[],
  hydrate = true,
  debugQuery = false
): Promise<IPaginationResult<TReturnType>>
```

DocumentTS aims to be reliable, optional, and convenient to use. DocumentTS directly exposes the developer to the native Node.js driver, so you learn how to work with MongoDB instead of some library. Developers can optionally leverage the library's convenience features, including the following:

- Define your own models through simple interfaces.
- Choose fields that you want to automatically hydrate, such as child or related objects.
- Serialize calculated fields with every request.
- Protect certain fields (such as passwords) from serialization so that they aren't accidentally sent across the wire.

By being optional, DocumentTS allows developers to transition to new features in their own time. If performance becomes a concern, you can easily switch to native MongoDB calls to get the best performance. Using DocumentTS, you will spend more time reading MongoDB documentation than DocumentTS documentation.

Mongoose is a popular library for interacting with MongoDB. However, it is a wrapper around MongoDB, requiring a full buy-in. Furthermore, the library abstracts away the native driver, so it is very sensitive to changes and updates in the ecosystem. You can read more about Mongoose at [https://mongoosejs.com/](https://mongoosejs.com/).

Install MongoDB dependencies and type information for TypeScript with the following commands:
```console
$ npm i mongodb document-ts
$ npm i -D @types/mongodb
```

Next, let's see how we connect to the database.

##Connecting to the database

It can be a challenge to ensure that database connectivity exists when writing a fully async web application. `connect()` makes it easy to connect to a MongoDB instance and makes it safe to be called simultaneously from multiple threads starting up at the same time.

Let's start by configuring your environment variables:

1. Remember that the `MONGO_URI` connection string resides in `server/.env`:

**server/.env**
```console
MONGO_URI=mongodb://john.smith:g00fy@localhost:27017/lemon-mart
```

In order to update the username, password, and database name, you'll need to edit the following variables in the top-level `.env` file:

**.env**
```console
MONGODB_APPLICATION_DATABASE=lemon-mart
MONGODB_APPLICATION_USER=john.smith
MONGODB_APPLICATION_PASS=g00fy
```

Remember that `.env` changes only take effect when you restart your servers.

1. Let's see how `document-ts` integrates with `index.ts`:

**server/src/index.ts**
```typescript
...

import * as document from 'document-ts'
import { UserCollection } from './models/user'

...
async function start() {
  ...
  console.log(`mongoUri: ${config.MongoUri}`)
  try {
    await document.connect(config.MongoUri, config.IsProd)
    console.log('Connected to database!')
  } catch (ex) {
    console.log(`Couldn't connect to a database: ${ex}`)
  }
  ...
  Instance.listen(config.Port, async () => {
    console.log(`Server listening on port ${config.Port}...`)
    await createIndexes()
    console.log('Done.')
  })
}

async function createIndexes() {
  console.log('Create indexes...')
  await UserCollection.createIndexes()
}

start()
```

We attempt to connect to the database using a try/catch block. Once the Express server is up and running, we call createIndexes, which, in turn, calls a function with the same name on UserCollection. Beyond performance considerations, MongoDB indexes are necessary to enable fields to become searchable.

## Models with IDocument

You may implement an `IUser` interface similar to the one in LemonMart. However, this one will be extending the `IDocument` defined in DocumentTS:

1. Here is the `IUser` interface:

**server/src/models/user.ts**
```typescript
export interface IUser extends IDocument {
  email: string
  name: IName
  picture: string
  role: Role
  userStatus: boolean
  dateOfBirth: Date
  level: number
  address: {
    line1: string
    line2?: string
    city: string
    state: string
    zip: string
  }
  phones?: IPhone[]
}

The interfaces and base classes provided by DocumentTS aim to help you develop your business logic and database queries in a consistent manner. I encourage you to explore the base classes and interfaces by _Ctrl_ + clicking on them so that you can see the source code behind them.

1. Now, here is the `User` class extending `Document<T>` and implementing OpenAPI documentation:

**server/src/models/user.ts**
```typescript
import { v4 as uuid } from 'uuid'

\**
\* @openapi
\* components:
\*   schemas:
\*     Name:
\*       type: object
\*       …
\*     User:
\*       type: object
\*       …
\*
export class User extends Document<IUser> implements IUser {
  static collectionName = 'users'
  private password: string
  public email: string
  public name: IName
  public picture: string
  public role: Role
  public dateOfBirth: Date
  public userStatus: boolean
  public level: number
  public address: {
    line1: string
    city: string
    state: string
    zip: string
  }
  public phones?: IPhone[]
  
constructor(user?: Partial<IUser>) {
  super(User.collectionName, user)
}

fillData(data?: Partial<IUser>) {
  if (data) {
    Object.assign(this, data)
  }

  if (this.phones) {
    this.phones = this.hydrateInterfaceArray(
        Phone, Phone.Build, this.phones
    )
  }
}

getCalculatedPropertiesToInclude(): string[] {
  return ['fullName']
}

getPropertiesToExclude(): string[] {
  return ['password']
}

public get fullName(): string {
  if (this.name.middle) {
    return `${this.name.first} ${this.name.middle} ${this.name.last}`
  }
  return `${this.name.first} ${this.name.last}`
}

async create(id?: string, password?: string, upsert = false) {
  if (id) {
    this._id = new ObjectID(id)
  }

  if (!password) {
    password = uuid()
  }

  this.password = await this.setPassword(password)
    await this.save({ upsert })
  }

  hasSameId(id: ObjectID): boolean {
    return this._id.toHexString() === id.toHexString()
  }
}
```
Note the properties, `getCalculatedPropertiesToInclude` and `getPropertiesToExclude`. These define whether a field should be serialized by the client or allowed to be written to the database.

Serialization and deserialization of data is the concept of transforming data into a format that can be stored or transported. Refer to the _Further reading_ section for links to articles regarding serialization and the JSON data format.

`fullName` is a calculated property, so we don't want to write this value to the database. However, `fullName` is useful for the client. On the other hand, the password property should never be transmitted back to the client, but obviously, we need to be able to save it to the database for password comparison and changes. Upon saving, we pass in the `{ upsert }` object to instruct the database to update records even if partial information is provided.

Remember to provide the complete OpenAI definition.

1. And finally, let's go over `UserCollectionFactory`, which implements `CollectionFactory<T>`:

**server/src/models/user.ts**
```typescript
class UserCollectionFactory extends CollectionFactory<User> {
  constructor(docType: typeof User) {
    super(User.collectionName, docType, ['name.first', 'name.last', 'email'])
  }
  async createIndexes() {
    await this.collection().createIndexes([
      {
        key: {
          email: 1,
        },
        unique: true,
      },
      {
        key: {
          'name.first': 'text',
          'name.last': 'text',
          email: 'text',
        },
        weights: {
          'name.last': 4,
          'name.first': 2,
          email: 1,
        },
        name: 'TextIndex',
      },
    ])
  }
  userSearchQuery(
    searchText: string
  ): AggregationCursor<{ _id: ObjectID; email: string }> {
    const aggregateQuery = [
      {
        $match: {
          $text: { $search: searchText },
        },
      },
      {
        $project: {
          email: 1,
        },
      },
    ]
    if (searchText === undefined || searchText === '') {
      delete (aggregateQuery[0] as any).$match.$text
    }
    return this.collection().aggregate(aggregateQuery)
  }
}
export let UserCollection = new UserCollectionFactory(User)
```

Here, we create a unique index, so another user with the same email won't be able to register. We also create a weighted index, which can assist in writing filter queries. We apply the indexes right after we connect to the database in `index.ts`.

`userSearchQuery` is a somewhat contrived example to demonstrate aggregate queries in MongoDB. It is possible to execute far more sophisticated and high-performance queries using aggregation in MongoDB. You can read more about aggregation in MongoDB at [https://docs.mongodb.com/manual/aggregation](https://docs.mongodb.com/manual/aggregation).

At the bottom of the file, we instantiate a UserCollection and export it, so it can be referenced from anywhere in the application:

**server/src/models/user.ts**
```typescript
export let UserCollection = new UserCollectionFactory(User)
```
Note that `UserCollectionFactory` is not exported, as it is only needed in the `user.ts` file.

Let's see how you can fetch data using the new user model.

***

_This was an excerpt from, Angular for Enterprise-Ready Web Applications, 2nd Edition. You can buy the newest edition of the book at [AngularForEnterprise.com](https://AngularForEnterprise.com)._