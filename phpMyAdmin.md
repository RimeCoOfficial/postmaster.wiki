https://github.com/takayukii/cookbooks/tree/master/phpmyadmin

`nginx::node_proxy`
```json
{
  "nginx": {
    "node_proxy": {
      "http_port": 8080,
      "https_port": 44380,
      "wss_port": 3000,
      "phpmyadmin_name": "phpmyadmin"
    }
  },
  "phpmyadmin": {
    "db_hostname": "mydbinstance.jaeqkkqniuuw.us-west-2.rds.amazonaws.com"
  }
}
```