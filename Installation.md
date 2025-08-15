# Installation

## Prerequisites
- Java JDK 17+ installed
- Git (optional)

## Steps

**Option A: Clone using Git**
```bash
git clone https://github.com/tamaramillerf/WorkoutRandomizer_App.git
cd WorkoutRandomizer_App
```

**Option B: Download ZIP**
1. Go to [GitHub repo](https://github.com/tamaramillerf/WorkoutRandomizer_App)
2. Click **Code → Download ZIP**
3. Extract ZIP and navigate to folder:
```bash
cd path/to/WorkoutRandomizer_App
```

### Compile Java Files
```bash
javac *.java
```

### Run the App
```bash
java WorkoutRandomizerSwing
```

### Optional: Create a Runnable JAR
```bash
jar cfe WorkoutRandomizer.jar WorkoutRandomizerSwing *.class
java -jar WorkoutRandomizer.jar
```

### Optional: Install Globally

**Mac/Linux**
```bash
sudo sh -c "echo 'java -jar ~/WorkoutRandomizer_App/WorkoutRandomizer.jar' > /usr/local/bin/workoutrandomizer"
sudo chmod +x /usr/local/bin/workoutrandomizer

# Test command
workoutrandomizer
```

**Windows**
1. Create a batch file `WorkoutRandomizer.bat`:
```bat
@echo off
java -jar "C:\path\to\WorkoutRandomizer.jar"
pause
```
2. Place it in a folder in your PATH.
3. Run it from any terminal by typing `WorkoutRandomizer.bat`.

**Note:**  
- Use `sudo` on Mac/Linux only when writing to system directories.  
- You can run the app without `sudo` if you stay inside your project folder.
