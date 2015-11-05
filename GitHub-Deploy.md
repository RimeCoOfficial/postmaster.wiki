## IAM
### Create `User`
`GitHub.postmaster`

### Inline Policies
`opsworks:CreateDeployment`
```json
{
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "opsworks:CreateDeployment",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "opsworks:UpdateApp",
      "Resource": "*"
    }
  ]
}
```

## GitHub - Services `AWS OpsWorks`
    |     |
--- | --- |
App | [[OpsWorks: app]] **OpsWorks ID**
Stack | [[OpsWorks: stack]] **OpsWorks ID**
Branch name | `master`
GitHub api url | |
Aws access key | ABCDEFGHIJKLMNOPQRST
Aws secret access key | ∗∗∗∗∗∗∗∗∗∗∗∗∗∗∗∗
GitHub token | |

- [x] Active
