In addition to the methods from the open source libraries, custom classes build LiVoxGen and together form the VoxData objects eventually written to the output text file of the program.


1. Point: The simple Point class contains the x, y, and z coordinates for a point.

2. 	Voxel: The Voxel class contains the x, y, and z coordinates for the center of the voxel along with the number of points in the voxel and a vector of the points. This class contains a function that takes in a point and returns whether or not that point is within the voxel. The kdtree library determines if the point is within a sphere about the voxel centroid, and another Voxel class function trims that sphere to a rectangular prism.

3. 	VoxCol: The VoxCol class simply contains the x and y center coordinates for a given voxel column and a vector of voxels (Voxel objects) that are within that column.

4. 	VoxData: VoxData is a class that summarizes the voxel information for a given LAS file. It includes a vector of all the voxel columns (VoxCol objects), the number of points in all the voxels, the number of voxel columns, and the number of voxels in each voxel column. VoxData also includes methods to read and write files.

5. 	vgpar: vgpar requires a text document parameter file of relevant information for the LIVoxGen program. vgpar allows the user to customize how LiVoxGen runs in terms of voxel size, file locations, point filtering, etc.