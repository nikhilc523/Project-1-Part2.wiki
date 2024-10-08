Welcome to the Project-1-Part2 wiki!

# Project Overview
## Brief Description
The Big Bite Project is a web-based platform that showcases diverse meal options available to the Cal State East Bay community. The app highlights global flavors using fresh, locally sourced ingredients, allowing users to explore meal options that reflect the rich culinary diversity of the university’s students. The project aims to create an engaging, responsive platform for students to browse and order food.

## Goals and Objectives
 **Develop a Static Website**: Create a multi-page website with sections like Home, About Us, and Contact, designed to highlight the food offerings at Cal State East Bay.

**Amazon EC2 Deployment**: Deploy the website on a cloud-based Amazon EC2 instance using an Ubuntu Free Tier-eligible AMI to ensure high availability.

**Docker Containerization**: Use Docker to containerize the website, making deployment consistent across different environments.

**Documentation**: Document the entire setup and deployment process in the GitHub repository's Wiki. This includes detailed steps for setting up the Docker container and deploying it on EC2, along with a YouTube video showcasing the working site.

## Technologies Used
**Amazon EC2**: Cloud server to host and deploy the web app.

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

**Step 9**: Configure Security Group

In the Configure Security Group step, create a new security group or select an existing one.

Add the following rules to allow necessary traffic:

**Type**: Custom TCP | Protocol: TCP | Port Range: 8080 | Source: Anywhere (0.0.0.0/0)

**Type**: SSH | Protocol: TCP | Port Range: 22 | Source: My IP (for security)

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

Once the permissions are set, connect to the instance using SSH with the following command: `ssh -i /path/to/calstate-keypair.pem <your-ec2-public-ip>`

Replace `/path/to/calstate-keypair.pem` with the path to your .pem file. Replace `<your-ec2-public-ip>` with the public IPv4 address of your EC2 instance (you can find this in the AWS EC2 dashboard under Instances).

**Step 3**: Accept the Host Key

When prompted, type yes to accept the host key and continue connecting.

<img width="791" alt="Screenshot 2024-10-08 at 3 44 44 AM" src="https://github.com/user-attachments/assets/312f4cc9-6355-43eb-bb3e-9d8797edf800">

**Step 4**: Verify Connection

After successfully logging in, you’ll be connected to your EC2 instance.
Run basic commands like sudo apt update to verify that everything is set up correctly.

<img width="546" alt="Screenshot 2024-10-08 at 3 44 52 AM" src="https://github.com/user-attachments/assets/434cebe4-84e8-434f-a80f-fa7fb0aff7b2">

Now it is connected to the amazon ec2.


# Docker Setup

Creating the Dockerfile
The Dockerfile is the blueprint for creating the Docker image. It specifies the base image, copies necessary files (HTML, CSS, JS, images), and sets up the Nginx web server to host the static content for the Cal State East Bay Food App.

Below is the Dockerfile code, with explanations for each part:

### Dockerfile

`# Use a specific version of the official Nginx image`

`FROM nginx:1.23`

`# Copy the HTML files to the Nginx HTML directory`

`COPY ./home.html /usr/share/nginx/html/home.html`

`COPY ./about.html /usr/share/nginx/html/about.html`

`COPY ./contact.html /usr/share/nginx/html/contact.html`

`COPY ./sample.html /usr/share/nginx/html/sample.html` # Copy CSS files to the Nginx HTML directory`

`COPY ./style.css /usr/share/nginx/html/style.css`

`COPY ./responsive-style.css /usr/share/nginx/html/responsive-style.css`

`COPY ./contact.css /usr/share/nginx/html/contact.css`

`# Copy JavaScript files to the Nginx HTML directory` `COPY ./js/main.js /usr/share/nginx/html/js/main.js`

`# Copy images to the Nginx HTML directory` `COPY ./imgs /usr/share/nginx/html/imgs`

`# Copy screenshots to the Nginx HTML directory` `COPY ./Screenshot /usr/share/nginx/html/Screenshot`

`# Copy the custom Nginx configuration file` `COPY ./default.conf /etc/nginx/conf.d/`

`# Expose port 80` `EXPOSE 80`

## Explanation of Each Line:

`FROM nginx:1.23:` This specifies the base image as Nginx version 1.23, a stable version for web server usage.

`COPY ./home.html /usr/share/nginx/html/home.html: `Copies the home.html file from your local directory to the Nginx HTML directory within the container.

`COPY ./about.html /usr/share/nginx/html/about.html:` Copies the about.html file to the container.

`COPY ./contact.html /usr/share/nginx/html/contact.html:` Copies the contact.html file.

