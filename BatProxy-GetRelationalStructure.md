1.0  Title 

Get Relational Structure

2.0 	Description 

- The relational structure information is intended to be used to allow a client to decide which columns need to be indexed in subsequent calls. Using resource "Create New Index single Field on table"
- The return is a JSON representation of Tables and columns in the relational data structure.  

3.0	Pre-requisite 

- This transaction assumes that the BAT engine has already been linked to a specific database engine and schema name.  
- There could be more than one schema in a database engine, so the schema name is a required parameter 

4.0	Method 

- GET

5.0	Headers 

- no Auth Token will be required since this layer will be deep inside the network. 

6.0	URL 

- api/batProxy/rdbmsStructure/ 

7.0	URL Parms 
7.1	Required 

- Schema=? Schema Name (database)

7.2	Optional

- Database Instance Name (if schema name is duplicated across instances) 

8.0	Data Parms (JSON Body Sample) 

- None

9.0	Success Response 

- Code - 200
- Body - JSON sample (see below) 

10.0	Failure Response 
10.1	Content

- Code - 402 Invalid Request 
- Desc - If database/schema does not exist 

11.0	Sample Request 

- GET https:\\api\batProxy\rdbmsStructure?schema=FILU 

12.0	Sample Response 

{

 	"table": "Person"

 	"columns": [

 	  {"name": "PersonId", "dataType": "integer", "length": "", "decimals": "0"}

 	, {"name": "FirstNm", "dataType": "varchar", "length": "50", "decimals": "0"}

 	, {"name": "LastNm", "dataType": "varchar", "length": "50", "decimals": "0"}

 	]

}
