Why “Model Data?”

From a coding (and cognitive) standpoint, it’s crucial that you can consistently describe “things” both physically (what properties do they have) and behaviorally (what can they do). Once defined, you can then create logic, workflows, and applications that use this information to get work done. Creating reusable models means not having to be explicit about this every time you need to modify/use data.

CRUD - Basic Data Operations
CREATE - Add a record to a data store
READ - Retrieve a record from a data store
UPDATE - Update a record within a data store
DELETE - Remove a record from a data store

`let pg = require('pg');`
`class Location {`

  `constructor(schema) {}`

  `create(record) {`
    `// Run the SQL to save a record`
  `}`
  `delete() {}`
  `update() {}`

`}`

`// Some other module`
`let seattle = new Location();`
`seattle.create({city:'Seattle', ...});`
`seattle.delete();`