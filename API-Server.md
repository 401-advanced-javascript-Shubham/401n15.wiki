Joining Data/Documents in Mongo
There are definitely other scenarios where you’ll want data to be joined in real time. Take for example, a sports team, where you have a list of teams and a list of players. Generally speaking, players only play on one team at a time. So when modeling a team with a list of players, it would be advantageous to somehow link those two collections together.

Note that noSQL Databases don’t really join, and doing so generally is considered an anti-pattern. Ensure that you’re modeling things in the most logical way for this data store.

populate() is a method we can use in Mongoose to connect 2 collections
Method 1: physically joining using a reference to another collection
Method 2: Virtual Population
Create a virtual field in a document pointed to a field in another one.
In pre('find') you do a collection “on the fly” which can be more efficient than storing the relation.
Pre and Post hooks (middleware)
Mongoose allows you to inject logic at various points in the lifecycle of a data record.
User can perform validation, normalization

Direct population reference
`const personSchema = Schema({`
  `_id: Schema.Types.ObjectId,`
  `name: String,`
  `age: Number,`
  `stories: [{ type: Schema.Types.ObjectId, ref: 'Story' }]`
`});`

`const storySchema = Schema({`
  `author: { type: Schema.Types.ObjectId, ref: 'Person' },`
  `title: String,`
  `fans: [{ type: Schema.Types.ObjectId, ref: 'Person' }]`
`});`