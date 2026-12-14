# DAY-9

**Name:** Gangula Aashritha  
**Student ID:** STU-00039

## MAVEN

Maven is a build automation for software deployment phases.

### Phases

1. **Compile:** Converting high-level language to low-level language.
2. **Test:** JUnit, integration testing.
3. **Package:** `mvn package` and its build artifact which is ready to deploy.
4. **Deploy**

### Artifacts

- Compiled code
- Libraries
- Dependencies
- Configurations

### Architecture

- It has local repository, site, central repository and remote repository.
- Local repo contains `.m2` files.
- Remote repo has `.jar` file.
- Site: It creates reports and documents (verifies).

### Maven lifecycle

1. **Validate:** It validates the file structure.
2. **Compile:** Converts into binary code.
3. **Test:** JUnit, integration testing.
4. **Package:** Creates `exec.jar`.
5. **Verify:** Test results, code coverage and verification.
6. **Installation:** `.jar` files are created in local repo.
7. **Deploy:** `.jar` files are transferred from local to remote repo.

### Commands

#### 1. `mvn validate`

![mvn validate output](Day-9_files/image001.png)

#### 2. `mvn compile`

![mvn compile output](Day-9_files/image002.png)

#### 3. `mvn test`

![mvn test output](Day-9_files/image003.png)

#### 4. `mvn package`

![mvn package output](Day-9_files/image004.png)

#### 5. `mvn verify`

![mvn verify output](Day-9_files/image005.png)

#### 6. `mvn install`

By running this command directly, all the above commands are included.

![mvn install output](Day-9_files/image006.png)

### Running the application

We can run in two ways:

- **Foreground**
  ```bash
  java -jar worshop-app.jar
  ```

- **Background**
  ```bash
  nohup java -jar worshop-app.jar > app.log&
  ```

![Background execution](Day-9_files/image007.png)
