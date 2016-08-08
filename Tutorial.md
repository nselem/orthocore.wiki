
Main scripts  
`CoreCluster.pl -rast_ids Cmm_Jul2016RAST.Ids -v -set_name todos`  
`CoreCluster.pl -rast_ids Cmm_Jul2016RAST.Ids -v -set_name todos -my_blast Coretodos.blast `  
####Testing scripts:  
Without a blast file:  
`2_OrthoGroups.pl -e_core 0.001 -list 373161,373159 -num 38 -rast_ids Cmm_Jul2016RAST.Ids -outname todos -name todos`

With a blastfile:  
`2_OrthoGroups.pl -e_core 0.001 -list 373161,373159 -num 38 -rast_ids Cmm_Jul2016RAST.Ids -outname todos -name todos -blast Lore.blast`
<table>
<tr>
<td>my_blast</td>
<td>ro2 </td>
</tr>
<tr>
<td>rast_ids </td>
<tr>ro2 </tr><td>
</td>
<td>
<tr>set_namet</tr>
<tr>ro2 </tr></td>
</table>
# Blast file
If you wish to perform the blast file on another computer you must to rename properly the sequences adding the Job id after the fasta header 
### 1. Rename sequences  
`ls *.faa | while read line ;  do perl -p -i -e "s/(.*)/\$1\|${line%.faa}/ if />/" $line;  done `
  
### 2. Create a concatenates DB    
cat *.faa > Concatenados.faa

blastp Concatenados Concatenados
