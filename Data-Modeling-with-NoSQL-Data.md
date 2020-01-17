NoSQL
A “NoSQL” database is based on document storage. For example, rather than have information about a user, their order history, etc in many tables that you have to join together, a Document database puts all of that information into One Record that you can retrieve very quickly, having all of the data you want at your disposal.

A Mongoose “Schema”

`const players = mongoose.Schema({`
  `name: { type: String, required: true },`
  `position: { type: String, required: true, uppercase: true, enum: ['P', 'C', '1B', '2B', '3B', 'SS', 'LF', 'RF', 'CF'] },`
  `throws: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },`
  `bats: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },`
  `team: { type: String, required: true },`
`});`

Running a local mongodb server
mongod --dbpath=[/PATH/TO/DATA/FOLDER]

The above command will start a mongo db server(once you have it installed). Replace /PATH/TO/DATA/FOLDER with the actual path on your computer where you want mongo to store its data.