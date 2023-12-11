## How To Check

In this section, I will describe how to check the API response using CURL, which we can use to send GET or POST requests. 

Using the curl command line we can send GET and POST requests to the API rest URL. 
we just need to take the URL value from Terraform output and update the variable HOST_URL below!
`export HOST_URL=https://7tyhr36hfr5wnelx7mevt6brlu0ualcf.lambda-url.us-east-1.on.aws`

* POST: Sending new value in JSON format and storing this item in DynamoDB.
``` bash 
curl -X POST -H "Content-Type: application/json" ${HOST_URL} \
    --data '{ "task_name": "Read new book", "task_owner": "Anselmo Pfeifer" }'
```
OBS: The output of this command needs to be: "Data persisted successfully"


* GET: Checking the values registered on the DynamoDB table.
```bash 
curl ${HOST_URL} 
```
OBS: The output of this command will be all records in DynamoDB table in JSON format, like the example bellow:
```json
[
  {"task_name": "Read new book", "task_id": "b0ea6d7e7937", "task_owner": "Anselmo Pfeifer"},
  {"task_name": "Make Breakfast", "task_id": "d271f31da2bf", "task_owner": "Anselmo Pfeifer"}
]
```
