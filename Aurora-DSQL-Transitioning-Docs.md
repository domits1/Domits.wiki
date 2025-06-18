Since 17-6 we've been starting to integrate our current database into Aurora's DSQL database. (see issue [1983](https://github.com/domits1/Domits/issues/1983)) This is because DynamoDB can't make complex queries to add things like filters. Its not possible to index a query which compares multiple tables. For our current dev team, it is important to know how to use this new way of our Database to know how to work with it. We use a ORM to connect to the database in the Lambda functions.

**This documentation page assumes that you have basic SQL knowledge. If not, make yourself familiar by vising the [DBA Roadmap](https://roadmap.sh/postgresql-dba)**

# How to connect to the Database?
1. Login your AWS Console.
2. Head to Aurora DSQL
3. Select region `eu-west-2 (London)` as your region to access Aurora DSQL
4. Hover to Clusters
5. Select `6qabud3emiqhbfkh2h4ttwz35i in eu-west-2 (London)`
6. Press Connect, and click _**open in CloudShell**_
7. Press Connect as admin, and click Launch CloudShell
8. Now click Run command to run the command


You are now connected in the Database. 
You can now use your SQL commands to explore the database.

> [!WARNING]  
> When clicking Connect, do not get/use a token to connect to the Database. This is because a Token will not expire and if a token is generated, it won't refresh and the one in control of the token has complete access over our database.

# How to connect in a Database scheme?
Assuming you have a CloudShell console open with postgres (Check How to connect to the Database? if you didn't), follow these steps to use a scheme.
1. In your shell, type `\dn`
2. This shows a List of schemas. For this example, we are connecting with the Test schema (If this doesn't exist, use another schema which your CLI shows you).
3. Type `set search_path to test`, and eventually type `\d` to get a overview of the current tables in the database.

> [!NOTE]  
> PostgreSQL does not accept backward slashes (/) and only forward slashes (\) as syntax. Do keep in mind if you use commands that result in no response back, that you probably missed a semicolon (;) or used a backward slash instead of a forward slash
