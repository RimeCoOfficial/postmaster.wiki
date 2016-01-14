```
curl -X POST -i http://postmaster.example.com/api/transaction/send -d \
  "key=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX&\
  message_id=10&\
  to_name=joe&\
  to_email=joe@example.com&\
  subject[test]=Test&\
  body[foo]=bar&\
  body[bar]=foo"
```
