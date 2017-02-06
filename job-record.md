
1.remove mongodb database and release disk space 
use temp 
db.runCommand( { dropDatabase: 1 } )
