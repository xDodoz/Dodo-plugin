# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Java project configured for IntelliJ IDEA using JDK 11 (adopt-11).

## Build and Run

This project uses IntelliJ IDEA's built-in build system (not Maven or Gradle). Output goes to `out/` directory.

To compile and run from command line:
```bash
javac -d out src/Main.java
java -cp out Main
```

## Project Structure

- `src/` - Java source files
- `out/` - Compiled class files (generated)
