# TODO: Run Java Demo Projects - Progress Update
// make todo.md file too
## Status
- [x] Created TODO.md

## Setup Required (Maven missing)
1. [ ] Install Java JDK (if not): Download from https://adoptium.net/ (e.g., JDK 17). Add to PATH.
2. [ ] Install Maven: 
   - Download binary zip from https://maven.apache.org/download.cgi
   - Extract to C:\Program Files\Apache\maven
   - Add C:\Program Files\Apache\maven\bin to system PATH
   - Restart VSCode/terminal
3. [x] Verify Maven/Java: `mvn -v` → FAILED, install needed.
4. [ ] Run itext PDF: `cd itext-create-pdf && mvn clean compile exec:java -Dexec.mainClass="com.hmkcode.HelloWorld" && cd ..`
5. [ ] Run Gson JSON: `cd gson-json-java && mvn clean compile exec:java -Dexec.mainClass="com.hmkcode.App" && cd ..`
6. [ ] Run java-combinations: `javac java-combinations/Combination.java && java -cp java-combinations com.hmkcode.Combination`
7. [ ] Run others (optional).
8. [ ] Done: All demos run, outputs generated (PDFs, console).

## Next
Install Maven, run `mvn -v`, then proceed. Check Java: `java -version`

