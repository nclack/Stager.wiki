# Notes

## Dependencies

### Software

Since this project is still under development the dependencies are somewhat fluid.
There are some uncertainties here too.

 * Matlab 2015b   
 * Matlab - Image processing toolbox
 * National instruments DAQMX drivers (>14?)

### Hardware

Almost any National instruments DAQ will do.

## Devlog

[[2015 Aug 31]]

## Arunesh's notes

###Goals:

An analysis interface for SI. 

Ideally this interface can be used online to select ROIs and offline for final analysis / ROI selection.
It should incorporate some automation based on morphometry and dyanmics (ICA, PCA). The task should include online motion correction. In addition there should be displays for fluorescence dynamics of the ROIs.

###High Priority Features:

Given a reference volume (set of planes) perform a cross-correlation based image registration (fasted using an fft) on each volume in realtime (8 Hz for 4 planes, 30 Hz for 1 plane) and saving the registered data either in the standard tiff format OR in a flat binary format (uint16) which Jeremy and I have been using where the convention have one volume per file, and one trials worth of files per directory with a standard naming of the files and directories. It should be possible to set the locations of these files to be on the cluster. In the future other ways of sending the data to the network should be explored too.

Given a set of ROIs (either binary or weighted) compute the inner product of each ROI with the current frame (either with or without motion registration) in realtime (8 Hz for 4 planes, 30 Hz for 1 plane) and plot the results on the screen or output the values on Analog Output channels from one of the NI boards (scaled ±10V or 0-5V). The GUI should allow users to specify which ROIs to look at the traces from on the screen and which ROIs to send to the Analog output. Possibly they should also allow the setting of thresholds to do simple event detection and outputting of the detected events on DIO lines. These aspects could be expanded and be user customizable.

ROI drawing procedures or ROI finding procedures (to be added later -- at least not until the above two things are done) as these functions do not need to happen in realtime and there are a number of existing ways to do them. Nick's has a wrapper for Simon’s GUI that does this.

###ROI Format:

The current plan is to represent both one or many ROIs as a list, where each element of the list is a dictionary with two attributes, one is a list of coordinates included in the ROI, and the other is a list of values (weights). In the case of binary, those values could all be 1, or not specified. So a set of ROIs would look like:

    [
    {
    "coordinates": [[10,20], [10,21], ...],
    "values": [0.5, 0.6, ...],
    "bbox" : [10,20,11,21]
    ..
    },
    {
    "coordinates": [[10,20], [21,31], ...],
    "values": [1.0, 0.5, ...],
    "bbox" : [10,20,21,31]
    ... 
    },
    ...
    ]


###Thunder Format for Binary Registered Files

The output spec for the Thunder format for the streaming data that I am currently using contains two nested directories – one master directory and then one directory for each trial. Inside each trial directory each volume is saved as a single final. A new directory is used for each trial to ensure that the number of files inside one directory does not become too large.

The top directory is called “registered_im” and contains directories called “images_xxx” where xxx increases from 000 with each new directory (one for each trial).

Inside these folders are binary files with names “ images_xxxxxx.bin” where xxxxxx increases with each file, starting with 000000 (one for each volume, numbering continuing across directories).

Each binary file contains a vector of uint16 numbers of length corresponding to the entire volume so length 512*512*4 for 4 plane data with 512 x and y dims.

Additionally inside “registered_im” should be a specification file (could be a json file) with:

    {
    “dims”: [512,512,4],
    “dtype”: “uint16"
    }

It would be great to have an option to save out the motion registered data in this format. Probably also good to save out the x,y shifts in a separate format (in the case of global cross corr), and have the opportunity to either save or not save the raw unaligned data too. If not saving out the unaligned data it would be good to have padded the images to make sure that with the values of the shifts one can recover the raw data. It would also be nice to be able to save out the raw data in this format instead of as tiff stacks too. This will make integration with Thunder’s streaming system easiest.

    im_stack; % these are images basically as you get them from one of the raw scanimage tiff stacks after     
    load_image

    num_planes = 4;
    num_vols = size(im_stack,3)/num_planes;

    prev_frame_num = 0; % for first trial, accumulate across trials

    % create new folder for images from this trial
    new_dir = fullfile(data_dir,'registered_im',['images' sprintf('%03d’,trial_num)]);
    if exist(new_dir) ~=7
       mkdir(new_dir)
    end

    % save image
    for ij = 1: num_vols
        im_tmp = im_stack(:,:,1+(ij-1)* num_planes:ij* num_planes);
        im_tmp = im_tmp(:);
        frame_num = ij + prev_frame_num;
        file_name = ['images_' sprintf('%06d',frame_num)];
        registered_file_name = fullfile(new_dir,[file_name '.bin']);
        fid = fopen(registered_file_name,'w');
        fwrite(fid,im_tmp,'uint16');
        fclose(fid);
    end

###Motion Correction Methods:

Dombeck et al. 2007 which implements an hidden markov model scheme, and the Greenberg and Kerr 2009 which does gradient descent.

Both are line-by-line registration.
