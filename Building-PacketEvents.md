# How to build PacketEvents

Building PacketEvents requires **Java 17** due to our unit tests. \
Regardless the output will be a Java 8 runnable to avoid issues on legacy platforms.

### Requirements
* Git
* Java 17+
* Gradle

### Step 1 - Clone the repository(Downloading source code)
Clone the packetevents repository using this Git command:
```git
git clone --branch 2.0 https://github.com/retrooper/packetevents.git
```

### Step 2 - Build the Gradle Project using the shadowJar task
Build with this command:
```gradle
gradlew shadowJar
```