`COPY ./sample.html /usr/share/nginx/html/sample.html:` Copies the sample.html file.

`COPY ./style.css /usr/share/nginx/html/style.css:` Copies the main CSS file.

`COPY ./responsive-style.css /usr/share/nginx/html/responsive-style.css:` Copies the responsive CSS.

`COPY ./contact.css /usr/share/nginx/html/contact.css: `Copies the contact CSS.

`COPY ./js/main.js /usr/share/nginx/html/js/main.js:` Copies the JavaScript file to the container’s Nginx HTML directory.

`COPY ./imgs /usr/share/nginx/html/imgs:` Copies the images folder into the container.

`COPY ./Screenshot /usr/share/nginx/html/Screenshot:` Copies the Screenshot folder.

`COPY ./default.conf /etc/nginx/conf.d/:` Copies a custom Nginx configuration file to configure the web server.

`EXPOSE 80:` Exposes port 80 so the web server is accessible to users via HTTP.

## Building the Docker Image
Follow these steps to build your Docker image from the Dockerfile:

### Navigate to Your Project Directory

Open your terminal and navigate to the directory where your Dockerfile and project files are located.` cd path/to/your/project-directory`

### Build the Docker Image

Use the docker build command to create an image from your Dockerfile. Replace your-image-name with your desired image name: `docker build -t your-image-name .`

Expected Output:

<img width="777" alt="Screenshot 2024-10-08 at 3 58 48 AM" src="https://github.com/user-attachments/assets/5cc57b46-edcf-4116-b751-a30ec48c6446">


After the build process is complete, check the list of available Docker images : `docker images`

**Expected Output:**

You should see your newly created image in the list:

<img width="693" alt="Screenshot 2024-10-08 at 4 07 50 AM" src="https://github.com/user-attachments/assets/47000350-f8f5-4a2b-933b-044c6dfe4e60">

### Run the Docker Container

Use the following command to run the Docker container, exposing port 80: `docker run -d -p 8080:80 your-image-name`

<img width="524" alt="Screenshot 2024-10-08 at 5 28 01 AM" src="https://github.com/user-attachments/assets/32afa7b8-dea1-4c77-9586-019e45982a2f">

**-d**: Runs the container in detached mode (in the background).

**-p** 8080:80: Maps port 8080 on your local machine to port 80 in the container.
### Verify the Website

Once the container is running, open your browser and navigate to: http://localhost:8080

You should see your static web content running inside the Docker container.

<img width="1436" alt="Screenshot 2024-10-08 at 3 59 39 AM" src="https://github.com/user-attachments/assets/d6083097-c5c4-4d89-9678-92f11d23e72e">

## Pushing the Docker Image to Docker Hub

After building your Docker image locally, you need to push it to Docker Hub so it can be deployed to other machines, such as an Amazon EC2 instance. Below are the steps to push your image to Docker Hub.

**Step 1:** Log in to Docker Hub
First, log in to Docker Hub from the terminal. You need to have a Docker Hub account for this. Type command `docker login`

You will be prompted to enter your Docker Hub username and password. After logging in successfully, you will see a confirmation message.

<img width="714" alt="Screenshot 2024-10-08 at 4 47 52 AM" src="https://github.com/user-attachments/assets/5bb550ac-de3f-4e09-a784-5c9628ae7e82">

**Step 2:** Tag the Docker Image

<img width="704" alt="Screenshot 2024-10-08 at 4 19 38 AM" src="https://github.com/user-attachments/assets/7f2d85b8-37ae-44da-9719-a0b396414a00">

Docker images need to be tagged with the repository name before they can be pushed to Docker Hub. 

The tag format is:`docker tag <image-id> <docker-username>/<repository-name>:<tag>`

For example, if your image ID is abc123456789 and your Docker Hub username is your-username, you can tag it as follows:
`docker tag abc123456789 your-username/bigbites:latest` This command associates the image with the repository your-username/bigbites and gives it the latest tag.

**Step 3:** Push the Docker Image to Docker Hub

Once the image is tagged, you can push it to Docker Hub using the docker push command. `docker push nikhilc18/bigbites:latest`

Expected Output:

You will see the progress of your image being uploaded to Docker Hub. It will look something like this:

<img width="729" alt="Screenshot 2024-10-08 at 4 15 44 AM" src="https://github.com/user-attachments/assets/9382e809-b7ca-4f46-83f6-0dd2b926a071">

**Step 4:** Verify on Docker Hub

Navigate to Docker Hub and log in to your account.

* Go to your Repositories section.
* You should see your newly pushed image (big bites) listed under your repositories.
* Clicking on the repository will show the image, its tags, and the command to pull it.

