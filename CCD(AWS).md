#### CCD(AWS)

##### TASK - 1 AWS Account Creation

Steps : 

✅ Steps to Create an AWS Account



1\. Open a Web Browser  

&#x20;  Launch any browser like Chrome, Edge, etc.



2\. Search for AWS Sign Up  

&#x20;  In the search bar, type “AWS sign in” and press Enter.



3\. Open AWS Website  

&#x20;  Click on the official AWS link and look for:  

&#x20;  “Create a new AWS account” or “New to AWS? Sign Up”



4\. Enter Account Details  

&#x20;  Provide your email ID  

&#x20;  Enter a username (account name)  

&#x20;  Click Continue



5\. Verify Email Address  

&#x20;  AWS sends a verification code to your email  

&#x20;  Enter the code and click Verify



6\. Set Password  

&#x20;  Create a strong password for your AWS account.



7\. Add Contact Information  

&#x20;  Choose account type (Personal/Business)  

&#x20;  Fill in name, phone number, address



8\. Add Payment Details  

&#x20;  Enter debit/credit card details (required for verification)



9\. Phone Verification  

&#x20;  Enter your mobile number  

&#x20;  Input the OTP received



10\. Choose Support Plan  

&#x20;   Select Basic Support (Free)



11\. Complete Sign Up  

&#x20;   Your AWS account is created successfully.



##### Task - 2 : IAM



STEP 2: NAVIGATE TO IAM SERVICE  

&#x20;  Open AWS Management Console  

&#x20;  Search for IAM in the search bar  

&#x20;  Click on IAM to open dashboard  



STEP 3: CREATE A NEW USER  

&#x20;  Click on Users in left menu  

&#x20;  Click Create User  



STEP 4: CONFIGURE USER DETAILS  

&#x20;  Enter User Name: User1  

&#x20;  Select AWS Management Console access(check it)

&#x20;  Choose Custom password  

&#x20;  Set password as: User1@123  

&#x20;  Uncheck "Require password reset"  



STEP 5: SET PERMISSIONS  

&#x20;  Click Next: Permissions  

&#x20;  Select Attach existing policies directly  

&#x20;  Choose required policies  



STEP 6: REVIEW AND CREATE USER  

&#x20;  Click Next: Tags (optional)  

&#x20;  Click Next: Review  

&#x20;  Click Create user  

&#x20;  Download .csv file  



STEP 7: REPEAT STEPS FOR USER2  

STEP 8: REPEAT STEPS FOR USER3  





ACTIVITY 2: CREATE USER GROUPS



(A) CREATE EC2-ADMIN GROUP  



STEP 1: NAVIGATE TO IAM  

&#x20;  Open IAM dashboard  



STEP 2: CREATE NEW GROUP  

&#x20;  Click User groups  

&#x20;  Click Create group  



STEP 3: CONFIGURE GROUP  

&#x20;  Enter Group Name: EC2-Admin  

&#x20;  Click Create group  



STEP 4: ADD INLINE POLICY  

&#x20;  Open EC2-Admin group  

&#x20;  Go to Permissions tab  

&#x20;  Click Add permissions → Create inline policy  



STEP 5: DEFINE POLICY (JSON)  

&#x20;  Paste EC2 access policy (view, start, stop)

&#x09;{

&#x20; "Version": "2012-10-17",

&#x20; "Statement": \[

&#x20;   {

&#x20;     "Effect": "Allow",

&#x20;     "Action": \[

&#x20;       "ec2:DescribeInstances",

&#x20;       "ec2:DescribeImages",

&#x20;       "ec2:DescribeVolumes",

&#x20;       "ec2:DescribeTags",

&#x20;       "ec2:DescribeSecurityGroups",

&#x20;       "ec2:DescribeKeyPairs",

&#x20;       "ec2:DescribeSnapshots"

&#x20;     ],

&#x20;     "Resource": "\*"

&#x20;   },

&#x20;   {

&#x20;     "Effect": "Allow",

&#x20;     "Action": \[

&#x20;       "ec2:StartInstances",

&#x20;       "ec2:StopInstances"

&#x20;     ],

&#x20;     "Resource": "arn:aws:ec2:\*:\*:instance/\*"

&#x20;   }

&#x20; ]

}



STEP 6: NAME AND ATTACH POLICY  

&#x20;  Enter policy name: EC2-ViewStartStopAccess  

&#x20;  Click Create policy  



