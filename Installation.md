# Installation

## Prerequisites
- Java JDK 17+ installed
- Git (optional)

## Steps
1. Clone the repository:
```
git clone https://github.com/tamaramillerf/WorkoutRandomizer_App.git
```
2. Navigate to the project folder:
```
cd WorkoutRandomizer_App
```
3. Compile all Java files:
```
javac *.java
```
4. Run the app:
```
java WorkoutRandomizerSwing
```

### Optional: Create a Runnable JAR
```
jar cfe WorkoutRandomizer.jar WorkoutRandomizerSwing *.class
java -jar WorkoutRandomizer.jar
```

### Optional: Install Globally

**Mac/Linux:**
```
echo 'java -jar /path/to/WorkoutRandomizer.jar' > /usr/local/bin/workoutrandomizer
chmod +x /usr/local/bin/workoutrandomizer
workoutrandomizer
```

**Windows:**
```
@echo off
java -jar "C:\path\to\WorkoutRandomizer.jar"
pause
```
Save as `WorkoutRandomizer.bat` in a folder included in your PATH to run from anywhere.
