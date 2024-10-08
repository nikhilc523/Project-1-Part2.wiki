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

**Step 5:** Choose an Instance Type

For the Instance Type, select t2.micro, which is Free Tier eligible.

**Step 6:** Configure Instance Details

Click Next: Configure Instance Details.

Configure any specific details as needed (default settings are usually sufficient for basic setups).

**Step 7:** Add Storage

In the Add Storage section, you can leave the default settings, which typically include an 8GB root volume.

Click Next: Add Tags.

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

Review your configurations.

Click Launch.

If prompted, create or select a key pair for SSH access. Download the key pair file (.pem) and store it securely.

Step 11: Access Your Instance

After launching, navigate back to the Instances tab to see your newly created instance.

Make a note of the Public IPv4 address.