STEP 7: ADD USERS  

&#x20;  Go to Users tab  

&#x20;  Click Add users  

&#x20;  Select User3  

&#x20;  Click Add users  





(B) CREATE EC2-SUPPORT GROUP  



STEP 1: NAVIGATE TO IAM  

&#x20;  Open IAM dashboard  



STEP 2: CREATE NEW GROUP  

&#x20;  Click Groups  

&#x20;  Click Create New Group  



STEP 3: CONFIGURE GROUP  

&#x20;  Enter Group Name: EC2-Support  

&#x20;  Click Next  



STEP 4: ATTACH POLICY  

&#x20;  Search AmazonEC2ReadOnlyAccess  

&#x20;  Select policy  

&#x20;  Click Next  



STEP 5: CREATE GROUP  

&#x20;  Click Create Group  



STEP 6: ADD USERS  

&#x20;  Select EC2-Support group  

&#x20;  Click Add Users  

&#x20;  Select User2  





(C) CREATE S3-SUPPORT GROUP  



STEP 1: NAVIGATE TO IAM  

&#x20;  Open IAM dashboard  



STEP 2: CREATE NEW GROUP  

&#x20;  Click User groups  

&#x20;  Click Create group  



STEP 3: CONFIGURE GROUP  

&#x20;  Enter Group Name: S3-Support  

&#x20;  Click Next  



STEP 4: ATTACH POLICY  

&#x20;  Search AmazonS3ReadOnlyAccess  

&#x20;  Select policy  

&#x20;  Click Next  



STEP 5: CREATE GROUP  

&#x20;  Click Create group  



STEP 6: ADD USERS  

&#x20;  Open S3-Support group  

&#x20;  Click Users tab  

&#x20;  Click Add users  

&#x20;  Select User1  

&#x20;  Click Add users



Login to the IAM User accounts using .csv files
you will see the users are allowed according to the permissions





##### Task - 3 : RDS



2\. NAVIGATE TO AURORA AND RDS DASHBOARD  

&#x20;  In AWS Management Console, search for Aurora and RDS  

&#x20;  Click on it  



3\. CREATION OF DATABASE  

&#x20;  Click Create database  

&#x20;  Choose Easy Create option  

&#x20;  Select PostgreSQL  

&#x20;  Choose Free Tier  

&#x20;  Enter DB Instance identifier and Master username  

&#x20;  Under Credentials Management choose self-managed  

&#x20;  Enter password: admin123  

&#x20;  Click Create Database  

&#x20;  Wait until status shows Available   



4\. MODIFY THE DATABASE  

&#x20;  Select created database  

&#x20;  Click Modify  

&#x20;  Expand Additional Configuration  

&#x20;  Enable Publicly Accessible  

&#x20;  Click Continue  

&#x20;  Select Apply Immediately  

&#x20;  Click Modify DB Instance  

&#x20;  Wait until status is Available  



5\. CHECK DEFAULT SECURITY GROUP  

&#x20;  Click on database  

&#x20;  Go to Connectivity and Security tab  

&#x20;  Copy Endpoint  

&#x20;  Copy VPC ID  

&#x20;  Observe default security group (does not allow public access)  



6\. CREATE NEW SECURITY GROUP  

&#x20;  Go to EC2 Dashboard  

&#x20;  Click Security Groups under Network \& Security  

&#x20;  Click Create Security Group  

&#x20;  Enter Name and Description  

&#x20;  Add Inbound Rule:  

&#x20;     Type = PostgreSQL  

&#x20;     Source = Anywhere IPv4 (0.0.0.0/0)  

&#x20;  Click Create Security Group  



7\. ATTACH SECURITY GROUP TO DATABASE  

&#x20;  Go to RDS Dashboard  

&#x20;  Select Database → Click Modify  

&#x20;  Go to Connectivity tab  

&#x20;  Attach new security group  

&#x20;  Remove default security group  

&#x20;  Click Continue  

&#x20;  Select Apply Immediately  

&#x20;  Click Modify DB Instance  



8\. CONNECT USING PGADMIN  

&#x20;  Open pgAdmin  

&#x20;  Right click Servers → Register → Server  

&#x20;  Enter Name in General tab  

&#x20;  Go to Connection tab  

&#x20;  Paste Endpoint  

&#x20;  Enter password: admin123  

&#x20;  Enable Save Password  

&#x20;  Click Save  



9\. EXECUTE SQL QUERIES  

