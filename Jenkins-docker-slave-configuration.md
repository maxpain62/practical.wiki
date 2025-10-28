# 
<img width="1278" height="762" alt="docker-slave-2" src="https://github.com/user-attachments/assets/31dfcab2-fd63-467e-8da4-565e2d7cd511" />
<img width="1306" height="72" alt="docker-slave-3" src="https://github.com/user-attachments/assets/868d4b65-8944-4d70-b6a3-11b2e819e8dc" />
<img width="1272" height="697" alt="docker-slave-4" src="https://github.com/user-attachments/assets/8b9e5eae-3716-4d85-9484-4ed579cc8a31" />
<img width="1247" height="562" alt="docker-slave-5" src="https://github.com/user-attachments/assets/9c030e8b-1d5b-4e54-bf39-4f37a4a7292b" />
<img width="1253" height="603" alt="docker-slave-6" src="https://github.com/user-attachments/assets/49437711-f817-4593-b2cc-2918f0e6ce9a" />
<img width="1748" height="438" alt="docker-slave-7" src="https://github.com/user-attachments/assets/f66938d2-0e02-4962-b5c9-9f7854984b2a" />
<img width="1590" height="818" alt="docker-slave-8" src="https://github.com/user-attachments/assets/5f2aa15d-a151-41e0-a882-79eca97d8265" />
<img width="1301" height="351" alt="docker-slave-9" src="https://github.com/user-attachments/assets/4de1f0a7-030e-4c14-a3b2-1a6bd45cfb65" />
<img width="1372" height="267" alt="docker-slave-10" src="https://github.com/user-attachments/assets/5d76671d-59d6-40e9-abbf-c444953787d3" />
<img width="822" height="592" alt="docker-slave-11" src="https://github.com/user-attachments/assets/7b0286d6-e497-4f90-b563-6fa117d8a6b5" />
<img width="1316" height="210" alt="docker-slave-12" src="https://github.com/user-attachments/assets/cecd7b06-e923-41ff-a3cd-b2221a005405" />
<img width="1130" height="277" alt="docker-slave-13" src="https://github.com/user-attachments/assets/86798db7-2d10-4f7c-a7de-93ee5d0b9554" />
<img width="1903" height="427" alt="docker-slave-14" src="https://github.com/user-attachments/assets/7ad9d208-73af-4f6c-8bf9-ac1edb9c067a" />
<img width="1108" height="482" alt="docker-slave-1" src="https://github.com/user-attachments/assets/705ad4d1-03d2-411e-ba19-15c742f9ead0" />

### Step 1 - Instance creation

- create 2 instances / vm and install.
- On instance 1 install jenkins and on instance 2 install docker.
- refer below scripts install jenkins and docker

#### 1.1 Jenkins installation bash script

```
#!/bin/bash
sudo apt update
sudo apt install fontconfig openjdk-21-jre-headless -y


sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins -y
```

#### 1.2 docker installation bash script

```
#!/bin/bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl -y
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

#install latest version of docker
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

### Stpe 2 - configure docker to accept traffic from remote machine

- Edit file - _**/usr/lib/systemd/system/docker.service**_
- locate line starting with _**ExecStart**_
- Replace with _**ExecStart=/usr/bin/dockerd -H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock**_
- Save the configuration and run command _**systemctl daemon-reload**_
- Restart docker service _**systemctl restart docker.service**_
- make sure docker is accepting traffic on port 4243, you can change this port number as per your reqirement.
- Verify docker is listening on port with _**netstat -tunlpa**_ command, you will get result similer to below output :-

```
  tcp6 0 0 :::4243 :::\* LISTEN 2881/dockerd
```

### Step 3 - Login to docker instance for docker image creation

- Create docker image with below _**Dockerfile**_

```
FROM ubuntu:24.04
RUN apt update && apt install openjdk-21-jre-headless wget tar git openssh-server -y && mkdir /var/run/sshd\
    && wget https://dlcdn.apache.org/maven/maven-3/3.9.11/binaries/apache-maven-3.9.11-bin.tar.gz -O /opt/apache-maven-3.9.11-bin.tar.gz \
    && tar -zxf /opt/apache-maven-3.9.11-bin.tar.gz -C /opt/ && rm -rf /opt/apache-maven-3.9.11-bin.tar.gz\
    && apt autoremove && apt clean && adduser --quiet jenkins && echo "jenkins:jenkins" | chpasswd && mkdir /home/jenkins/.m2
COPY ./authorized_keys /home/jenkins/.ssh/authorized_keys
RUN chown -R jenkins:jenkins /home/jenkins/.m2/ && chown -R jenkins:jenkins /home/jenkins/.ssh/
EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
```

- Build docker image _**docker build -t maxpain62/ubuntu-24.04:jdk-21 .**_
- You can tag docker image as per your requirement
- Once docker image is created push it to docker hub docker _**image push maxpain62/ubuntu-24.04:jdk-21**_

### Step 4 - Install docker pluggin in jenkins instance

### Step 5 - Configure credentials

- Add ssh credeatials click on _**Manage Jenkins**_ > _**Credentials**_
  ![credentials](docker-slave-7.png)
- Click on _**System**_ > _**Global credentials (unrestricted)**_ > _**Add credentials**_. Below page will apprear
  ![new credentials](docker-slave-8.png)
- Select kind username with password. Enter username and password of your choice here I have entered username as _**jenkins**_ and password as well _**jenkins**_, as I have mentioned same in Dockerfile configuration in _**Step 3**_
- Click on save

### Step 6 - Configure jenkins slave

- Click on _**Manage Jenkins > Clouds > New Cloud**_.
  Below page will display

  ![New cloud](docker-slave-1.png)

- Enter cloud name and select Docker and click on Create
- On next page enter docker cloud details like below
  ![Docker cloud details](docker-slave-2.png)
- Click test connection to check connectivity with docker host. Successful connection will show output like below.
  ![test connectivity](docker-slave-3.png)
- Scroll down and click on Docker agent tenplate
  ![docker agent template](docker-slave-4.png)
- Enter Details as per given screenshot, Label and name can be same to avoide confusion.
- We will require label details while configurng pipeline.
- Enter name of docker image which we created in _**Step 3**_
- Enter remote file system root and connection method as per screenshot
  ![remote fs](docker-slave-5.png)
- Configure Connect method as below. Select SSh credentials we have created in _**Step 5**_
  ![connect method](docker-slave-6.png)
- Click on save

### Step 7 - Run sample pipeline

- Create a freestyle job
  ![create a job](docker-slave-9.png)
- Check Restrict where this project can be run check box and enter _**Docker agent template**_ name we created in Step 6
  ![check box](docker-slave-10.png)
- Scroll down till build steps and select execute shell
  ![build step](docker-slave-11.png)
  ![execute shell](docker-slave-12.png)
- Save the configuration and click on Build Now
  ![build now](docker-slave-13.png)
- Console output will be similer to below image
  ![console output](docker-slave-14.png)
