# PixelPoint Studio - ImageEditorProject

A console-based Java application for a photo and scanning shop. Built for the OOP Assignment using ImageJ for image processing.

## Prerequisites

### JDK 17 or Newer
You need Java Development Kit 17 or later installed.

**Check if already installed:**
```
java -version
javac -version
```

**Install JDK 17 (if missing):**
- **Windows (winget):** `winget install EclipseAdoptium.Temurin.17.JDK`
- **Windows (manual):** Download from https://adoptium.net/
- After installing, close and reopen your terminal so the PATH is updated.

### VS Code Setup
1. Install VS Code from https://code.visualstudio.com/
2. Install the "Extension Pack for Java" extension:
   ```
   code --install-extension vscjava.vscode-java-pack
   ```
3. Open the `ImageEditorProject` folder in VS Code: **File > Open Folder**

### How ij.jar is Attached
The ImageJ library (`ij.jar`) is stored in the `lib/` folder. VS Code recognizes it through the setting in `.vscode/settings.json`:
```json
{
    "java.project.referencedLibraries": [
        "lib/**/*.jar"
    ]
}
```
This tells VS Code's Java extension to include all JAR files in `lib/` on the classpath. No Maven or Gradle is needed.

## Project Structure
```
ImageEditorProject/
  src/           - All Java source files (organized by package)
    app/         - Main entry point
    ui/          - Console menu and input handling
    model/       - Data classes (Customer, Job, ImageItem, HistoryRecord)
    staff/       - Staff hierarchy (Staff, JuniorOperator, SeniorOperator)
    operation/   - Operation hierarchy (all 7 image operations)
    service/     - Business logic (Shop, ImageService, SlipPrinter)
  lib/           - External libraries (ij.jar)
  bin/           - Compiled .class files
  testimages/    - Test images for verification
  output/        - Saved processed images
  tools/         - Test image generator utility
  tests/         - Automated test input files
  .vscode/       - VS Code configuration
```

## How to Compile and Run

### Option 1: Using run.bat (Recommended)
Double-click `run.bat` or run it from the terminal:
```
run.bat
```
This compiles all source files and starts the program.

### Option 2: Manual Compilation
Open a terminal in the `ImageEditorProject` folder and run:
```
javac -cp lib\ij.jar -d bin src\app\Main.java src\model\Customer.java src\model\HistoryRecord.java src\model\ImageItem.java src\model\Job.java src\operation\CropOperation.java src\operation\FindEdgesOperation.java src\operation\GaussianBlurOperation.java src\operation\GrayscaleOperation.java src\operation\InvertOperation.java src\operation\MedianOperation.java src\operation\Operation.java src\operation\SharpenOperation.java src\service\ImageService.java src\service\Shop.java src\service\SlipPrinter.java src\staff\JuniorOperator.java src\staff\SeniorOperator.java src\staff\Staff.java src\ui\ConsoleMenu.java
```

Then run:
```
java -cp "bin;lib\ij.jar" app.Main
```

## Generating Test Images
```
cd tools
javac GenerateTestImages.java
java GenerateTestImages ..\testimages
```

## Notes
- The program uses ImageJ to display images in a separate window. Close the ImageJ windows when done.
- Original image files are never modified. The program works on duplicates.
- No try-catch is used anywhere. All errors are handled with if-checks and return values.