&#x20;  Expand server  

&#x20;  Expand Databases → Postgres  

&#x20;  Right click Postgres → Query Tool  

&#x20;  Write SQL queries (CREATE, INSERT, etc.)  



10\. DELETE DATABASE  

&#x20;  Select Database  

&#x20;  Go to Actions → Delete  

&#x20;  Uncheck Create Final Snapshot  

&#x20;  Uncheck Retain Automated backups  

&#x20;  Check confirmation box  

&#x20;  Type DELETE ME  



11\. DELETE SECURITY GROUP   



##### Task - 4 : EC2



2\. Navigate to EC2 Dashboard  

&#x20;  In the AWS Management Console, search for EC2 in the services menu and click on it.



3\. Launch an Instance  

&#x20;  Click the Launch Instance button  

&#x20;  Choose an Amazon Machine Image (AMI) (Ubuntu)

&#x20;  Select an Instance Type 

&#x20;  Configure security groups (allow SSH access from your IP)  

&#x20;  Review and click Launch



4\. Create a Key Pair  

&#x20;  When prompted, create a new key pair or use an existing one  

&#x20;  Download the .pem file (required for SSH access)



5\. Access the EC2 Instance  

&#x20;  On the left side menu, click on Instances  

&#x20;  Ensure the instance is in running state  

&#x20;  Wait until status checks show "3/3 checks passed" (may take some time)  

&#x20;  Click on the Connect button above the instance list  

&#x20;  In the Connect to Instance page, select Connect using Public IP  

&#x20;  Note the Public IP address  

&#x20;  Click Connect  

&#x20;  Ubuntu command prompt will be displayed

1. UPDATE SYSTEM  

&#x20;  sudo dnf update -y



2\. INSTALL APACHE (HTTPD)  

&#x20;  sudo dnf install httpd -y



3\. START APACHE  

&#x20;  sudo systemctl start httpd



4\. ENABLE APACHE ON BOOT  

&#x20;  sudo systemctl enable httpd



5\. CHECK STATUS  

&#x20;  sudo systemctl status httpd  

&#x20;  Should show: active (running)



6\. GO TO WEB DIRECTORY  

&#x20;  cd /var/www/html



7\. CREATE HTML FILE  

&#x20;  sudo nano index.html  



&#x20;  Add:  

&#x20;  <h1>Hello from AWS EC2 (Amazon Linux) 🚀</h1>  



&#x20;  Save → CTRL + X → Y → Enter



8\. RESTART SERVER  

&#x20;  sudo systemctl restart httpd



9\. OPEN IN BROWSER  

&#x20;  http://<your-ec2-public-ip>

6. ACCESS WEB PAGE USING BROWSER  

&#x20;  Copy the Public IP address of the instance  

&#x20;  Open a new browser tab  

&#x20;  Type: http://<PUBLIC-IP-ADDRESS>



7\. ERROR MESSAGE  

&#x20;  You will see: "This site cannot be reached"  

&#x20;  Reason: HTTP access is not enabled in Security Groups (only SSH allowed)



8\. ENABLE HTTP ACCESS IN SECURITY GROUP  

&#x20;  Go to EC2 Instance page  

&#x20;  Click on Instance ID  

&#x20;  Go to Security tab  

&#x20;  Click on Security Groups  

&#x20;  Select Inbound Rules tab  

&#x20;  Click Edit Inbound Rules  

&#x20;  Click ADD RULE  

&#x20;  Set Type as HTTP  

&#x20;  Set Source as Anywhere IPv4 (0.0.0.0/0)  

&#x20;  Click Save Rules



9\. REFRESH BROWSER  

&#x20;  Go back to the browser and refresh the page  

&#x20;  Apache Index page will be displayed



11\. VIEW FINAL OUTPUT  

&#x20;  Open browser  

&#x20;  Type: http://<PUBLIC-IP-ADDRESS>  

&#x20;  Your custom web page will be displayed





Task - 5 : S3 Bucket

---

2\. NAVIGATE TO S3 DASHBOARD  

&#x20;  In AWS Management Console, search for S3 in the services menu  

&#x20;  Click on S3  



3\. CREATE A BUCKET  

&#x20;  Click Create Bucket button  

&#x20;  Enter Bucket Name (must be globally unique)  

&#x20;  Choose Region (e.g., us-east-1)  

&#x20;  Configure settings (versioning, encryption, tags)  

