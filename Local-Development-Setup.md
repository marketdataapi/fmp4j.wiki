## Prerequisites

You need to have **Java 21** installed to build and run this project.


---

## 1. Install Java 21

### Mac (Homebrew)

```bash
brew install openjdk@21
sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk
echo 'export PATH="/opt/homebrew/opt/openjdk@21/bin:$PATH"' >> ~/.zprofile
source ~/.zprofile
```

### Linux (Debian/Ubuntu)

```bash
sudo apt update
sudo apt install openjdk-21-jdk
```

### Windows

1. Download Java 21 from the official [[Oracle JDK](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html) or [[Adoptium](https://adoptium.net/en-GB/temurin/releases/?version=21).
2. Install the JDK.
3. Set `JAVA_HOME`:

   * Open **Environment Variables**.
   * Add `JAVA_HOME` pointing to the JDK installation path (e.g., `C:\Program Files\Java\jdk-21`).
   * Add `%JAVA_HOME%\bin` to the `Path` variable.

### ✅ Verify Java Installation

```bash
java -version
```

You should see something like:

```
java version "21"
```

---

## 2. Clone the Project

```bash
git clone https://github.com/sorndotdev/fmp4j.git
cd fmp4j
```

---

## 3. Build the Project

Make sure you're in the **root directory** of the project (where the `build.gradle` file is located).

### On Mac/Linux:

```bash
./gradlew clean build
```

### On Windows (Command Prompt or PowerShell):

```bash
gradlew.bat clean build
```

> 🔄 This will clean previous build artifacts and compile the entire project.

---

## ✅ Done

If the build is successful, you're ready to start development!

Please set up [IntelliJ Checkstyle Plugin](https://github.com/sorndotdev/fmp4j/wiki/Checkstyle-Plugin-Setup) next.