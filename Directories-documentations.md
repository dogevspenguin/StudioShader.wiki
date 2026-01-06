## Main Directories
Files in the roots that are important for the shader to run are as follow (excluding 3d migoto injector)
* ShaderFixes : Contain shader replacement files
* d3dx.ini : Configuration and buffer creation for the shaders
## ShaderFixes
* MultiScatCS.hlsl : Infinite Order Scattering (Infinite bounce) compute shader to create a look up table to be referenced in the main atmosphere shader.
* TimeCS.hlsl : Buffering a time variable to be used in the cloud shader (Not to be confused with daytime)
* baf016c3f85e3cc1-ps_replace.txt : Render the earth atmosphere using info from Multi Scatter LUT combined with single scattering