<img width="1438" alt="Screenshot 2024-10-08 at 4 18 40 AM" src="https://github.com/user-attachments/assets/d96f56f8-af12-4659-a611-438fd022f433">



### Summary of Commands
* Log in to Docker Hub: `docker login`
* `docker tag abc123456789 your-username/image_name:latest`
* Push the image to Docker Hub: `docker push your-username/image_name:latest`


# Deploying Docker on EC2

## Installing Docker on EC2

To install Docker on your Amazon EC2 instance, follow these steps:

**Update the Package Repository:** Begin by updating the package repository to ensure you have the latest information about available packages.`sudo apt-get update`

**Install Required Packages**: Install packages that allow apt to use packages over HTTPS. Command: `sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`

<img width="1214" alt="Screenshot 2024-10-08 at 4 42 48 AM" src="https://github.com/user-attachments/assets/98b58f88-3e74-4d6c-b34f-cdfa8a23d491">
<img width="867" alt="Screenshot 2024-10-08 at 4 43 34 AM" src="https://github.com/user-attachments/assets/ab37bcd0-b60d-49bc-a65d-79d8ab3a467e">



**Add Docker’s Official GPG Key:** This ensures that the software is coming from a trusted source. Command :`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

**Set up the Stable Repository**: Add the Docker repository to your system. Command :`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`

**Update the Package Repository Again:** After adding the Docker repository, update the package index again. Command: `sudo apt-get update`

**Install Docker**: Finally, install Docker on your EC2 instance. Command: `sudo apt-get install docker-ce`

**Verify Docker Installation**: To check if Docker is installed correctly, run the following command: `sudo docker --version`

<img width="416" alt="Screenshot 2024-10-08 at 4 45 08 AM" src="https://github.com/user-attachments/assets/4c45a3db-3a1d-4e8f-ba57-7d70bddff7a6">

Expected Output: You should see the installed version of Docker, e.g., Docker version 20.10.7, build f0df350.



Configure Docker Permissions: To manage Docker as a non-root user, add your user to the docker group. `sudo usermod -aG docker $USER`
**Note:** Log out and log back in for this to take effect.

## Pulling Docker Image from Docker Hub

To pull your Docker image from Docker Hub to the EC2 instance, follow these steps:

Log into Your Docker Hub Account (Optional): If your image is private, you need to log in to Docker Hub. Command :`docker login`

Enter your Docker Hub username and password when prompted.

<img width="714" alt="Screenshot 2024-10-08 at 4 47 52 AM" src="https://github.com/user-attachments/assets/61499a4b-a29f-47b0-b011-41140742b024">

**Pull the Docker Image:** Use the docker pull command to download your Docker image from Docker Hub. Replace your_username/your_image_name with the appropriate image name. Command: `docker pull your_username/your_image_name`


**Expected Output:** You should see progress messages indicating the layers being downloaded and a confirmation once the image is pulled successfully.

<img width="744" alt="Screenshot 2024-10-08 at 4 50 07 AM" src="https://github.com/user-attachments/assets/10479ed5-2ef0-4db3-8b2c-1fb3758cf8e9">


## Running the Docker Container on EC2

To run your Docker container on the EC2 instance, follow these steps:

Run the Docker Container: Use the docker run command to start your container. Adjust the port mapping as needed (e.g., map port 8080 of the container to port 8080 of the host). Command : `docker run -d -p 8080:8080 your_username/your_image_name`

**Expected Output:** You should see a container ID confirming that your container is running in detached mode.

<img width="620" alt="Screenshot 2024-10-08 at 4 59 02 AM" src="https://github.com/user-attachments/assets/571933d5-ef4f-47fd-bf0d-45926364e665">


Access the Application: Open a web browser and navigate to http://your-ec2-instance-ip:8080 to access your application. Here my public ip address is `54.161.120.72`. We can access the website at http://54.161.120.72:8080/

<img width="1436" alt="Screenshot 2024-10-08 at 4 59 40 AM" src="https://github.com/user-attachments/assets/2c90e262-bf66-4ffd-8bf6-149a7843b40f">


# Testing the Deployment

## Accessing the Deployed Application

After successfully deploying your Docker container on the Amazon EC2 instance, you can access the application via a web browser using the following steps:

**Open a Web Browser:** Launch your preferred web browser (e.g., Chrome, Firefox, Safari).

**Enter the URL**: Type the following URL format in the address bar: `http://<ec2-public-ip>:<port>`
`Replace <ec2-public-ip`> with your EC2 instance's public IP address (e.g., 54.161.120.72) and <port> with the port number you mapped to your Docker container (e.g., 8080 or 8081).

