- A statement in an IAM Policy consists of Sid, Effect, Principal, Action, Resource, and Condition. Version is part of the IAM Policy itself, not the statement.
- IAM User Groups can contain only IAM Users
- **Grant least privilege** Don't give more permissions than user needs
- **IAM Policies** JSON documents that defines a set of permissions for making requests to AWS services, and can be used by IAM Users, User Groups, and IAM Roles
- **IAM Role** An IAM entity that defines a set of permissions for making requests to AWS services, and will be used by an AWS service. Some AWS services need to perform actions on your behalf. To do so, you assign permissions to AWS services with IAM Roles.
[[IAM]]