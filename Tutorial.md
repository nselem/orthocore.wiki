
Main scripts  
`CoreCluster.pl -rast_ids Cmm_Jul2016RAST.Ids -v -set_name todos`  
`CoreCluster.pl -rast_ids Cmm_Jul2016RAST.Ids -v -set_name todos -my_blast Coretodos.blast `  
####Testing scripts:  
Without a blast file:  
`2_OrthoGroups.pl -e_core 0.001 -list 373161,373159 -num 38 -rast_ids Cmm_Jul2016RAST.Ids -outname todos -name todos`

With a blastfile:  
`2_OrthoGroups.pl -e_core 0.001 -list 373161,373159 -num 38 -rast_ids Cmm_Jul2016RAST.Ids -outname todos -name todos -blast Lore.blast`

# Blast file
If you wish to perform the blast file on another computer you must to rename properly the sequences adding the Job id after the fasta header 
1. Rename sequences  
2. Create a concatenates DB   
This can be done using the script header or using the one liner:  
`ls *.faa | while read file do perl -p -i- e if line matches ">" append \| $file done`
Working on the one liner!!
