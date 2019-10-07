Directory structure & Contents: 
* wavefiled_aligned 

     * *Q_0.33/3.33/10_kev* : contains the data for one Q (Klein-Cook paramter) value

        * *zp_reduce.ipynb* : Notebook to set parameters and "reduce" the size of zone plate array.

        * *zp_rotate.py* : Script to perform the "expansion/rotate/collapse" procedure.

        * *simulate_zp_after_tilt.ipynb/py* Notebook/script to perform multislice simulation for the rotated zone plate.

        * *tilt.sh* : bash script to loop over angles of interest for simulation and save the results in a different folder.

        * *pyvips_dict.py* : Contains the three dimensional array rotation function along with libvips format conversion dictionary. 
      
        * results : folder containing the results. 

     * *plots* : contains the code used to generate plots.

For each case, the zone plate array is reduced to the part containing the actual zone plate pattern. These reduced patterns are then expanded along the direction of propagation (by duplication) followed by rotation of the entire three dimensional array. This three dimensional array containing the rotated zone plate is then reduced down to the number of slices needed for multislice propagation. Refer to the manuscript for detailed explanation of the algorithm.