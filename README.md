☁️ AWS Cloud Security with IAM

📌 Project Overview

This project focuses on securing AWS cloud resources using Identity and Access Management (IAM).

The objective was to implement role-based access control by creating IAM users, groups, and custom JSON policies to manage permissions for Development and Production EC2 instances.

Through this hands-on project, I explored how AWS IAM helps organizations protect cloud infrastructure by ensuring users can access only the resources they are authorized to manage.

🎯 Project Objectives

- Understand AWS Identity and Access Management (IAM).
- Launch and configure Amazon EC2 instances.
- Organize resources using AWS tags.
- Create custom IAM policies using JSON.
- Configure IAM users and user groups.
- Assign permissions through IAM policies.
- Restrict access based on EC2 resource tags.
- Apply the Principle of Least Privilege.
- Validate permissions using the IAM Policy Simulator.

🛠️ AWS Services & Technologies

Service / Technology| Purpose
Amazon EC2| Create and manage cloud-based virtual machines
AWS IAM| Manage users, groups, and permissions
IAM Policies| Define access permissions using JSON
Resource Tags| Identify Development and Production resources
IAM Policy Simulator| Test and validate IAM permissions
JSON| Define custom IAM permission policies

🏗️ Project Architecture

The project follows this access-control workflow:

                 AWS ACCOUNT
                      |
                      |
                 AWS IAM
                      |
               IAM User Group
                      |
               Custom IAM Policy
                      |
               Development User
                      |
              EC2 Resource Access
                 /         \
                /           \
       Development        Production
         Instance           Instance
            |                  |
       Access Allowed      Access Denied

⚙️ Implementation Steps

1. Launch Amazon EC2 Instances

Created two EC2 instances representing different environments:

- Development Instance
- Production Instance

2. Configure EC2 Resource Tags

Assigned tags to identify and organize the EC2 instances.

Example:

Key| Value
Name| Development Instance
Env| development
Name| Production Instance
Env| production

3. Create a Custom IAM Policy

Created a custom JSON IAM policy to control access to EC2 resources.

The policy:

- Allows EC2 actions on resources tagged "Env=development".
- Allows EC2 Describe actions.
- Explicitly denies "ec2:CreateTags" and "ec2:DeleteTags".

4. Create IAM User Group

Created a dedicated IAM group named "nextwork-dev-group" to manage intern permissions centrally.

5. Create IAM User

Created a dedicated IAM user and added it to the appropriate IAM group.

6. Configure AWS Account Alias

Created an account alias to simplify the IAM user sign-in process.

7. Test IAM User Permissions

Logged in using the newly created IAM user and tested access to both EC2 instances.

Testing Results:

Resource| Tested Action| Result
Production EC2| Stop Instance| Access Denied
Development EC2| Stop Instance| Allowed

This demonstrated how IAM policies can restrict access to sensitive production resources while allowing authorized development operations.

8. IAM Policy Simulator

Explored the AWS IAM Policy Simulator to evaluate IAM permissions without performing actions on actual EC2 instances.

This provides a safer way to test permission configurations.

📄 IAM Policy (JSON)

The following is the custom IAM policy created during this project:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "ec2:ResourceTag/Env": "development"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "ec2:Describe*",
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": [
        "ec2:DeleteTags",
        "ec2:CreateTags"
      ],
      "Resource": "*"
    }
  ]
}

💡 Key Learnings

Through this project, I gained practical knowledge of:

- AWS Identity and Access Management.
- IAM users, groups, and policies.
- JSON-based permission management.
- EC2 resource tagging.
- Conditional access control using resource tags.
- Principle of Least Privilege.
- AWS Account Aliases.
- IAM Policy Simulator.
- Securing cloud infrastructure through controlled access.

🏁 Conclusion

Completing this project helped me understand how AWS IAM can be used to secure cloud infrastructure and manage user permissions effectively.

I gained hands-on experience in creating IAM users, configuring policies, organizing resources, and testing access permissions across different environments.

This project was an important step in strengthening my practical AWS and Cloud Security knowledge as part of my journey toward becoming a Cloud & DevOps Engineer.
