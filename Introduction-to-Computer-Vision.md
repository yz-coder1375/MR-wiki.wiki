# Computer Vision
Computer vision is a multidisciplinary field of artificial intelligence (AI) and computer science that focuses on enabling computers to interpret and understand visual information from the world. Its primary goal is to teach machines to replicate and even surpass human vision capabilities. This involves extracting meaningful information from images or videos, allowing computers to make decisions, recognize objects, and understand their surroundings. Researchers in computer vision have been developing, in parallel, mathematical techniques for recovering the three-dimensional shape and appearance of objects in imagery. In the process of enabling computers to comprehend visual data, several essential phases come into play. These include elements like Image Acquisition, Image Pre-processing, Feature Extraction, Object Detection, and more, which we will talk more about them during this course.

computer vision is being used today in a wide variety of real-world applications, which include:
* Optical character recognition (OCR): Reading handwritten words and automatic number plate recognition.
* Machine inspection: Parts inspection for quality assurance.
* 3D model building (photogrammetry): The complete automatic generation of 3D models from aerial photos
* Medical imaging: Interpret and analyze medical images, such as X-rays, MRIs, and CT scans, to aid in diagnosis.
* Automotive safety

<p align="center" width="50%">
    <img width="33%" alt="" src="https://github.com/kamiab-yz/computervision-assets/blob/main/1.png?raw=true"> 
    <img width="33%" height="303" alt="" src="https://github.com/kamiab-yz/computervision-assets/blob/main/2.jpeg?raw=true">
    <img width="33%" alt="" src="https://github.com/kamiab-yz/computervision-assets/blob/main/3.png?raw=true">
</p>

## Sensors and Image Formation
### Digital Images
A digital image is a visual representation of an object, scene, or subject that has been captured, created, or processed in a digital format. For representing an image in computer systems, digital images stored as an array of numbers (discrete elements called pixels). These numbers stands as intensity (gray level, or each color band), range, X-ray absorbtion coefficient, and so on.
<p align="center" width="50%">
    <img width="33%" height="327" alt="" src="https://github.com/kamiab-yz/computervision-assets/blob/main/4.png?raw=true"> 
    <img width="33%"  alt="" src="https://github.com/kamiab-yz/computervision-assets/blob/main/5.png?raw=true">
</p>

## Intensity Image Sensors
In any imaging system, three main elements are needed for the job to be done correctly:
1. Aperture: An opening (or "pupil") to limit the amount of light, and angle of incoming light.
2. Optical System: Lenses that have the function of concentrating light from a specific point in a scene onto a single point in an image.
3. Imaging photosensitive surface: Film or sensors, usually a plane that captures the recieved light.
<p align="center" width="50%">
    <img width="70%"  alt="" src="https://github.com/kamiab-yz/computervision-assets/blob/main/6.png?raw=true">
</p>

## Digital Camera
A digital camera is an electronic device that captures and stores photographs and videos in a digital format. Unlike traditional film cameras, digital cameras use image sensors to convert light into digital data, which can be saved, displayed, and edited on various devices. There are different types of image sensors used in digital cameras like CCD (Charge-Coupled Device) and CMOS (Complementary Metal-Oxide-Semiconductor). The figure bellow shows a CCD camera imaging a 3D scene, discrete cells convert light energy into electrical charges, which are represented as small numbers when input to a computer.

<p align="center" width="50%">
    <img width="50%"  alt="" src="https://github.com/kamiab-yz/computervision-assets/blob/main/7.png?raw=true">
</p>

## Camera Pinhole Model
The pinhole camera model, also known as the camera obscura, is a simple and fundamental concept in the field of optics and photography. The model serves as a theoretical basis for understanding how images are formed in a camera. The pinhole camera model describes the mathematical relationship between the coordinates of a point in three-dimensional space and its projection onto the image plane of an ideal pinhole camera, where the camera aperture is described as a point and no lenses are used to focus light. The figure bellow present this model:

<p align="center" width="50%">
    <img width="50%"  alt="" src="https://github.com/kamiab-yz/computervision-assets/blob/main/8.png?raw=true">
</p>

Simple equations describe projection of a scene point onto the image plane (“perspective projection”)


