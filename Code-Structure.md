# Code Structure

The project contains the following Java files:

- `Exercise.java` — Defines an exercise (name, duration, category).  
- `ExerciseLibrary.java` — Stores all exercises for the app.  
- `WorkoutRandomizer.java` — Generates a workout based on time and category.  
- `WorkoutRandomizerSwing.java` — GUI code for input, generate button, and save functionality.  

### Notes
- Adding new exercises: Edit `ExerciseLibrary.java` and add the new exercise with name, category, and duration.  
- The GUI communicates with `WorkoutRandomizer.java` to create workouts dynamically.
