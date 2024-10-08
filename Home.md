Welcome to the Project-1-Part2 wiki!

# Project Overview
## Brief Description
The Big Bite Project is a web-based platform that showcases diverse meal options available to the Cal State East Bay community. The app highlights global flavors using fresh, locally sourced ingredients, allowing users to explore meal options that reflect the rich culinary diversity of the university’s students. The project aims to create an engaging, responsive platform for students to browse and order food.

## Goals and Objectives
 **Develop a Static Website**: Create a multi-page website with sections like Home, About Us, and Contact, designed to highlight the food offerings at Cal State East Bay.

**Amazon EC2 Deployment**: Deploy the website on a cloud-based Amazon EC2 instance using an Ubuntu Free Tier-eligible AMI to ensure high availability.

**Docker Containerization**: Use Docker to containerize the website, making deployment consistent across different environments.

**Documentation: ** Document the entire setup and deployment process in the GitHub repository's Wiki. This includes detailed steps for setting up the Docker container and deploying it on EC2, along with a YouTube video showcasing the working site.

## Technologies Used
**Amazon EC2: **Cloud server to host and deploy the web app.

**Docker:** Containerization of the app to ensure seamless deployment.

**HTML, CSS, JavaScript:**  Front-end technologies used to build the website.

**Bootstrap:** Framework to create a mobile-friendly, responsive design.

**GitHub:** Source code management, documentation, and project version control.


# Setup Instructions
## Creating an Amazon EC2 Instance
**Step 1:** Log In to AWS Management Console
Go to the [AWS Management Console](https://aws.amazon.com/console/).

Log in with your AWS account credentials. If you don't have an account, you'll need to create one.

**Step 2:** Access the EC2 Dashboard

In the AWS Management Console, use the search bar at the top to type EC2.

Click on EC2 from the search results to navigate to the EC2 Dashboard.

**Step 3:** Launch a New EC2 Instance

Click the Launch Instance button to begin the process of creating a new EC2 instance.

**Step 4:** Choose an Amazon Machine Image (AMI)

In the Choose an Amazon Machine Image (AMI) section, select an Ubuntu AMI (ensure it is Free Tier eligible, such as Ubuntu 22.04 LTS).
<img width="1440" alt="Screenshot 2024-10-08 at 3 09 25 AM" src="https://github.com/user-attachments/assets/33894c32-a5c9-4a9c-989a-06ededa4033d">

**Step 5:** Choose an Instance Type

For the Instance Type, select t2.micro, which is Free Tier eligible.

**Step 6:** Configure Instance Details

Click Next: Configure Instance Details.Configure any specific details as needed (default settings are usually sufficient for basic setups).

**Step 7:** Add Storage

In the Add Storage section, you can leave the default settings, which typically include an 8GB root volume.Click Next: Add Tags.

**Step 8:** Add Tags (Optional)

You can add tags to your instance for better management, such as:
Key: Name
Value: BigBite

**Step 9: **Configure Security Group

In the Configure Security Group step, create a new security group or select an existing one.

Add the following rules to allow necessary traffic:

Type: Custom TCP | Protocol: TCP | Port Range: 8080 | Source: Anywhere (0.0.0.0/0)

Type: SSH | Protocol: TCP | Port Range: 22 | Source: My IP (for security)

**Step 10:** Review and Launch

Review your configurations.Click Launch.

If prompted, create or select a key pair for SSH access. Download the key pair file (.pem) and store it securely.
<img width="1440" alt="Screenshot 2024-10-08 at 3 09 48 AM" src="https://github.com/user-attachments/assets/4130d061-c11f-4ed9-bcb9-8288ca6d51c3">

Step 11: Access Your Instance

<img width="1428" alt="Screenshot 2024-10-08 at 3 10 45 AM" src="https://github.com/user-attachments/assets/216f92ee-89d2-4ee4-8836-024a38b6ba10">

After launching, navigate back to the Instances tab to see your newly created instance.Make a note of the Public IPv4 address.
<img width="1196" alt="Screenshot 2024-10-08 at 3 11 07 AM" src="https://github.com/user-attachments/assets/48ad0d7b-71f0-4dab-b1ae-7481b7263d33">



## Connecting to the EC2 Instance
**Step 1:** Change Key Pair File Permissions
After downloading your key pair (.pem file), open your terminal (Linux or macOS) or SSH client (on Windows, use a tool like Git Bash).
Navigate to the directory where your key pair file is stored.
Run the following command to ensure the file has the correct permissions:`chmod 400 /Users/apple/Downloads/websystems.pem`

Replace `/Users/apple/Downloads/websystems.pem` with the actual path to your .pem file.
This command restricts the permissions on the file so that only you can read it, which is required by SSH for security reasons.

**Step 2:** SSH into Your EC2 Instance
Once the permissions are set, connect to the instance using SSH with the following command: `ssh -i /Users/apple/Downloads/websystems.pem ubuntu@54.161.120.72`

Replace `/path/to/calstate-keypair.pem` with the path to your .pem file. Replace `<your-ec2-public-ip>` with the public IPv4 address of your EC2 instance (you can find this in the AWS EC2 dashboard under Instances).

**Step 3:**Accept the Host Key
When prompted, type yes to accept the host key and continue connecting.

<img width="791" alt="Screenshot 2024-10-08 at 3 44 44 AM" src="https://github.com/user-attachments/assets/312f4cc9-6355-43eb-bb3e-9d8797edf800">
**Step 4:**Verify Connection
After successfully logging in, you’ll be connected to your EC2 instance.
Run basic commands like sudo apt update to verify that everything is set up correctly.
<img width="546" alt="Screenshot 2024-10-08 at 3 44 52 AM" src="https://github.com/user-attachments/assets/434cebe4-84e8-434f-a80f-fa7fb0aff7b2">

Now it is connected to the amazon ec2.
