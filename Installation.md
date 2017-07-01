To get started:
---------------
1. Clone **[Blocks](https://github.com/brendanjmeade/Blocks)** from Github.
2. Run the following commands on the Matlab command prompt:
```matlab
blockshome = '~/MATLAB/Blocks'; % Edit path to where you placed the Blocks directory
cd(blockshome) 
cd BlocksUtilities
% This function adds the Blocks subdirectories to your Matlab path
blockspath(blockshome) 
```

3. You can create a new template model directory structure using:
```matlab
blocksdirs('~/MATLAB/Blocks/California') % Edit path to specify your project name.
% A new directory will be created if it doesn't exist
```