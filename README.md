# Automated EC2 Instance Creation with AWS CLI

This project contains a Bash script that uses the AWS CLI to create an Amazon EC2 instance with predefined settings. The script checks whether the AWS CLI is installed, installs AWS CLI v2 on supported Linux systems when it is missing, launches the instance, and waits until the instance reaches the `running` state.

## Features

- Checks whether the AWS CLI is available.
- Installs AWS CLI v2 if it is not found.
- Creates an EC2 instance using the AWS CLI.
- Applies a `Name` tag to the instance.
- Waits for the instance to become ready.
- Uses `set -euo pipefail` to stop when an unexpected command or variable error occurs.

## Project Structure

```text
.
|-- create_ec2.sh
`-- README.md
```

## Prerequisites

- A Linux environment with Bash. Windows users can run the script through WSL, Git Bash with the required Linux tools, or a Linux machine.
- `curl`, `unzip`, and `sudo` access. The script installs `unzip` through `apt-get` if required.
- An AWS account with permission to create EC2 instances.
- An existing EC2 key pair.
- An existing subnet and security group in the target AWS region.
- AWS credentials configured before running the script. The script installs the AWS CLI, but it does not run `aws configure` automatically.

Verify the AWS CLI configuration with:

```bash
aws sts get-caller-identity
```

Set a default region if one is not already configured:

```bash
aws configure set region <your-aws-region>
```

## Configuration

Before running the script, update the values in the `main` function in `create_ec2.sh`:

```bash
AMI_ID="your-ami-id"
INSTANCE_TYPE="t3.micro"
KEY_NAME="your-key-pair-name"
SUBNET_ID="your-subnet-id"
SECURITY_GROUP_IDS="your-security-group-id"
INSTANCE_NAME="Shell-Script-EC2-Demo"
```

Make sure that the AMI, key pair, subnet, and security group all belong to the same AWS region. The AMI ID in the script is region-specific and may not be available in your region.

## Usage

1. Clone or download this project.
2. Change to the project directory:

	```bash
	cd Shell-script-ec2
	```

3. Make the script executable:

	```bash
	chmod +x create_ec2.sh
	```

4. Run the script:

	```bash
	./create_ec2.sh
	```

The script prints the instance ID and continues checking its state every 10 seconds until it is `running`.

## AWS Permissions

The AWS identity used to run the script generally needs permission to perform the following actions:

- `ec2:RunInstances`
- `ec2:DescribeInstances`
- `ec2:DescribeSubnets`
- `ec2:DescribeSecurityGroups`
- `ec2:CreateTags`

Your organization may use a more restrictive policy. Follow the principle of least privilege and use an IAM role or profile instead of storing access keys in the script.

## Important Notes

- Running the script creates a billable AWS resource.
- The script does not terminate the instance. Terminate it when it is no longer needed:

  ```bash
  aws ec2 terminate-instances --instance-ids <instance-id>
  ```

- The selected security group controls network access. Do not open SSH or other ports to the entire internet unless required.
- The installation step currently targets 64-bit Linux and Debian/Ubuntu-style package management through `apt-get`.
- The script expects a single security group ID in `SECURITY_GROUP_IDS`. Although the source comment mentions space-separated IDs, multiple IDs should be passed as separate AWS CLI arguments rather than as one quoted value.

## Troubleshooting

### `Unable to locate credentials`

Configure credentials with an AWS profile, environment variables, or an IAM role, then verify access with `aws sts get-caller-identity`.

### `InvalidAMIID.NotFound`

Use an AMI ID that exists in the configured AWS region.

### `InvalidKeyPair.NotFound`

Set `KEY_NAME` to the name of an existing EC2 key pair in the target region.

### `UnauthorizedOperation`

Ask an administrator to grant the required EC2 permissions or use an identity with the appropriate access.

