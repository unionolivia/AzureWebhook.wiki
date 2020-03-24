Welcome to the AzureWebhook wiki!


Add an Appointment
Example request as shown below:

curl -X POST \
    "http://stark-chamber-84276.herokuapp.com/api/appointment" \
    -H "Content-Type: application/json" \
    -d '{"extension":{"extension_id":2},"email":"smith@gmail.com","available_time":"17:00","fullname":"smith john","states":"lagos","pastor_id":1,"reasons":"I want help from the lord"}'
Example response (200):

{
    "data": {
        "id": 3,
        "fullname": "Adekunle gold",
        "email": "yomi@gmail.com",
        "state": "lagos",
        "phone": null,
        "available_time": "2020-03-14 17:00",
        "message": null,
        "created_at": "2020-03-16 13:09:56",
        "updated_at": "2020-03-16 13:09:56",
        "extension": "VI"
    }
}
