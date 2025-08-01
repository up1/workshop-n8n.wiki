# Workshop chatbot with LINE

## Parse response from LINE Message API
```
let requests
let message = {}
for (const item of $input.all()) {
  requests = item.json.body
}
if ('events' in requests) {
  if ('message' in requests['events'][0]) {
    if (requests['events'][0]['message']['type'] == 'text' &&
        'text' in requests['events'][0]['message']) {
      message = {
        'text': requests['events'][0]['message']['text'],
        'replyToken': requests['events'][0]['replyToken']
      }
    }
  }
}
return message
```

Result
```
[
    {
    "text": "Hello",
    "replyToken": "d6a242a2b80f48fb9ac66adedf35f5d7"
    }
]
```

## Reply to LINE

HTTP Header
* Content-Type=application/json
* Authorization=BEARER <TOKEN>


HTTP Body
```
{
  "replyToken": "{{$node["Code"].json["replyToken"]}}",
  "messages": [
    {
      "type": "text",
      "text": "{{$node["Code"].json["text"]}}"
    }
  ]
}
```