# Running the pipeline
Here I will walk through some simple examples of the full simulation/analysis pipeline for a PANOSETI telescope. First we will start with the simple case of running a single instance of CORSIKA locally on your machine. Given PANOSETI's high energy threshold (~10s of TeV), high performance computing is a necessity to build up a sufficient data set. See more efficient ways of running CORSIKA on mulitple cores [here](#Running-CORSIKA-on-multiple-cores) or submitting jobs to a cluster [here](#Running-CORSIKA-on-a-cluster-with-a-job-scheduler (e.g. SLURM)).

## Steering File
If CORSIKA has already been installed and compiled, you just need to provide it a steering file to start running it. An example can be found in [simulation-tools/examples/example.inp](https://github.com/nkorzoun/PANOSETI-High-Energy-Analysis-Pipeline/tree/main/simulation-tools/examples). It should look something like this:
```
RUNNR 1
EVTNR 1
NSHOW 10
PRMPAR 1
ERANGE 1E4 1E5
ESLOPE -2.5
THETAP 0. 60.
PHIP 0. 360.
SEED 805 0 0
SEED 3234 0 0
SEED 305 0 0
SEED 2220 0 0
ATMOD 1
MAGNET 25.2 40.88
ARRANG 12.77
ELMFLG F T
RADNKG 200.E2
FIXCHI 0.
HADFLG 0 0 0 0 0 2
QGSJET T 0
QGSSIG T
HILOW 100.
ECUTS 0.30 0.05 0.02 0.02
MUADDI F
MUMULT T
LONGI T 20. F F
MAXPRT 50
PAROUT F F
ECTMAP 1.E6
DEBUG F 6 F 1000000
DIRECT ./
USER user
HOST host 
ATMOSPHERE 61 T
TELFIL ./example.telescope
OBSLEV 1239.E2
CSCAT 1 200.E2 200.E2
CERFIL 0
CERSIZ 5.
CWAVLG 200. 700.
TELESCOPE 53.59E2 73.52E2 1E2 0.25E2
TELESCOPE 53.59E2 -80.48E2 1E2 0.25E2
TELESCOPE -107.18E2 6.95E2 1E2 0.25E2
EXIT
```
Descriptions of all these parameters can be found in the [CORSIKA userguide](https://www.iap.kit.edu/corsika/downloads/CORSIKA_GUIDE7.7550.pdf).

For now, you might want to change the `USER` and `HOST` fields to refer to yourself and your machine. For example,
```
USER nkorzoun
HOST gamma22
```

Other options you may want to change according to personal preference are `TELFIL` and `DIRECT` which, respectively, tells CORSIKA what you would like to name your data file and where the data output should be directed to. For now I will assume that those two are unchanged from above.

Be mindful that `NSHOW`,`ERANGE`,`CSCAT`,and `CERSIZE` are the parameters that are going to most strongly affect how long it takes to run a simulation. [It is recommended](https://arxiv.org/pdf/0808.2253) to keep `CERSIZE`,the photon bunch size, low (between 5 and 10).

This example will use the triangle configuration at Lick Observatory:
```
OBSLEV 1239.E2
TELESCOPE 53.59E2 73.52E2 1E2 0.25E2
TELESCOPE 53.59E2 -80.48E2 1E2 0.25E2
TELESCOPE -107.18E2 6.95E2 1E2 0.25E2
```
Here the telescopes are all placed at the same elevation: 1 meter above the observation level, 1239m a.s.l.

The atmospheric model being used, `ATMOSPHERE 61 T`, is the VERITAS winter atmosphere, available [here](https://github.com/VERITAS-Observatory/VTS-SimPipe/blob/main/config/ATMOSPHERE/atmprof61.dat). Place this in the CORSIKA run directory, i.e. `/path/to/corsika/install/run`

## Executing CORSIKA
If you put the example steering file, `example.inp`, in the CORSIKA run directory, then you can execute CORSIKA with just
```
./corsika77410Linux_QGSII_urqmd <example.inp
```
or to send stdout to a logfile, 
```
./corsika77410Linux_QGSII_urqmd <example.inp > logfile.log
```
On my machine this takes ~20 minutes to complete. Your CORSIKA command will look different if you have installed a different version or are using different hadronic interaction models.
When it finishes, CORISKA will create example.telescope in the same directory. This file has the Cherenkov photon information and is fed into corsikaIOreader.

If you try to run the same command again, CORSIKA will complain that it doesn't have write access to `example.telescope`. You will have to either remove `example.telescope` or change the `TELFIL` field in the steering file.

## corsikaIOreader
Move `example.telescope` into the directory where corsikaIOreader is installed. Execute corsikaIOreader with
```
corsikaIOreader -cors example.telescope -histo example.root -abs CORSIKA
```
This should take less than a minute to run with only 10 showers. It can take 10s of minutes or even an hour for thousands of showers.

## panodisplay
Navigate to the simulation-tools/ directory and open ROOT.  
```
root -l
```
Then load in the panodisplay.C macro
```
.L panodisplay.C
```
and read in the corsikaIOreader root file.
```
readFile("example.root")
```
To view an event,

# Running the pipeline on multiple cores
CORSIKA unfortunately cannot run in parallel with the IACT option enabled, but we can simulate many showers simultaneously in pseudo-parallel with some clever scripting. We will run multiple instances of the CORSIKA-corsikaIOreader pipeline on multiple cores, then combine the .root files after.

# Running the pipeline on a cluster with a job scheduler (e.g. SLURM)
