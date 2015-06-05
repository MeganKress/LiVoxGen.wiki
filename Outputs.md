The input files in LiVoxGen, LAS files, contain data from LiDAR point clouds. LiVoxGen takes in a LAS file along with various metric files that correspond to that LAS file and parses the data in two ways:

> _Voxelization_: With dimensions chosen by the user, LiVoxGen splits the bounded LAS file into volumetric pixels (voxels) and outputs a file with the the center coordinates of each voxel and the points within each voxel. We will refer to this file as a histogram flat file.

> _Determination of Metrics for Voxel Column Centroids_: For each column of voxels, LiVoxGen outputs a file with the column’s centroid xy-coordinates along with corresponding metrics for that coordinate (eg. densities, percentiles, tree cover, etc.). We will refer to this file as a LiDAR metric flat file.

