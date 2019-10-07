#### Directory structure & Contents:
* zp_database

     * *make_zp* : contains the code used to generate zone plate patterns
         * *create_hard/soft_xray_zp.ipynb* : IPython notebook used to interactively set the parameters for the zone plate.
         * *create_hard/soft_xray_zp.ipynb* : Python script that runs the above (so that it can run in the background using tmux/screen)

     * *hard_xray_zp* : contains the raw data for zone plate pattern

     * *soft_xray_zp* : contains the raw data for zone plate pattern

Once the parameters are set, the main loop runs (in parallel) to generate one ring of the zone plate per iteration. Partial filling of pixels is done (by averaging the binary filling of a larger sub-sampled grid for each grid point) to eliminate artifacts. The zone plate pattern is then saved as a series of rings (location and fill values as .npy files) and a global parameters file is saved (as a pickle file) to accompany the raw data.