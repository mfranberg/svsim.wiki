# Structural variants
The structural variations are specified in a tab separated file.  
There are 5 types of structural variations that can be simulated:

- insertion
- deletion
- duplication
- translocation
- transversion

There are four mandatory fields: **contig_name**, **sv_type**, **start** and **length**.  
For some structural variations there are two extra columns that need to be specified, these are: **copy_number/contig_from** and **from_loc**.  
The first four fields are self explanatory, **copy_number** is used only with the **copy number** sv. The same columns is used for translocation but will then tell from which contig the translocation stems.
For translocations we also need to specify from which position event starts with **from_loc**.