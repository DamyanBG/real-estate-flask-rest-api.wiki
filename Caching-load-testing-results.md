Here are load testing results of a simple route - Paginated homes. The testing routes was
/homes/0/10 and /cached-homes/0/10. The test was executed on hosted back end on localhost, connected to Redis instance in Redis 
free and instance of PostgreSQL database in Render. 

Result for the non cached route - /homes/0/10:

![image](https://github.com/DamyanBG/real-estate-flask-rest-api/assets/93829069/5257fb4b-8df3-4e9b-a723-be9fe4126278)

Result for cached route - /cached-routes/0/10:

![image](https://github.com/DamyanBG/real-estate-flask-rest-api/assets/93829069/626d2ec4-407a-4155-bcca-2f5e93abff48)

There is a significant difference.