&#x20;  Click Create Bucket  



4\. UPLOAD A FILE  

&#x20;  Select the created bucket  

&#x20;  Click Upload button  

&#x20;  Add files from your computer  

&#x20;  Click Upload  



5\. SET PERMISSIONS (OPTIONAL)  

&#x20;  To make file publicly accessible:  

&#x20;     Select file  

&#x20;     Click Actions → Make Public  



&#x20;  To restrict access:  

&#x20;     Use Bucket Policies or IAM Roles  



6\. ACCESS THE FILE  

&#x20;  Copy Object URL of the uploaded file  

&#x20;  Open URL in browser (if public)  

&#x20;  

&#x20;  still the file is not opening then go to permissions tab
   under bucket policy 

&#x20;  click on edit and paste the below code :

&#x20;  {

&#x20; "Version": "2012-10-17",

&#x20; "Statement": \[

&#x20;   {

&#x20;     "Effect": "Allow",

&#x20;     "Principal": "\*",

&#x20;     "Action": "s3:GetObject",

&#x20;     "Resource": "arn:aws:s3:::nik-bucket-123/\*"

&#x20;   }

&#x20; ]

}
and save the changes

Now open the url of the image now you can see the image



7\. DELETE THE BUCKET  

&#x20;  Select the bucket  

&#x20;  Click Delete  

&#x20;  Confirm deletion  



##### TASK - 6 : ECS



1\. CREATE ECS CLUSTER  

&#x20;  Navigate to Amazon ECS console  

&#x20;  Click Clusters in left menu  

&#x20;  Click Create Cluster  

&#x20;  Enter Cluster Name (optional)  

&#x20;  Choose Fargate launch type  

&#x20;  Click Create  



2\. CREATE TASK DEFINITION  

&#x20;  Go to Task Definitions  

&#x20;  Click Create New Task Definition  

&#x20;  Choose Fargate launch type  

&#x20;  Configure container:  

&#x20;     Image URI: nginx:latest  

&#x20;  Keep default settings (CPU, memory, ports, logs)  

&#x20;  Click Create  



3\. ATTACH TASK TO CLUSTER  

&#x20;  Open created ECS cluster  

&#x20;  Go to Tasks tab  

&#x20;  Click Run New Task  

&#x20;  Select Task Definition  

&#x20;  Enable Public IP in Networking  

&#x20;  Click Create  

&#x20;  Wait until Task status is Running (do not refresh)  



4\. DEPLOY A SERVICE  

&#x20;  Go to ECS cluster  

&#x20;  Open Services tab  

&#x20;  Click Create  

&#x20;  Select existing Task Definition  

&#x20;  Enter Service Name: nginx\_service  

&#x20;  In Networking → create new security group  

&#x20;  Add Inbound Rule:  

&#x20;     Type = HTTP  

&#x20;     Source = Anywhere IPv4 (0.0.0.0/0)  

&#x20;  Click Create  



5\. ACCESS THE TASK  

&#x20;  Go to Tasks tab  

&#x20;  Click Task Name  

&#x20;  Open Configuration tab  

&#x20;  Copy Public IP Address  

&#x20;  Open in browser → nginx homepage will be displayed  



6\. DELETE RESOURCES  

&#x20;  Go to Tasks tab → Stop the task  

&#x20;  Go to Task Definitions  

&#x20;  Select task → Click Actions → Deregister  



&#x20;  Go to Services tab  

&#x20;  Select service → Click Delete  

&#x20;  Type "delete" to confirm  



&#x20;  Go to Clusters  

&#x20;  Select cluster → Click Delete  

&#x20;  Enter cluster name → Confirm delete  



##### TASK - 7 : Docker





create an index.html and save it 



open docker desktop

in terminal type docker --version

delete containers if any

followed by images if any

in terminal type 



> docker images



download specific image 



>docker pull httpd   (downloads latest version of apache webserver)



rerun docker images command to verify 



Hosting a simple website with docker using Apache(httpd)



to run container type below command





>docker run -d --name my-httpd -p 8080:80 -v /path to your folder:/usr/local/apache2/htdocs httpd





NOW GO TO CONTAINERS TAB TO VERIFY IF CONTAINER IS CREATED





ACCESS THE WEB APPLICATION USING BROWSER

localhost:8080





to stop container first find the container ID by typing below command



>docker ps   (that shows list of running containers and their propoerties from that copy the container id)



run below command to stop



>docker stop <container\_id>



