```shell
curl -X POST -i http://postmaster.example.com/api/transactional/send -d \
"key=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX\
&message_id=10\
&to_name=joe\
&to_email=joe@example.com\
&pseudo_vars[foo]=bar\
&pseudo_vars[bar]=foo"
```
