Helper function: io.imread(filename) <br/>
Params: 
* filename: string name of the uploaded file

Returns: 
* Loaded image in an array 
<br/>
<br/>

Class instantiation: SelfSimilarNeuralNetwork(node_count, foveal_region_size) <br/>
Params:
* node_count: the software retina size
* foveal_region_size: size of the foveal region of the software retina (standard human size is about 0.05)

Returns:
*  A self similar neural network object
<br/>
<br/>

Class method: fit() <br/>
Params: <br/>
* None

Returns:<br/>
* None
<br/>
<br/>

Function: display_tessellation(tessellation) <br/>
Params: 
* tessellation: raw node locations of [x,y] array

Returns: 
* Graph visualisation of retina tessellation
<br/>
<br/>

Function: node_attribute_kernel_generation(tessellation, kernel_ratio, sigma_base, sigma_power, min_rf) <br/>
Params: <br/>
* tessellation: raw node locations [x,y] array
* kernel_ratio: ratio of kernel to local node density, use 3
* sigma_base: sigma scaling factor, use 0.5
* sigma_power : scaling with eccentricity, use 1
* min_rf : minimum distance, use 1

Returns:
* node_attributes: array consisting attributes of each node
* coefficients: gaussian kernels
<br/>
<br/>

Class instantiation: Retina(node_attributes, coefficients) <br/>
Params: <br/>
* node_attributes: array consisting attributes of each node
* coefficients: gaussian kernels

Returns: <br/>
* A retina object
<br/>
<br/>

Helper function: cv2.cvtColor(image, cv2.COLOR_BGR2GRAY) <br/>
Params: 
* image: your image of choice

Returns:
* grayscale_image: a black and white version of the image you uploaded
<br/>
<br/>

Class method: sample_grayscale(grayscale_image, fixation_point) <br/>
Params: 
* grayscale_image: a grayscale image to sample
* fixation_point: a tuple containing (y, x) coordinates to fixate the software retina

Returns:
* Intensity_value: an array containing image intensity values a.k.a compressed image
<br/>
<br/>

Class method: compare_foveated_images(tessellation, image)<br/>
Params: 
* tessellation: raw node locations [x,y] array
* image: your uploaded image (not grayscale)

Returns:
* Foveated image visualisation
<br/>
<br/>