refresh the browser container is now down and web page is not accessible.


TASK - 8 : Terraform
---





CREATION OF AMAZON S3 BUCKET USING TERRAFORM  





STEP 1: INSTALL TERRAFORM  

&#x20;  Search "Terraform download for Windows (HashiCorp)"  

&#x20;  Download and extract zip file  

&#x20;  Copy folder path  

&#x20;  Add path to Environment Variables → System Path  

&#x20;  Open Command Prompt → Run: terraform --version  

&#x20;  If version appears, installation successful  



STEP 2: CREATE IAM USER  

&#x20;  Login to AWS Console  

&#x20;  Go to IAM → Users → Create User  

&#x20;  Enter username  

&#x20;  Assign permission: AmazonS3FullAccess  

&#x20;  Create Access Key (CLI option)  



&#x20;  Copy and save:  

&#x20;     AWS Access Key ID  

&#x20;     AWS Secret Access Key  

&#x20;     Region: ap-south-1  

&#x20;     Output format: json  



STEP 3: CONFIGURE AWS CLI  

&#x20;  Open Command Prompt  

&#x20;  Navigate to Terraform folder  

&#x20;  Run: aws configure  



&#x20;  Enter:  

&#x20;     Access Key ID  

&#x20;     Secret Access Key  

&#x20;     Region: ap-south-1  

&#x20;     Output: json  



&#x20;  Verify using:  

&#x20;     aws sts get-caller-identity  



STEP 4: CREATE TERRAFORM PROJECT  

&#x20;  Open VS Code  

&#x20;  Create folder: terraform-s3  



&#x20;  **Create file: time.tf**  

&#x20;  provider "aws" {  

&#x20;    region = "ap-south-1"  

&#x20;  }  



&#x20;  **Create file: main.tf**  

&#x20;  resource "aws\_s3\_bucket" "mybucket" {  

&#x20;    bucket = "give-unique-bucket-name-12345"  



&#x20;    tags = {  

&#x20;      Name = "MyBucket"  

&#x20;      Environment = "Dev"  

&#x20;    }  

&#x20;  }  



STEP 5: RUN TERRAFORM COMMANDS  

&#x20;  Open terminal in project folder  



&#x20;  terraform init  

&#x20;  terraform validate  

&#x20;  terraform plan  

&#x20;  terraform apply  



&#x20;  Type yes  

&#x20;  Apply complete  



STEP 6: VERIFY IN AWS  

&#x20;  Go to AWS Console  

&#x20;  Open S3 → Buckets  

&#x20;  Newly created bucket will be visible  







### IOT



##### Task - 1 : Installing NODE-RED



Install Node-Red in the command prompt :

&#x09;> npm install -g --unsafe-perm node-red

Start the Node-Red

&#x09;> node-red

Deleting the Node-Red

&#x09;> npm uninstall node-red



##### Task - 2 : Simple Flow



LAUNCH NODE-RED  

&#x20;  Open browser  

&#x20;  Go to: http://localhost:1880  



CREATE FLOW  

&#x20;  Drag the following nodes:  

&#x20;     Inject node  

&#x20;     Function node  

&#x20;     Debug node  



&#x20;  Connect nodes as:  

&#x20;     Inject → Function → Debug  



CONFIGURE INJECT NODE  

&#x20;  Double-click Inject node  

&#x20;  Set Payload type: String  

&#x20;  Set Payload value: Hello World!  



CONFIGURE FUNCTION NODE  

&#x20;  Double-click Function node  

&#x20;  Replace code with:  



&#x20;  msg.payload = "Hello, Welcome to the world of IoT";

&#x20;  return msg;



CONFIGURE DEBUG NODE  

&#x20;  Double-click Debug node  

&#x20;  Set Output to: msg.payload  



DEPLOY FLOW  

&#x20;  Click Deploy button  



RUN FLOW  

&#x20;  Click Inject node button  

&#x20;  This triggers the flow  



OUTPUT  

&#x20;  Check Debug panel  

&#x20;  Output will be:  

&#x20;  "Hello, Welcome to the world of IoT"



##### TASK - 3 : MQTT



CREATING MQTT FLOW USING SINGLE IN-NODE AND OUT-NODE  



STEP 1: ADD INJECT NODE  

&#x20;  Payload: "This is an mqtt task"  

&#x20;  Topic: /test  



STEP 2: ADD MQTT-OUT NODE  

