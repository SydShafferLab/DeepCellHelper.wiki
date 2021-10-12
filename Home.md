## Setting up the environment (you should only need to do this once)
 1. If you don’t already have it I recommend you download cyberduck (https://cyberduck.io) to easily interface with the cluster
 2. Once cyberduck is installed, open it, hit open connection, in the top drop-down menu select "SFTP(SSH File Transfer Protocol)", for server type in "mercury.pmacs.upenn.edu", enter your PMACS username and password, and hit connect.
 3. Create a file in your home directory on the cluster Called "DeepCell" (in cyberduck your home directory should appear as "/home/<username>" in the dropdown menu)
 4. Download all the files in this GitHub repository by hitting the green "Code" button above on this page, and select "Download ZIP"
 5. Drag and drop the downloaded file "DeepCellHelper-main" into the "DeepCell" folder created in step 3
 6. Change the file name from "DeepCellHelper-main" to simply "DeepCellHelper"
 7. To set up the virtual environment containing the necessary dependencies, open up terminal and type in `ssh <username>@consign.pmacs.upenn.edu` replacing `<username>` with your PMACS username, and hit enter. Then enter your PMACS password and hit enter
 7. You should now be in a session on the terminal.Enter `bsub -Is bash` to start up a node
 8. We will now make sure we are in the correct python version by entering the command `module load python/3.6.3`. If this worked you should be able to enter `python --version` and see the output `Python 3.6.3`
 9. Enter `cd /home/<username>/DeepCell/` replacing `<username>` with your PMACS username. (tip: to get paths of folders I usually right click on them in cyberduck, select "copy URL", and select either choice, and keep everything after ".edu")
 11. Now set up your virtual environment by entering the line `python -m virtualenv DeepCellEnv`
 12. Next activate your virtual environment by entering `source /home/<username>/DeepCell/DeepCellEnv/bin/activate`, replacing <username> with your PMACS username
 13. We can now install the necessary packages in this environment by running: `pip install -r /home/<username>/DeepCell/DeepCellHelper/DeepCellRequirements.txt`, replacing `<username>` with your PMACS username
 14. Your virtual environment is now ready. If you ever want to leave the virtual environment simply enter `deactivate`, every time you want to active the environment enter: `source /home/<username>/DeepCell/DeepCellEnv/bin/activate`
 15. To use the GPU on the cluster we also need to get some software from NVIDIA called cuDNN. Specifically we need to get cuDNN version 8.2 which can be downloaded here: https://developer.nvidia.com/cudnn
 16. Once downloaded place the folder in the "DeepCell" folder on the cluster. For the files provided here to run with the least amount of modifications this file should be named "cuda"
 17. at this point you should have all the files you need to run DeepCell, and your directory should look like this:
> /home/<username>/DeepCell
> ├── cuda
> │   ├── include
> │   ├── lib64
> │   └── NVIDIA_SLA_cuDNN_Support.txt
> ├── DeepCellEnv
> │   ├── bin
> │   ├── etc
> │   ├── include
> │   ├── lib
> │   ├── lib64 -> lib
> │   ├── pip-selfcheck.json
> │   └── share
> └── DeepCellHelper
>     ├── Cyto_Nuc_DeepCell.py
>     ├── dcHelper.py
>     ├── DeepCellRequirements.txt
>     ├── DownsizeScan.py
>     ├── README.md
>     ├── RunDeepCell.py
>     └── SubmitDeepCellJob.sh








