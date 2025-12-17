# CSD Course File I/O Utility (Java)

This project is a Java console application that processes a text file containing
course offerings for a university Computer Science Department. Each record
describes either a lecture or a lab, including CRN, prefix, title, modality,
location, and lab information. The program reads this data from `lec.txt` and
performs several reporting tasks using Java file I/O and basic data structures. :contentReference[oaicite:1]{index=1}  

Originally written as a homework assignment for an object-oriented programming
course, this version has been cleaned up into a standalone project.

---

## Features

1. **Count online lectures**

   - Scans `lec.txt` and counts how many **online lectures** are offered by the
     department.
   - Online courses are identified by the word `Online` in the modality field.

2. **Find classes by classroom**

   - Prompts the user to enter a classroom (e.g., `MSB-123`).
   - Displays the **CRNs of any lectures or labs** that meet in that room.

   Example output:

   > The crns held in MSB-123 are: 19745

3. **Generate `lecturesOnly.txt`**

   - Creates a text file listing:
     - All **online lectures**, and  
     - All **lectures that do not have labs**.
   - The file is formatted in two sections:
     - `Online Lectures`
     - `Lectures with No Lab`

---

## Input File Format (`lec.txt`)

Lines in `lec.txt` follow the general pattern:

- Lecture with possible lab:

  ```text
  CRN,PREFIX,LECTURE TITLE,LEVEL,MODALITY,BUILDING-ROOM,LAB(YES/NO)
