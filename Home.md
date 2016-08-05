# Welcome to the orthocore wiki! 
Given a sets of genomes, Orthocore is a perl pipeline that allows you to obtain the core genome.   
1. Obtain best hits for each gene (blast)    
2. Obtains a list of best bidirectional hits   
3. Align  (Muscle)  
4. Shave  (Gblocks)  
5. Concatenates  
6. Gives you a quicktree  and a matrix  
7. Aditionally you can consult functions.   
 


Main scripts  
`CoreCluster.pl -rast_ids Cmm_Jul2016RAST.Ids -v -set_name todos`  
`CoreCluster.pl -rast_ids Cmm_Jul2016RAST.Ids -v -set_name todos -my_blast Coretodos.blast `  
####Testing scripts:  
Without a blast file:  
`2_OrthoGroups.pl -e_core 0.001 -list 373161,373159 -num 38 -rast_ids Cmm_Jul2016RAST.Ids -outname todos -name todos`

With a blastfile:  
`2_OrthoGroups.pl -e_core 0.001 -list 373161,373159 -num 38 -rast_ids Cmm_Jul2016RAST.Ids -outname todos -name todos -blast Lore.blast`