For example, if you are using port 8080, the URL would look like this: http://54.161.120.72:8080 Or if you are using port 8081: http://54.161.120.72:8081

**Press Enter**: Hit the Enter key to navigate to the URL.

**View the Application:** You should see your deployed food app running in the browser.

**Expected Outcome**

Once you access the URL, the web application should load successfully, displaying the homepage or the relevant content of your app. If everything is set up correctly, you will be able to interact with the features of the application.

## Screenshots
Below are examples of what the application looks like in the browser. (You can insert screenshots of your application running here)



## Example of the homepage of the Bigbites website.

<img width="1437" alt="Screenshot 2024-10-08 at 5 06 42 AM" src="https://github.com/user-attachments/assets/85982327-a45c-48a5-b9e9-f02858b82bc4">

<img width="1347" alt="Screenshot 2024-10-08 at 5 06 58 AM" src="https://github.com/user-attachments/assets/083b88c1-3ca9-4bcf-90ab-b739b84be26f">



## Example of the About Us page of the Bigbites Websites

<img width="1438" alt="Screenshot 2024-10-08 at 5 07 13 AM" src="https://github.com/user-attachments/assets/d5f5c2ec-9cf7-4561-ad13-4cd4423c0385">
<img width="1439" alt="Screenshot 2024-10-08 at 5 07 24 AM" src="https://github.com/user-attachments/assets/7f46f972-5ca6-4082-9003-3a09f6710e25">
<img width="1440" alt="Screenshot 2024-10-08 at 5 07 37 AM" src="https://github.com/user-attachments/assets/3e02f36e-4e14-41ee-9483-f7bef01ab793">
<img width="1440" alt="Screenshot 2024-10-08 at 5 07 47 AM" src="https://github.com/user-attachments/assets/6610bc7e-5a17-4358-9b4b-4901c6d96edd">


## Example of the Contact page of the Bigbites Websites

<img width="1439" alt="Screenshot 2024-10-08 at 5 08 15 AM" src="https://github.com/user-attachments/assets/502d2ef4-21c0-422a-81d1-3d07a9bacc74">

<img width="1432" alt="Screenshot 2024-10-08 at 5 08 44 AM" src="https://github.com/user-attachments/assets/a20abb9f-416f-4cb5-a667-4722ba4f7c42">

# Special Issue 1: Data Loss when an EC2 Instance Stops Running

When you stop an EC2 instance, your data that is stored on the instance store (ephemeral storage) is lost because this storage is temporary. However, there are methods to preserve your instance and its data to avoid data loss.

## Solution: Create an AMI and Store it in S3

### Create an Amazon Machine Image (AMI):

You can freeze your instance by creating an AMI. The AMI is a snapshot of your instance that captures all data and settings. When you restart, you can launch a new instance based on this AMI.

** Steps to create an AMI:**

* Go to the EC2 dashboard in AWS.
* Right-click on the instance you want to save.
* Select Image > Create Image.
* Configure the image details, such as name and description.
* Once created, this image is stored in the AWS Elastic Block Store (EBS).

###  Exporting the AMI to Amazon S3:

You can store the AMI in Amazon S3 for long-term backup or for exporting it outside AWS.

Documentation link: Exporting EC2 Instances.

**Steps:**

* Use the EC2 CLI to export the AMI or go to the EC2 console and export it.
* Define the S3 bucket for storage.
* Reinstating or Duplicating the Instance:

After creating and exporting an AMI, you can later launch a new EC2 instance from the saved AMI. This creates a new instance with the same configuration and data as the original one.

### You can do this by:
* Going to the AMIs section under EC2.
* Selecting the stored AMI.
* Clicking Launch to spin up a new instance.

## Costs Involved:

** Amazon S3 storage: **You will be charged for the amount of space the AMI takes up in S3, as well as any data transfers.

** EBS snapshot costs:** If you create snapshots of EBS volumes, you will incur charges for the storage of the snapshot.





#  YouTube Video Documentation
Link to the YouTube video demonstrating the deployment process : https://youtu.be/gJpJ8b_uVkc
## Video Overview
The video covers the following key topics:

### Creating and Deploying a Docker Image:

Steps to create a Docker image, run it locally, and push it to Docker Hub.Instructions on how to run the Docker image on an Amazon EC2 instance.

### Website Demonstration:

A walkthrough of the web application, showcasing its functionality and design.

### CSS Usage:

Discussion on the CSS styles applied to the web pages, including layout and responsiveness.

### JavaScript Interactions:

Explanation of JavaScript functionalities, including:

* Utilizing Bootstrap for responsive design, ensuring the website adapts seamlessly to mobile views.

* Implementing form validation with user feedback through toast notifications.

