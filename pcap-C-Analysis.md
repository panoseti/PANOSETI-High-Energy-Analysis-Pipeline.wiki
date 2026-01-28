# Overview
.pcap is one of the file formats PANOSETI telescopes can save data to.
The earliest version of the gamma-ray analysis tools were written using C++ and ROOT.
Most of the code to process the data is handled by [panodisplay_REALDATA.C](https://github.com/panoseti/PANOSETI-High-Energy-Analysis-Pipeline/blob/f9e9cf4710da19523b83bf38a1d21d03deade2f6/panodisplay_REALDATA.C) (hereafter panodisplay).
Once processed, various pieces of the higher-level analysis can be found in [analysis.ipynb](https://github.com/panoseti/PANOSETI-High-Energy-Analysis-Pipeline/blob/f9e9cf4710da19523b83bf38a1d21d03deade2f6/analysis-tools/analysis.ipynb).

# Preparing the data
The .pcap files must first be converted to ROOT files with the [eventbuilding](https://github.com/panoseti/PANOSETI-High-Energy-Analysis-Pipeline/tree/main/eventbuilding) tools.
The eventbuilding tools preprocess the data in the following ways
- clean out rate spikes
- merge pixel data from four quabos into a single image
- calculate pedestal and pedestal varainces
- build array events by time matching data packets

After using these tools, you will end up with four kinds of files:
- `.root`
- `.root.array`
- `.root.T####`
- `.root.T####.pedvars`

panodisplay is principally concerned with the `.root.array` and `.root.T####.pedvars` files.

## Telescope pointing corrections
There are a couple of ways to identify offsets. Note that the coordinate systems between these methods may differ.
From either method, we need to note the following:
- reference timestamp (Unix time)
- x-offset
- y-offset
- x drift velocity
- y drift velocity
- field rotation angle [^1]

In the best case, everything is perfectly aligned and there is no drifting.
Then we can ignore this step and move on.
In the more realistic case there will be no drifting, but still an offset of a few pixels.
**You should not assume that the offsets will remain constant between fields.**
They are likely to differ slightly pre/post meridian flip and for different sources.
You should verify the offsets *at least* for each night of data.

[^1]: The rotation is applied *before* the offsets are subtracted

### Method 1: pedestal variances
Adapted from slides by Jamie.

Here is a typical pedvar map from a 10-minute run on the Crab.
![](images/pedvar.png)

Stars are difficult to see because there are few events, and because each pixel intrinsically has a different pedvar due to its individual noise and gain behvaior (even in the absence of stars).
To resolve this, it is better to stack multiple runs together.
Then, subtract the pre and postmeridian pedvar maps from each other.
This produces a map of how the pedvar has changed between the two orientations.
In the difference map, pixels which had a bright star in them premeridian will now have a positive excess, while pixels that obtain a bright star postmeridian will show a negative deficit.

![](images/pedvar_diff.png)

![](images/pre_post.png)
In both of the above maps, the positive (yellow) excess are bright stars. 
To locate the Crab, we will first align these two maps to each other.
Rotate the (post-flip - pre-flip) map by 180 degrees.

![](images/overlay.png)

The maps clearly align, but with a ~6 pixel (~1.8 degree) offset.
Now grab a 10 degree FoV star map (e.g. from Stellarium) and overlay it to the difference maps.

![](images/match.png)

Zeta tau (Tianguan) is the brightest star near the middle. The location of the Crab is given by the red star.

### Method 2: guider offsets
Please refer to the writeup on the PANOSETI data center http://132.239.146.24:8080/guider_offsets.php.
Make sure to click on the headings to read the dropdowns.

### Applying the pointing corrections
The corrections are configured in panodisplay using the function `setCorrections()`.
Note that this does not actually alter the images themselves, rather, the calculation of the Hillas parameters are adjusted to account for offsets.

```
/*
* prepares the code for correction of pointing offsets
* telNumber starting at 1
*/
void setCorrections(int telNumber, double t_initial, double x_initial, double y_initial, double vx, double vy, double rotation_angle){
    corrections[telNumber-1][0] = t_initial;
    corrections[telNumber-1][1] = x_initial;
    corrections[telNumber-1][2] = y_initial;
    corrections[telNumber-1][3] = vx;
    corrections[telNumber-1][4] = vy;
    corrections[telNumber-1][5] = rotation_angle;
    applyCorrections=true;
}
```
They are applied within the function `parameterize()` in two places.
First at the top of the function,
```
// if pointing needs to be corrected
// set with setCorrection
double deltax = 0;
double deltay = 0;
double rotation_angle = 0;
if(applyCorrections){
    double time = array_pcap_time[telNumber-1];
    double time_initial = corrections[telNumber-1][0];
    double x_initial=corrections[telNumber-1][1];
    double y_initial=corrections[telNumber-1][2];
    double vx=corrections[telNumber-1][3];
    double vy=corrections[telNumber-1][4];
    rotation_angle=TMath::DegToRad()*corrections[telNumber-1][5];
    std::tuple<int,int> offset = calcOffset(time,time_initial,x_initial,y_initial,vx,vy);
    deltax = deltax + std::get<0>(offset);
    deltay = deltay + std::get<1>(offset);
    
}
```
and later,
```
if(applyCorrections){
                //rotate first!
                double xibuff = xi;
                double yibuff = yi;
                
                xi = xibuff*cos(rotation_angle)-yibuff*sin(rotation_angle);
                yi = xibuff*sin(rotation_angle)+yibuff*cos(rotation_angle);

                xi = xi - deltax*image->GetXaxis()->GetBinWidth(0);
                yi = yi - deltay*image->GetYaxis()->GetBinWidth(0);
            }
```
The drifting (if applicable) is calculated in the helper function `calcOffset()`
```

/*
* Calculate offset based on approximated field drift velocity
* assumes drift velocity is linear with time
* times are obtained from pcap timestamp 
* times used in units of seconds (unix time)
* arrays in function arguments are structured so elements are ordered like {before flip, after flip}
*/
//std::tuple<int,int> calcOffset(double pix_start[4], double pix_end[4], int time_start[2], int time_end[2]){
std::tuple<double,double> calcOffset(double time, double t_initial, int initial_offset_x, int initial_offset_y, double drift_velocity_x, double drift_velocity_y){

    // get delta t
    time=time-t_initial;

    double x = 0;
    double y = 0;

    double x0 = initial_offset_x;
    double y0 = initial_offset_y;
    double vx = drift_velocity_x;
    double vy = drift_velocity_y;

    x = x0+vx*time;
    y = y0+vy*time;

    return std::make_tuple(x,y);
}
```
`parameterize()` will be called automatically when we use panodisplay to process the data.
All we need to do at this stage is call the `setCorrections()` function for each file we process.

To facilitate batch processing, the script [param.sh]() will automatically apply the corrections noted [above](#telescope-pointing-corrections).

param.sh uses [GNU parallel](https://www.gnu.org/software/parallel/) to process multiple files simultaneously.
You can configure the number of cores used with the `-j` flag.
```
# Loop over all date directories matching pattern
for date_dir in "$data_dir"/202510*/; do
    pcap_dir="${date_dir}pcap"
    echo "Processing directory: $pcap_dir"
    find "$pcap_dir" -type f -name "*.root.array" | parallel -j 8 process_file {} "$date_dir"
done
```

param.sh assumes your data is stored in a file structure that looks something like:
```
── data/ 
    └── 202510**/ 
        └── pcap/ 
            └── **.root.array
            └── .root.T**.pedvars
```
The basic structure of the script is a long switch-case block that looks through each night of data and applies its specific corrections.
Each night of data will have its own set of corrections that need to be made.
If there is a night which needs no corrections (hooray!) then you do not need to include it in the switch-case block[^2].
Below is a snippet for one night.
```
 20251018)
            if [ $time_int -lt 121034 ]; then
                echo "setCorrections(3,0,-3,-1.106,0,0,0);"
```
20251018 is the night we are going to apply a correction to.
"20251018" should match the date from the name of whichever file you want to correct.
In the next line, we are checking that the time is before 12:10:34.
This corresponds to the meridian flip, where we will want to apply our corrections differently.
The next line calls `setCorrections()` and gives many numbers.
They are, in order left to right:
- telescope number (1-N)
- reference time (unix time)
- x offset at reference time (pixels)
- y offset at refrence time (pixels)
- x drift velocity (px/sec)
- y drift velocity (px/sec)
- field rotation (degrees)

If the pointing is steady, and the field does not drift, there are some simplifications we can make.
You can set the reference time, and the x and y drift velocities to 0.
The reference time is only needed to calculate how far the pointing has drifted.
If the corrections are being applied to data before the meridian flip, you can leave the field rotation as 0, too.

**If you have multiple telescopes you will need to adjust accordingly**
```
 20251018)
            if [ $time_int -lt 121034 ]; then
                # Telescope 1
                echo "setCorrections(1,0,-3,-1.106,0,0,0);"

                # Telescope 2
                echo "setCorrections(2,0,-3,-1.106,0,0,0);"

                # Telescope 3
                echo "setCorrections(3,0,-3,-1.106,0,0,0);"
```
The indexing matters! See [here](#telescope-indexing).

[^2]: For every new call of panodisplay_REALDATA.C in root, the boolean `applyCorrections` is set to False. If you are running panodisplay in a root terminal and load in a new file with `readFile()`, then any previous call of `setCorrections()` will still be applied to the new file until you reload panodisplay or call `setCorrections()` again.
## Handling meridian flip
param.sh can also handle the meridian flip by specifying a 180 degree field rotation.
e.g.

```
20251022)
            if [ $time_int -lt 111929 ]; then
                echo "setCorrections(3,0,-2,-0.106,0,0,0);"
            else
                echo "setCorrections(3,0,2,0.106,0,0,180);"
            fi
            ;;
```
This snippet checks if the pcap file corresponds to data taken before, or after the meridian flip (11:19:29 in this case).
If the data are taken after, we pass 180 degrees as the field rotation instead of 0.
Because the rotation is applied *before* the offsets, we need to invert them.
The offsets were the same before and after the meridian flip in this example, so we can simply change (-2 -> 2) and (-0.106 -> 0.106).


## Removing bad weather
The easiest way to remove bad weather, is to manually identify times where conditions were poor, and then convert them to [Unix time](https://en.wikipedia.org/wiki/Unix_time).
In [analysis.ipynb](https://github.com/panoseti/PANOSETI-High-Energy-Analysis-Pipeline/blob/f9e9cf4710da19523b83bf38a1d21d03deade2f6/analysis-tools/analysis.ipynb), the times can be removed with pandas, e.g.
```
# cut interval
bad_start = pd.Timestamp('2026-01-27 07:00:00', tz='UTC').timestamp()
bad_end = pd.Timestamp('2026-01-27 08:30:00', tz='UTC').timestamp()

# create mask
mask = (df['Timestamp'] >= bad_start) & (df['Timestamp'] <= bad_end)

# remove times
df = df[~mask]
```

# Process the data

Right now, panodisplay is configured to do cleaning with thresholds:
```
double imageThreshold = 4; 
double borderThreshold = 2;
```
This can be adjusted in the `clean()` function.

When panodisplay is called with param.sh, it will run the `paramCSV()` function with `reconstruct=false` (the default).
When paramCSV() is run with `reconstruct=false` the code will only calculate Hillas parameters and skip reconstructing events. 
It is quicker to run this way, and we will do the reconstruction in analysis.ipynb instead.
You can change the output file suffix here:
```
// openfile
std::ofstream datafile;
std::string output = prefix;
datafile.open(output + ".threshold_clean.csv");
```
You might want to remove .threshold_clean, or replace it with some other signifier to help you keep track of different parameterizations.


# Analyze the data
When param.sh finishes, you will end up with a .csv file for each .array file.
The .csv file contains Hillas parameters and reconstructed shower parameters for each telescope.
You can load these into [paramhist_REALDATA.ipynb](https://github.com/panoseti/PANOSETI-High-Energy-Analysis-Pipeline/blob/main/analysis-tools/paramhist_DATA.ipynb) too make plots of the image parameters.
For the analysis we will use [analysis.ipynb](https://github.com/panoseti/PANOSETI-High-Energy-Analysis-Pipeline/blob/f9e9cf4710da19523b83bf38a1d21d03deade2f6/analysis-tools/analysis.ipynb).

First we load in the data. 
You will want to point to wherever you have your .csv files saved.
You can search recursively through folders with glob like so:
```
import glob

files1 = glob.glob("../October2024/d20241101/ph/cleaned/*.csv")
files2 = glob.glob("../October2024/d20241031/ph/cleaned/*.csv")
files3 = glob.glob("../October2024/d20241030/ph/cleaned/*.csv")
```
Then you may want to search specifically for Crab data if you have files with other targets
```
files=files1+files2+files3
files=[f for f in files if "Crab" in f]
```
If you have several .csv files for the Crab (because e.g. you are comparing corrected/uncorrected data), you can narrow the search even more like
```
files=[f for f in files if "corrected" in f]
```
The next part converts the .csvs into a pandas dataframe.
```
buffer=0
list=[]
for f in files:
    temp = pd.read_csv(f)
    temp["File"]=f[36:-16]
    temp["In-file-Index"]=temp["Event"]
    temp["Event"]=temp["Event"]+buffer
    buffer+=len(temp)
    list.append(temp)

df = pd.concat(list, ignore_index=True)
```
It gives each row of data a few more columns to track the event number across the whole dataset, and to locate the root file the event came from with the event index specific to that file.

Then we remove nans, duplicate events, or events with 0 width.
There should be very few of these, if any at all.
We are just cleaning the dataset for the rest of the code to work without issue.
We also impose a 2-telescope mulitplicity at this stage.
We don't reconstruct events with fewer than two telescope images.
```
# remove nans and duplicates
array=df.dropna(subset=["Length", "Width","Miss","Distance","Azwidth","Alpha"])
array=array.drop_duplicates(subset=array.drop(["Telescope","Event", "In-file-Index"], axis=1))
array=array[array["Width"]>0]

# cut by number of telescopes
minTel=2
array = array.groupby('Event', group_keys=False).filter(lambda x: len(x) > (minTel-1))
```
Next we make a scatter plot of the reconstructed arrival directions.
They get added to columns called "Xoffset" and "Yoffset".
It is poorly named and has nothing to do with the corrections from before.
They then get converted to RA and Dec.
You will want to specify the center of the image (J2000) with:
```
center=SkyCoord('05 44 32 +22 01 03', unit=(u.hourangle, u.deg))
```

Then we need to specify the coordinates (again, J2000) of the position we are interested in analying (i.e. the Crab).
```
Crab=SkyCoord('05 34 31.78 +22 01 02.6', unit=(u.hourangle, u.deg))

testPosX=Crab.ra.deg
testPosY=Crab.dec.deg
```
These are the Simbad J2000 coordinates for the Crab Nebula.

From here the notebook goes through and makes several more plots, then finally calculates a significance using [Li&Ma](https://ui.adsabs.harvard.edu/abs/1983ApJ...272..317L/abstract) Eq. 17.

Cuts are made in a few places.
For example,
```
# distance
mx,my=w.wcs_pix2world(tmp.MeanY,tmp.MeanX,1)
tmp['Distance'] = np.hypot(mx-center_x,my-center_y)
max = tmp.groupby(['Event'])['Distance'].transform('max') == tmp['Distance']
max_distance= tmp.loc[max, ['Event', 'Distance']]
on['MaxDistance']=max_distance.Distance.values

# theta square
angle=np.hypot(on.RA-center_x,on.DEC-center_y)
sqr=angle*angle
on['ThetaSquare']=sqr.values

# apply cuts
on=on[on['MaxDistance'] < 2]
on=on[on['ThetaSquare'] < 0.32214**2]
```
Here we apply the max distance cut of 2 degrees, and a theta^2 cut of ~0.1 degrees (= 0.32214**2).
You will probably want to determine new cuts that are appropriate for your analysis.

As long as the test position is correctly set, the notebook should automatically generate ON and OFF regions for the significance calculation.

A theta square plot has not been programmed into the notebook, but it should be straightforward to make one using the 'ThetaSquare' column of the appropriate dataframe.

# Things to look out for
A lot of the code is hard-wired for the array configuration at Lick Observatory.
If you are going to follow these stesp for Palomar data, you are guaranteed to break something without making the appropriate adjustments.
Here are things that come to mind.


## Telescope indexing

Firstly, toward the top of panodisplay, there is:
```
const int Ntel=3; //hard-coded for now
```
It should always be safe to increase this. 
You just never want to set `Ntel` below the the actual number of telescopes you have data for.
If `Ntel` is greater, then if you use panodisplay for showing events, you will have many blank images placed awkwardly on the screen.

More importantly, you want to make sure you know which telescope corresponds to which index.
Otherwise you may be applying corrections to the wrong telescope!

Telescopes receive their index (1,2,3) in the order in which data is loaded in. This is determined by array_scope_id in [makearrayevents.C](https://github.com/panoseti/PANOSETI-High-Energy-Analysis-Pipeline/blob/main/eventbuilding/makearrayevents.C).
```
scope_id[0]=12;
scope_id[1]=760;
scope_id[2]=1016;
```
These id's corresponded to Kron, Dorm, and Crocker at Lick Observatory.
For plotting purposes, they are labeled in panodisplay as
```
TString label="";
        switch(i){
            case 0:
                label="Kron";
                break;
            case 1:
                label="Dorm";
                break;
            case 2:
                label="Crocker";
                break;
        }
```
In some parts of the code, the telescopes are indexed 1,2,3 and in others they are indexed 0,1,2. Sorry!

For everything to work right, make sure you know which telescopes have which id (12, 760, 1016, etc...), and make sure you identify which index they receive in makearrayevents.C (0,1,2,...).
This then corresponds to "Telescope (1,2,3,...)" for most applications you might be concerned with, like in the analysis notebooks or in param.sh.
Bug Jamie or Nik about this if confused.

## Telescope coordinates
The telescope cooridnates are hard coded into panodisplay in several locations.
The coordinates are critical for reconstruction to work properly.

In panodisplay, look for code snippets like:
```
// Hard-wired for now, probably better to read in a .cfg file in the long term
double* TelX = new double[Ntel]{80.48,-6.95,-73.52}; // K,D,C
double* TelY = new double[Ntel]{53.59,-107.18,53.59};
double* TelZ = new double[Ntel]{0.,0.,0.};
```
Every instance this appears in the code should be accompanied by the same comment at the top, so if you need to make changes, ctrl+f should make this easy.

Each entry, {x1,x2,x3}, corresponds to the coordinate for telescope 1,2,3, etc...
Above, they are for Kron, Dorm, Crocker: telescopes 1,2,3.

## Test position
In analysis.ipynb, you need to specify several coordinates in a few places that are not well-marked.

These are the code snippets mentioned earlier
```
center=SkyCoord('05 44 32 +22 01 03', unit=(u.hourangle, u.deg))
```
and
```
Crab=SkyCoord('05 34 31.78 +22 01 02.6', unit=(u.hourangle, u.deg))

testPosX=Crab.ra.deg
testPosY=Crab.dec.deg
```

# Viewing images
Sometimes things will not behave as expected, or maybe there is a problem with the code that needs debugging.
A useful way to facilitate this is to use panodisplay to view images.
Randomly picking an event is seldom useful, and will most likely display a noise image which has been cleaned away.
You should use analysis.ipynb or paramhist.ipynb to identify events which are useful with pandas.
For example, you could make a cut on size or width to preferentially select images which are large.
You can also use it to find events which were seen in coincidence, or by a specific telescope.
Because the events are spread across many root files, you will want to make use of the 'in-file-index' column.
Search for an event by looking at some entries in the dataframe, e.g. with
```
df.head(20)
```
Then for whichever event you want to display, you should identify its parent .root file and give panodisplay the 'in-file-index'.
```
root -l
.L panodisplay_REALDATA.C
readFile("path/to/root/file.root")
panodisplay(<in-file-index>)
```

To view raw images, you may want to look for the `telEvent()` function and comment out where it calls the `clean()` function.


# Summary

1. Download the data
2. Convert from pcap to root
3. Characterize pointing offsets
4. Run param.sh
5. Run analysis.ipynb