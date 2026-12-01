# AWS-LOAD-BALANCER
AWS LOAD BALANCER
## AIM
To use Elastic Load Balancing (ELB) and Auto Scaling services to load balance and automatically scale an AWS infrastructure.

## ALGORITHM
### Step 1: Create an AMI for Auto Scaling
Open the EC2 console, confirm that Web Server 1 is running (2/2 status checks passed), select the instance, and choose Actions → Image and templates → Create image. Name it "WebServerAMI" and create it. This AMI will be used to launch identical instances later.

### Step 2: Create a Target Group and Load Balancer
Create a Target Group named "LabGroup" (type: Instances, VPC: Lab VPC) without registering targets yet. Then create an Application Load Balancer named "LabELB" under Lab VPC, mapped to Public Subnet 1 and Public Subnet 2, using the Web Security Group, with the HTTP:80 listener forwarding to LabGroup.

### Step 3: Create a Launch Template and Auto Scaling Group
Create a Launch Template named "LabConfig" using the WebServerAMI, instance type t2.micro, key pair "vockey", the Web Security Group, and Detailed CloudWatch monitoring enabled. Using this template, create an Auto Scaling group named "Lab Auto Scaling Group" attached to Private Subnet 1 and Private Subnet 2, linked to the LabGroup target group, with desired/minimum/maximum capacity of 2/2/6 and a target tracking scaling policy set to maintain 60% average CPU utilization.

### Step 4: Verify Load Balancing
Confirm that two new "Lab Instance" EC2 instances were launched by Auto Scaling and that both show a "healthy" status in the LabGroup target group. Copy the Load Balancer's DNS name and open it in a browser to confirm the application is being served correctly through the load balancer.
### Step 5: Test Auto Scaling
Lower the scaling policy's target CPU value to 50% to make scaling trigger sooner, then use the application's "Load Test" feature to generate high CPU load across the instances. Monitor the CloudWatch alarms (AlarmLow/AlarmHigh) until AlarmHigh enters the "In alarm" state, then verify in the EC2 console that additional instances were automatically launched to handle the load.

### Step 6: Terminate the Original Web Server
Select Web Server 1 (the original instance used to create the AMI) and terminate it, since it is no longer needed once the Auto Scaling group is managing instances independently.

## OUTPUT
<img width="1912" height="1031" alt="Screenshot 2026-11-22 100429" src="https://github.com/user-attachments/assets/147a99c5-834b-496f-974c-642ca9775908" />
<img width="1916" height="1032" alt="Screenshot 2026-11-22 100440" src="https://github.com/user-attachments/assets/3fd0f031-5337-4115-b129-0f7dfec98e15" />
<img width="1917" height="1037" alt="Screenshot 2026-11-22 100510" src="https://github.com/user-attachments/assets/7ec02c05-b5d1-43da-a03f-c638bcf87179" />
<img width="1917" height="1032" alt="Screenshot 2026-11-22 100702" src="https://github.com/user-attachments/assets/870d3843-28e8-445d-81d4-3695ad0d1bc4" />
<img width="1917" height="1031" alt="Screenshot 2026-11-22 100957" src="https://github.com/user-attachments/assets/99a8cb22-f841-4790-b41a-827898605bda" />
<img width="1917" height="1033" alt="Screenshot 2026-11-22 101103" src="https://github.com/user-attachments/assets/1031b148-7224-440f-ba85-18eb178444ac" />
<img width="1917" height="1035" alt="Screenshot 2026-11-22 101127" src="https://github.com/user-attachments/assets/54208c1f-5655-47c9-a1b6-bc6ac15bda34" />
<img width="1911" height="1003" alt="Screenshot 2026-11-22 103736" src="https://github.com/user-attachments/assets/b86d493e-2061-4428-92b1-16b1a5225fbb" />
<img width="947" height="1020" alt="Screenshot 2026-11-22 105153" src="https://github.com/user-attachments/assets/26837e9a-3344-4a01-8a8a-58041460b5b4" />









## RESULT
Thus, an AMI was created from a running EC2 instance, a Load Balancer was configured to distribute traffic across multiple instances, an Auto Scaling group was set up with a target tracking scaling policy, and the infrastructure was verified to automatically scale out under increased load using CloudWatch alarms.
