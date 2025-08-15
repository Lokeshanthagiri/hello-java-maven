# Hello Java Maven - Jenkins CI/CD

## 📌 Project Overview
This project demonstrates a simple **Java HelloWorld application** built using **Maven** in **Jenkins**.  
It is a beginner-friendly Continuous Integration (CI) example.

---

## 📂 Project Structure
```
hello-java-maven/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── HelloWorld.java
```

---

## ⚙ Requirements
- **Java JDK 8/11**
- **Apache Maven**
- **Jenkins**
- **Docker** (for running Jenkins container)

---

## 🚀 Steps to Run in Jenkins

### 1️⃣ Copy Project Files into Jenkins Container
If you are running Jenkins inside Docker, copy your Maven project files into the container's workspace:

```bash
docker exec jenkins ls /var/jenkins_home/workspace
docker cp pom.xml jenkins:/var/jenkins_home/workspace/maven-job/
docker cp src jenkins:/var/jenkins_home/workspace/maven-job/
```

> Replace `jenkins` with your container name if different.

### 2️⃣ Configure Maven in Jenkins
- Go to **Manage Jenkins → Global Tool Configuration**
- Add Maven installation (e.g., Maven 3.8.6) and check **Install automatically**

### 3️⃣ Create a Freestyle Project
- **Root POM:** `pom.xml`
- **Goals:** `clean package`

### 4️⃣ Build the Job
Click **Build Now** and check **Console Output** for:
```
BUILD SUCCESS
```

---

## 📜 HelloWorld.java
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Jenkins + Maven!");
    }
}
```

---

## 📦 pom.xml
```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>hello</artifactId>
    <version>1.0</version>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## 📝 Notes
- Ensure **Java** and **Maven** are installed on the Jenkins server (or inside Docker container).
- If using Docker for Jenkins, the above `docker cp` commands let you bypass Git cloning and directly copy your project files.

---


