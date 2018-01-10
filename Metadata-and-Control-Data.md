## General Information
Currently the control and meta-data are spread across two text files. There is some"cross-contamination" of intention and name space that needs to be resolved. Also, there needs to be a more clear file naming convention since it would be best to construct file names and paths as automatically as possible. I would like to align the metadata and control model with that used by the Photometry project. That project more clearly separates plotting, astrophysical and control data.

At this time (1/10/18) I believe the best model for metadata is to have three files: plotting configuration, measurement configuration, and astrophysical properties. The plotting configuration would be the primary configuration file, driving the target plot to be generated. This plot could include multiple target object and/or multiple measurements. The primary key would be the measurement target. The measurement and astrophysical files might reference other files such as the actual measurement or reference catalog data.

## Plot Configuration
The purpose of this configuration file is to provide all metadata needed to create a given plot. This metadata is adjusted according to the intent of the plot and depending on the astronomical targets. This is a text file that is read and instantiated by the class spec_plot_params <<<fix>>>. This file is co-located with the source code for the Galaxies project and as such is also configuration managed in Git. The current version of this file includes data that should be moved to a yet to be created astrophysical properties file.

The metadata fields are:
1. Target - This is an identifier, a Messier number or NGC number
2. Target Type - Indicates the type of target. In this case "Galaxies." The field is primarily used for control or potentially for automatically building file paths
5. X0 - This is the beginning x-axis value for the plot, here the minimum radial distance from the galaxy center in arcmin.
6. X1 - This is the ending x-axis value for the plot, here the maximum radial distance from the galaxy center in arcmin.
7. DX - This is the x-axis increment, in this case radial bin size in arcmin. It is also the increment for tick marks.
8. Y0 - This is the beginning y-axis value for the plot, here general set to zero for the histogram plot. NOTE THAT FOR THE POS DENSITY PLOT, Y1 IS HARD CODED. THIS SHOULD BE DONE AS A SEPARATE PLOT TYPE, JUST LIKE ITS DONE FOR BINARY STARS.
9. Y1 - This is the ending y-axis value for the plot, here set to be above the maximum expected in histogram plot. NOTE THAT FOR THE POS DENSITY PLOT, Y1 IS HARD CODED. THIS SHOULD BE DONE AS A SEPARATE PLOT TYPE, JUST LIKE ITS DONE FOR BINARY STARS.
10. Dx - This is the y-axis increment for tick marks on the histogram plot.
11. Ytype - This is the y-axis type, either 'log' or 'lin'
12. Catalog - This is the catalog file name for either observations or reference. THIS SHOULD BE SEPARATED OUT INTO ASTROPHYSICAL PROPERTIES FOR REFERENCE CATALOGS AND INTO MEASUREMENT CONFIGURATION FOR OBSERVATION LISTS.

`Target,TType,RA2000,DE2000,X0,X1,DX,Y0,Y1,DY,Ytype,Catalog,PA,Incl,Dist`
`M33,Galaxies,23.4625,30.660277,0,40,2,0,30,2,Lin,HII_Tags01.csv,23.0,54.0,2.723E6`
`M81,Galaxies,148.8875,69.06583,0,20,2,0,30,2,Lin,Hill_H_II_Tags.csv,58.0,157.0,11.74E6`
`M101,Galaxies,210.8000,54.34861,0,40,2,0,80,20,Lin,M101_H_II_Tags.csv,0.0,0.0,20.87E6`

I think the code that reads this configuration file may exist (in part?) in other repositories and should be consolidated under a meta-data project.
## Galaxy Parameters

1. Target - This is an identifier, a Messier number or NGC number
2. Target Type - Indicates the type of target. In this case "Galaxies." The field is primarily used for control or potentially for automatically building file paths
3. RA2000 - The J2000 right ascension in degrees. MOVE TO ASTROPHYSICS FILE.
4. DE2000 - The J2000 declination in degrees. MOVE TO ASTROPHYSICS FILE.
13. PA - This is the galaxy's position angle. MOVE TO ASTROPHYSICS FILE.
14. Incl - This is the galaxy's inclination angle. MOVE TO ASTROPHYSICS FILE.
15. Dist - This is the galaxies distance in light years (TBC).  MOVE TO ASTROPHYSICS FILE.
16. Size/Apparent Size - SHOULD ADD THIS TO THE ASTROPHYSICS FILE. WHICHEVER IS USED, IT SHOULD BE TIED TO THE DISTANCE SO THAT YOU CAN MOVE EASILY BETWEEN ACTUAL AND APPARENT SIZE.

## Measurements (not a Measurement Configuration File)
This file currently contains the point-and-click source locations of HII regions from working with Aladin. There is one file per galaxy. The files exported by Aladin have been converted to CSVs for ease of reading by Python. 

The data fields are:
1. Object - This is an identifier for the target of the location measurement. The default value appears to be "source."
2. Cont_Flag - Unknown
3. RAJ2000 - J2000 right ascension in degrees
4. DEJ2000 - J2000 declination in degrees
5. X - Unknown
6. Y - Unknown
7. Label_Flag - Unknown, but the default value appears to be "FALSE."
8. Info - Unknown. Appears to be an enumeration of the Tag number as a default. Also it can contain arrow (and presumable other annotation) data.