&#x20;  Open configuration  

&#x20;  Click (+) to add server  

&#x20;  Server: test.mosquitto.org  

&#x20;  Give any name for server  

&#x20;  Select created server  



&#x20;  Topic: /test  

&#x20;  QoS: 1  

&#x20;  Retain: false  



STEP 3: ADD MQTT-IN NODE  

&#x20;  Select same server (test.mosquitto.org)  

&#x20;  Topic: /test  

&#x20;  QoS: 1  

&#x20;  Output: string  



STEP 4: ADD DEBUG NODE  

&#x20;  Connect mqtt-in → debug  

&#x20;  Check output in Debug window  



NODE CONNECTION FLOW  

&#x20;  Inject → mqtt-out  

&#x20;  mqtt-in → debug  





MQTT EXPLORER CONFIGURATION  



STEP 5: CREATE CONNECTION  

&#x20;  Open MQTT Explorer  

&#x20;  Create new connection  



&#x20;  Host: test.mosquitto.org  

&#x20;  Port: 1883  

&#x20;  Protocol: mqtt://  

&#x20;  Give any connection name  



STEP 6: ADVANCED SETTINGS  

&#x20;  Topic: /test  

&#x20;  Click Add  

&#x20;  Click Connect  





FINAL STEP  

&#x20;  Deploy flow in Node-RED  

&#x20;  Click Inject node  



OUTPUT  

&#x20;  Message "This is an mqtt task" will be published  

&#x20;  Output visible in:  

&#x20;     Node-RED Debug panel  

&#x20;     MQTT Explorer  



##### TASK - 4 : HTTP



IMPLEMENTING API USING HTTP REQUEST IN NODE-RED  



STEP 1: ADD NODES  

&#x20;  Drag the following nodes:  

&#x20;     Inject → HTTP Request → Debug  



&#x20;  Connect as:  

&#x20;     Inject → HTTP Request → Debug  



STEP 2: CONFIGURE INJECT NODE  

&#x20;  Payload: (leave default or set any string)  

&#x20;  Method trigger: manual (button click)  





STEP 3: CONFIGURE HTTP REQUEST NODE  

&#x20;  Double-click HTTP Request node  



&#x20;  Method: GET  

&#x20;  URL: paste API URL (e.g., from cl1p.net/iot\_api)  



&#x20;  Leave other settings as default  



STEP 4: CONFIGURE DEBUG NODE  

&#x20;  Set Output to: msg.payload  



STEP 5: DEPLOY FLOW  

&#x20;  Click Deploy button  



STEP 6: EXECUTE FLOW  

&#x20;  Click Inject node button  





OUTPUT  

&#x20;  API response will be displayed in Debug panel  



##### TASK - 5 : DashBoard 



STEP 1: INSTALL NODE-RED DASHBOARD  

&#x20;  Open Node-RED editor in browser  

&#x20;  Click Menu (☰) → Manage Palette → Install  

&#x20;  Search: node-red-dashboard  

&#x20;  Click Install  

&#x20;  Restart Node-RED if prompted  



STEP 2: DASHBOARD CONFIGURATION  

&#x20;  Click Dashboard (📊) icon  

&#x20;  Create Tab: IoT Dashboard  

&#x20;  Create Group: Temperature Monitoring  



STEP 3: CREATE FLOW  

&#x20;  Add and connect nodes:  

&#x20;  Inject → Function → ui\_text → ui\_gauge → Change → ui\_chart  



STEP 4: CONFIGURE INJECT NODE  

&#x20;  Payload type: json  

&#x20;  Payload value: {"t":25,"h":55}  

&#x20;  Topic: sensordata  

&#x20;  Repeat: optional (e.g., every 0.5 seconds)  



STEP 5: CONFIGURE FUNCTION NODE  

&#x20;  Code:  

&#x20;  msg.payload.t = Math.floor(msg.payload.t \* Math.random());  

&#x20;  msg.payload.h = Math.floor(msg.payload.h \* Math.random());  

&#x20;  return msg;  



STEP 6: CONFIGURE CHANGE NODE  

&#x20;  Set: msg.payload  

&#x20;  To: msg.payload.t  



STEP 7: CONFIGURE DASHBOARD NODES  



&#x20;  UI\_TEXT  

&#x20;     Label: Current Temperature  

&#x20;     Value: {{msg.payload.t}} °C  

&#x20;     Group: Temperature Monitoring  



