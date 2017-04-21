Welcome to the doesnotexist wiki!

How to Build and Run?

You need Java and maven

For quick build and run I recommend you to build a JAR with dependencies

Build:
mvn clean compile assembly:single

Run:
java -jar target/LuceneFieldDoesNotExist-1.0-SNAPSHOT-jar-with-dependencies.jar

Output:
field_names: title source author 
field_names: title origin author 
Query 'source' Field Exists using native Lucene way.
Query: source:*
Found 1 docs.
1. Title=First Title author=anonymous
Query 'author' Field Exists using meta field 'field_names'.
Query: +field_names:author
Found 2 docs.
1. Title=First Title author=anonymous
2. Title=Second Title author=Spear
Query 'origin' Field Does Not Exist using meta field 'field_names'.
Query: +field_names:* -field_names:origin
Found 1 docs.
1. Title=First Title author=anonymous
