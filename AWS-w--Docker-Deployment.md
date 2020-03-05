## 1.  Intro and Purpose
* Project: Install Simple PhotoSite in Ruby on Rails use SQLite database ONTO an Amazon EC2 instance via Docker
* YouTube URL: I am having 2 YouTube videos. Part 1 - https://youtu.be/Tj9cvgONkxc and Part 2 - https://youtu.be/JjXQ1HKQ06k
* Docker: I have installed docker via Docker Hub, first I deploy my docker file into Docker Hub after then that from command prompt I have logged in to my docker hub to pull that docker file into my AWS instance.

***

## 2. Demonstration of Application working
### AWS Home Screen:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2AWS_HomeScreen.PNG)

### EC2 Instance:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2EC2_Instance.PNG)

### Security Group:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2Security_Group.PNG)

### Docker Hub:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2dockerHub.PNG)

### Connect to the Ubuntu server in AWS:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2ubuntuConnect.PNG)

### Docker Login:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2cmdDockerLogin.PNG)

### Run Docker:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2DockerRun.PNG)

### User 1:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2User1.PNG)

### User 2:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2User2.PNG)

### User 3:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2User3.PNG)

### User 4:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2User4.png)

### User 5:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2User5.PNG)

### User 6:
![](https://github.com/mehtanikita/PhotoSiteUpdated/blob/master/app/assets/images/screenshots/2User6.PNG)


***

## 3. Discussion of anything NOT working
Everything is working fine in the system, but at first I have faced some difficulties in Docker Container. Then I got a nice way to use Docker in the Docker Hub. And now my application is working perfectly fine.

***

## 4. YouTube URL
I am having 2 YouTube videos. Part 1 - https://youtu.be/Tj9cvgONkxc and Part 2 - https://youtu.be/JjXQ1HKQ06k

***

## 5. Special ISSUE 1 (what happens when an instance stops running)
We can export the EC2 instance to S3 bucket list by using Command Line Interface. Just we require a JSON file in which the information is getting stored to run the export command.

***

## 6. Special ISSUE 2 (what happens when you reboot an instance and what can you do?)
There is one concept called Elastic IPs. We can allocate those IPs and assign it to an instance. After then that we need to update records to point to those elastic IPs.