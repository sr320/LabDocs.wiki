### A brief guide to using Hyak (MOX)

- [Official Hyak MOX Overview](https://wiki.cac.washington.edu/display/hyakusers/Hyak+mox+Overview)

- [Official Hyak How-To](https://wiki.cac.washington.edu/display/hyakusers/Hyak+HOWTO) - NOTE: It's important to look for topics starting with ```mox```, as other topics listed (i.e. hyak) may not work properly.

#### Before proceeding, you'll need two things:
1. [Request a security token from UW IT](https://itconnect.uw.edu/service/authentication/) - This will take a few days.
2. Contact Sean Bennett to add you as a user to the ```srlab``` Hyak (MOX) group.

#### Quick start (all commands below are intended to be executed in a shell/terminal)
1. Login to Hyak (MOX): 

```ssh UWNetID@mox.hyak.uw.edu``` 
- Replace ```UWNetID``` with your own UW Net ID.
2. Enter your corresponding UW Net ID password when prompted.
- Your password will <em>not</em> be displayed on the screen when you type.
3. Enter the Entrust passcode that is shown on your Entrust security token device.
- Press the green power button on the Entrust security token device to display the Entrust passcode.


---
### Understanding Hyak (MOX)

#### Storage
1. User-specific storage
- Storage allocation: 5GB
- Located on your login node (e.g. ```/usr/lusers/UWnetID```)
2. Group-specific storage
- Storage allocation: 1500GB
- Located: ```/gscratch/srlab/```
- Shared by all srlab members
3. Temporary storage
- Storage allocation: ?
- Located: ```/gscratch/scrubbed/```
- Files are automatically deleted 30 days after creation.

#### Nodes:
1. Log in node.
- Add explanation/example(s)
2. Interactive node.
- Add explanation/example(s)
3. Computing node.
- Add explanation/example(s)

---
### Advanced Hyak (MOX) usage

#### Use Jupyter Notebook
1. Login to Hyak (MOX).

2. Load the Anaconda module:

```module load anaconda2_4.3.1```

3. Start Jupyter notebook without a browser and specified port:

```jupyter notebook --no-browser --port=8899```

4. In your browser, enter the following URL:

```http://localhost:8899```

#### Installing software from RPM packages (Guide based on this [Stack Exchange question](http://unix.stackexchange.com/questions/61283/yum-install-in-user-home-for-non-admins))
1. Download the desired software: 

```wget http://address.to.software.rpm```

2. Initiate a build node:

```srun -p build --pty /bin/bash```

3. Load Intel MPI and Intel compiler module (not sure if this is needed):

```module load icc_17-impi_2017```

4. Unpack the RPM: 

```rpm2cpio downloaded_software.rpm > desired_filename.cpio```

5. Extract the CPIO created in Step 2: 

```cpio -idv < desired_filename.cpio```

6. Copy the executable file to a location in your ```$PATH``` (e.g.```/usr/lusers/UWnetID/bin```): 

```cp ./usr/bin/software /usr/lusers/UWnetID/bin```

- If software depends on any libraries, the libraries need to be added to the ```$PATH``` (e.g. ```/usr/lusers/UWnetID/lib```): 

```export LD_LIBRARY_PATH=/usr/lusers/UWnetID/lib:$LD_LIBRARY_PATH```

- It may be worthwhile to put the library export command above in your ```~./bashrc``` file.

### Utilizing Slurm resource manager

1. Create bash script to run all of your programs at once. Parts in <> must be supplied by you.  

--job-name is the name you want to give your job.  
--time is an estimate of the run time, the more correct this better limited shared resources are used.   
--mem is the amount of memory to be allocated by the node, we have a max of 512gb available.  
--workdir is the working directory for your project, where slurm output will be written.    

    `## Job Name`  
    `#SBATCH --job-name=<name>`  
    `## Resources`  
    `## Nodes`  
    `#SBATCH --nodes=1`     
    `## Walltime (run time)`  
    `#SBATCH --time=<hh:mm:ss>`  
    `## Memory per node`    
    `#SBATCH --mem=<XXXG>`    
    `## Specify the working directory for this job`    
    `#SBATCH --workdir=</gscratch/srlab/your/directory/here>`  
    `command.1 -a argument1 -b argument2`   
    ` ... `   
    `command.n -a argument1 -b argument2`   
     
2. Test this on a local machine to make sure everything works as intended.   
3. Log in to Hyak.  
4. Queue the job using the `sbatch -p srlab -A srlab job.sh` command. Record the jobID number returned.  
5. Check the status of your job via `scontrol show job jobID#`  