&#x20;  UI\_GAUGE  

&#x20;     Label: Temperature  

&#x20;     Value: {{msg.payload.t}}  

&#x20;     Units: °C  

&#x20;     Range: 0 – 100  

&#x20;     Group: Temperature Monitoring  



&#x20;  UI\_CHART  

&#x20;     Type: Line chart  

&#x20;     Label: Temperature Trend  

&#x20;     X-axis: Time  

&#x20;     Y-axis: 0 to 100  

&#x20;     Group: Temperature Monitoring  



&#x20;  Note: Repeat same configuration for humidity  



STEP 8: DEPLOY FLOW  

&#x20;  Click Deploy  



VIEW DASHBOARD  

&#x20;  Open browser  

&#x20;  http://localhost:1880/ui



##### TASK - 7 : Security Settings



STEP 1: STOP NODE-RED  

&#x20;  Stop the running service  

&#x20;  Command: node-red-stop  

&#x20;  (or press Ctrl + C if running manually)  



STEP 2: GENERATE ENCRYPTED PASSWORD  

&#x20;  Node-RED stores hashed passwords only  



&#x20;  Install admin : 

&#x20;  npm install -g node-red-admin



&#x20;  Run command:  

&#x20;     node-red admin hash-pw  



&#x20;  Enter password (example: admin123)  

&#x20;  Output will be like:  

&#x20;     $2b$08$zvG5uQ...  



&#x20;  Copy this hash value  



STEP 3: OPEN SETTINGS FILE  

&#x20;  Open file:  

&#x20;     C:\\Users\\<YourUsername>\\.node-red\\settings.js  



&#x20;  This file controls security and configuration  



STEP 4: ENABLE ADMIN AUTHENTICATION  

&#x20;  Find line:  

&#x20;     //adminAuth: { ... }  



&#x20;  Uncomment and modify as:  



&#x20;  adminAuth: {  

&#x20;     type: "credentials",  

&#x20;     users: \[{  

&#x20;        username: "admin",  

&#x20;        password: "$2b$08$zvG5uQ...",  

&#x20;        permissions: "\*"  

&#x20;     }]  

&#x20;  },  



STEP 5: SECURE DASHBOARD (OPTIONAL)  

&#x20;  Uncomment and add:  



&#x20;  httpNodeAuth: {  

&#x20;     user: "admin",  

&#x20;     pass: "$2b$08$zvG5uQ..."  

&#x20;  },  



&#x20;  Note: Use same password hash  



STEP 6: SAVE FILE  

&#x20;  Save and close settings.js  



STEP 7: RESTART NODE-RED  

&#x20;  Run command:  

&#x20;     node-red-start  



VERIFICATION  

&#x20;  Open browser:  

&#x20;     http://localhost:1880  



&#x20;  Login credentials:  

&#x20;     Username: admin  

&#x20;     Password: (your password)



##### TASK - 8 : SSL/TLS



STEP 2: GENERATE SSL CERTIFICATE  

&#x20;  Run:  

&#x20;  openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

&#x20;  Enter details (Country, State, Org, etc.) or press Enter  

&#x20;  Files created: privatekey.pem, cert.pem



STEP 3: OPEN CONFIGURATION FILE  

&#x20;  Go to: C:\\Users\\<username>\\.node-red  

&#x20;  Open settings.js



STEP 4: ENABLE HTTPS  

&#x20;  Find: //https: {  

&#x20;  Modify to:  

&#x20;  https: {  

&#x20;     key: require("fs").readFileSync("C:\\\\Users\\\\<username>\\\\.node-red\\\\privatekey.pem"),  

&#x20;     cert: require("fs").readFileSync("C:\\\\Users\\\\<username>\\\\.node-red\\\\cert.pem")  

&#x20;  },



STEP 5: SAVE FILE  

&#x20;  Save and close settings.js  



STEP 6: RESTART NODE-RED  

&#x20;  Run: node-red  



4\) VERIFICATION  

&#x20;  Open: https://localhost:1880  

&#x20;  Click Advanced → Proceed (self-signed certificate)  

&#x20;  Node-RED opens with HTTPS  



5\) SYSTEM WORKFLOW  

&#x20;  Browser → HTTPS → Encrypted Communication → Node-RED Server  



6\) EXPECTED OUTPUT  

&#x20;  Node-RED loads using HTTPS  

&#x20;  Communication is encrypted  

&#x20;  Browser shows secure connection

