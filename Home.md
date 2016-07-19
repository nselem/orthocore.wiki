Welcome to the orthocore wiki!
Main scripts  
` perl CoreCluster.pl -rast_ids Cmm_Jul2016RAST.Ids -v -set_name todos`  
`
 perl CoreCluster.pl -rast_ids Cmm_Jul2016RAST.Ids -v -set_name todos -my_blast Coretodos.blast `  
####Testing scripts:  
Without a blast file:  
`perl 2_OrthoGroups.pl -e_core 0.001 -list 373161,373159 -num 38 -rast_ids Cmm_Jul2016RAST.Ids -outname todos -name todos`

With a blastfile:  
`perl 2_OrthoGroups.pl -e_core 0.001 -list 373161,373159 -num 38 -rast_ids Cmm_Jul2016RAST.Ids -outname todos -name todos -blast Lore.blast`
