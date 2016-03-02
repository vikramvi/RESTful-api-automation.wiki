Welcome to the RESTful-api-automation wiki!


vikram.wunderlist@outlook.com

curl -i -H "X-Access-Token: aaa1a1346e49c73fd0a189f604ea04a9e4b1ee4b044102048ce3ff0ce48d" -H "X-Client-ID: b932dc1dbb789fe275ea" -X GET a.wunderlist.com/api/v1/user

curl -i -H "X-Access-Token: aaa1a1346e49c73fd0a189f604ea04a9e4b1ee4b044102048ce3ff0ce48d" -H "X-Client-ID: b932dc1dbb789fe275ea"  -X GET a.wunderlist.com/api/v1/lists	

curl -i -H "X-Access-Token: aaa1a1346e49c73fd0a189f604ea04a9e4b1ee4b044102048ce3ff0ce48d"  -H "X-Client-ID: b932dc1dbb789fe275ea" -H "Content-Type: application/json; charset=utf-8" -X GET a.wunderlist.com/api/v1/tasks?list_id=231294978