There are many ways to save data and organize data. The following is a short tutorial on how I tend to organize data.


## Assumed data file structure 
The base part of this code assumes a specific file structure convention to load data.
- Base_Folder
  - Date
    - Animal_Name
      - Experiment_Condition

For example in the Niell Lab convention: 
- FreelyMovingEphys
    - 070921
        - J553RT
            - fm1
            - hf1_wn

This code will then create directories following this convension. 