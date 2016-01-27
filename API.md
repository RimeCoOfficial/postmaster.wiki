```shell
curl -X POST -i http://postmaster.example.com/api/message/request-transactional -d \
"key=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX\
&message_id=1\
&to_name=nemo\
&to_email=nemo@example.com\
&pseudo_vars[foo]=bar"
```
