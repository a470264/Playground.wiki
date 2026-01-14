To make these easy to download or save, I have formatted them as distinct files. You can copy each block into your text editor and save them with the exact filenames provided.
1. The Copybook (DATA-MAP.CPY)
Save as: DATA-MAP.CPY
> This file contains the shared data structure. It does not have a DIVISION because it is injected into other programs.
> 
      *================================================================*
      * FILE: DATA-MAP.CPY
      * DESCRIPTION: COMMON DATA STRUCTURE FOR MATH OPERATIONS
      *================================================================*
       01  WS-SHARED-DATA.
           05  LS-INPUT-VAL       PIC S9(5)V99.
           05  LS-RESULT-SQRT     PIC 9(3)V99.
           05  LS-STATUS-MSG      PIC X(40).
           05  LS-PROTECTED-ID    PIC 9(4).

2. The Main Program (MAINPGM.CBL)
Save as: MAINPGM.CBL
> This is the entry point. It uses CALL with error handling (ON EXCEPTION) and demonstrates passing data BY CONTENT.
> 
       IDENTIFICATION DIVISION.
       PROGRAM-ID. MAINPGM.
      *================================================================*
      * FILE: MAINPGM.CBL
      * PURPOSE: CONTROLLER PROGRAM WITH EXCEPTION HANDLING
      *================================================================*
       DATA DIVISION.
       WORKING-STORAGE SECTION.
       *> The COPY statement brings in the fields from DATA-MAP.CPY
       COPY "DATA-MAP.CPY".

       PROCEDURE DIVISION.
       0000-MAIN-CONTROL.
           DISPLAY "--- MAIN: STARTING EXECUTION ---"
           
           *> Initialize test data
           MOVE 144.00 TO LS-INPUT-VAL
           MOVE 7777   TO LS-PROTECTED-ID
           
           *> SECTOR: SUBPROGRAM CALL WITH EXCEPTION HANDLING
           *> ON EXCEPTION triggers if SUBMATH is missing or fails to load
           CALL "SUBMATH" 
               USING BY REFERENCE WS-SHARED-DATA
                     BY CONTENT   LS-PROTECTED-ID
               ON EXCEPTION
                   DISPLAY "CRITICAL ERROR: SUBMATH COULD NOT BE LOADED"
               NOT ON EXCEPTION
                   PERFORM 1000-DISPLAY-RESULTS
           END-CALL.

           DISPLAY "--- MAIN: EXECUTION FINISHED ---"
           STOP RUN.

       1000-DISPLAY-RESULTS.
           DISPLAY "--- MAIN: RESULTS FROM SUBPROGRAM ---"
           DISPLAY "STATUS MESSAGE : " LS-STATUS-MSG
           DISPLAY "SQUARE ROOT    : " LS-RESULT-SQRT
           DISPLAY "ID (PROTECTED) : " LS-PROTECTED-ID.

3. The Subprogram (SUBMATH.CBL)
Save as: SUBMATH.CBL
> This file contains the "business logic," including loops, EVALUATE (switch) logic, and intrinsic COBOL functions.
> 
       IDENTIFICATION DIVISION.
       PROGRAM-ID. SUBMATH.
      *================================================================*
      * FILE: SUBMATH.CBL
      * PURPOSE: CALCULATION ENGINE USING LOOPS AND FUNCTIONS
      *================================================================*
       DATA DIVISION.
       WORKING-STORAGE SECTION.
       01  WS-COUNTER         PIC 9(02).
       
       LINKAGE SECTION.
       *> Maps to the memory passed from MAINPGM
       COPY "DATA-MAP.CPY".
       *> Maps to the BY CONTENT variable (passed as a copy)
       01  LK-ID-REF          PIC 9(4).

       PROCEDURE DIVISION USING WS-SHARED-DATA LK-ID-REF.
       
       0000-SUB-ENTRY.
           *> SECTOR: EVALUATE (COBOL'S SWITCH/CASE)
           EVALUATE TRUE
               WHEN LS-INPUT-VAL < 0
                   MOVE "FAILED: NEGATIVE INPUT" TO LS-STATUS-MSG
               WHEN LS-INPUT-VAL = 0
                   MOVE "FAILED: ZERO INPUT"     TO LS-STATUS-MSG
               WHEN OTHER
                   PERFORM 1000-DO-MATH
                   PERFORM 2000-DO-LOOP
                   MOVE "CALCULATION SUCCESSFUL" TO LS-STATUS-MSG
           END-EVALUATE.

           *> This change will NOT be visible in MAINPGM because 
           *> LK-ID-REF was passed BY CONTENT.
           MOVE 9999 TO LK-ID-REF. 

           EXIT PROGRAM.

       1000-DO-MATH.
           *> Use intrinsic function for square root
           COMPUTE LS-RESULT-SQRT = FUNCTION SQRT(LS-INPUT-VAL).

       2000-DO-LOOP.
           *> Inline loop demonstration
           DISPLAY "  SUB: RUNNING INTERNAL LOOP..."
           PERFORM VARYING WS-COUNTER FROM 1 BY 1 UNTIL WS-COUNTER > 3
               DISPLAY "    STEP " WS-COUNTER " COMPLETE"
           END-PERFORM.

How to Compile and Run
If you are using GnuCOBOL (cobc), use the following command in your terminal to compile all parts together:
cobc -x -o math_demo MAINPGM.CBL SUBMATH.CBL

Run the executable:
./math_demo

What happens next?
 * MAINPGM starts and copies the structure from the .CPY file.
 * It calls SUBMATH, passing WS-SHARED-DATA by its memory address.
 * SUBMATH calculates the square root and runs a loop.
 * SUBMATH tries to change the ID to 9999.
 * MAINPGM resumes and shows the results, but the ID remains 7777 because it was protected.
Would you like me to show you how to add a File Section to these programs so you can read input values from a .txt file instead of hardcoding them?

