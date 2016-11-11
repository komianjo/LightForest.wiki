Welcome to the LightForest!

TODO:
1. CloudView and CloudViewModel should allow us to view and interact with the 3D point Cloud, not the ShellView.
2. ShellView should take over the UI and define our own window chrome, with our own Close, Maximise/Restore, and Minimise.
3. Introduce the concept of Projects and Models. A user can have many projects, and a project can have many models. A model contains all the photographs for one 3D scene or object. A model can be exported as an *.obj file for use in other applications.
4. Projects should go in the user's documents. "C:\Users\<user_name>\Documents\LightForest\Projects\<project_name>\..."
5. Models should go in the project folder "...\<project_name>\<model_name>\..."
6. We need a PhotographAlbumView. This is a view for all of the photographs in a given model.
7. We need a PhotographView. This is a view for any photograph of interest. Maybe consider comparing two images with their interesting points and matches. (Show the user the similar parts of two photographs.)
8. Work on the actual code that finds interesting points in each image.
9. Have the program save the interesting points to the model folder for possible reuse.
10. Work on the code to match photographs.
11. Work on the code to relate photographs in 3D space (find camera positions in 3D space).
12. Use bundle adjustment on photographs to reduce errors in camera positions.
13. Save sparse 3D points to file in the model folder.
14. Show the sparse 3D points on the screen.
15. Figure out how to find the dense 3D point cloud from all of our given data.
16. Consider using Sparse Voxel Octrees to save our data to disk. This will allow us to hopefully save and view large models fast and efficiently.