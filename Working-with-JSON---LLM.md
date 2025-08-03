
## Code
```
const raw = $json["text"];
const raw_json = raw.replace(/```json\n?|```/g, "").trim();

const my_json = JSON.parse(raw_json);

return {
  book_id: my_json.book_id,
  signed_by: my_json.signed_by,
  signed_position: my_json.signed_position,
  contact: {
    "phone": my_json.contact_phone,
    "email": my_json.contact_email,
  }
}
```