## IAM Users & Groups

- **IAM** = Identity and Access Management, Global service
- **Root account** created by default, shouldn’t be used or shared
- **Users** are people within your organization, and can be grouped
- **Groups** only contain users, not other groups
- Users don’t have to belong to a group, and user can belong to multiple groups

## IAM: Permissions

- **Users or Groups** can be assigned JSON documents called policies
- policies define the permissions of the users
- In AWS you apply the least privilege principle: don’t give more permissions than a user needs

## IAM Policies Structure

 - **Consists of**
	 - **Version**: policy language version, always include “2012 -10 - 17”
	 - **Id**: an identifier for the policy (optional)
	 - **Statement**: one or more individual statements (required)
 
 - Statements consists of
	 - **Sid**: an identifier for the statement (optional)
	 - **Effect**: whether the statement allows or denies access (Allow, Deny)
	 - **Principal**: account/user/role to which this policy applied to
	 - **Action**: list of actions this policy allows or denies
	 - **Resource**: list of resources to which the actions applied to
	 - *Condition*: conditions for when this policy is in effect (optional)  
     
- ```json
  {
  "Version": "2012-10-17",
  "Id": "S3-Account-Permissions",
  "Statement": [
    {
      "Sid": "1",
      "Effect": "Allow",
      "Principal": {
        "AWS": ["arn:aws:iam::123456789012:root"]
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": ["arn:aws:s3:::mybucket/*"]
    }
  ]
}
  ```


 
## IAM Roles for Services
- A **temporary** identity that can be assumed.
- Some AWS service will need to perform actions on your behalf
- To do so, we will assign **permissions** to AWS services with **IAM Roles**
- **IAM Role** → A borrowed identity for a task
## IAM Security Tools
- IAM Credentials Report (account-level)
	- a report that lists all your account's users and the status of their various credentials
- IAM Access Advisor (user-level)
	- Access advisor shows the service permissions granted to a user and when those services were last accessed.
	- You can use this information to revise your policies.
## IAM Guidelines & Best Practices

- Don’t use the root account except for AWS account setup
- One physical user = One AWS **USER**
- **Assign users to groups** and assign permissions to groups
- Create a strong password policy
- Use and enforce the use of **Multi Factor Authentication (MFA)**
- Create and use **Roles** for giving permissions to AWS services
- Use Access Keys for Programmatic Access (CLI / SDK)
- Audit permissions of your account using IAM Credentials Report & IAM Access Advisor
- **Never share IAM users & Access Keys**

## IAM  – Summary
- **Users**: mapped to a physical user, has a password for AWS Console
- **Groups**: contains users only
- **Policies**: JSON document that outlines permissions for users or groups
- **Roles**: for EC2 instances or AWS services
- **Security**: MFA + Password Policy
- **AWS CLI**: manage your AWS services using the command-line
- **AWS SDK**: manage your AWS services using a programming language
- **Access Keys**: access AWS using the CLI or SDK
- **Audi**t: IAM Credential Reports & IAM Access Advisor
##
[[IAM QUIZ]]