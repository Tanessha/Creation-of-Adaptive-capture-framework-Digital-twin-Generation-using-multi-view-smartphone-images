## An Adaptive Capture Framework for Automated Real Estate Digital Twin Generation Using Multi-View Smartphone Images

### Small Description

The project focuses on developing an intelligent smartphone-based framework that guides users in capturing high-quality images of residential properties and automatically generates interactive 3D digital twins. By analysing image quality, viewpoint overlap, and spatial coverage, the system identifies insufficiently captured regions and provides adaptive capture recommendations. The generated 3D models enable prospective buyers and tenants to explore properties remotely through immersive virtual walkthroughs, reducing dependency on conventional 2D property photographs and unnecessary physical visits.

## About

The **Adaptive Capture Framework and Digital Twin Generation System** is designed to simplify and improve the process of creating interactive 3D representations of real estate properties using ordinary smartphone cameras.

Traditional real estate platforms primarily depend on static photographs and videos, which often fail to communicate the complete spatial layout, depth, and connectivity of rooms. Existing professional 3D scanning solutions can also involve expensive equipment and specialized expertise, making them less accessible to smaller real estate agencies and individual property owners.

This project proposes an intelligent capture and reconstruction framework that allows users to photograph a property from multiple viewpoints using a smartphone. The system evaluates captured images through blur detection, brightness assessment, feature matching, and viewpoint analysis to determine whether the collected images are suitable for reconstruction.

Using COLMAP for camera pose estimation and 3D reconstruction techniques such as 3D Gaussian Splatting, the framework generates an interactive digital representation of the property. Its adaptive capture module analyses camera positions and spatial coverage to identify potentially underrepresented regions and recommend additional photographs from suitable viewpoints.

The resulting digital twin can be explored through an interactive 3D viewer, allowing prospective buyers and tenants to remotely visualize residential properties before arranging physical visits.

## Features

- **Adaptive Image Capture:** Guides users during property photography by identifying insufficient image quality and recommending additional viewpoints.
- **Image Quality Assessment:** Implements blur detection using Variance of Laplacian and brightness analysis to evaluate captured photographs.
- **Viewpoint and Overlap Analysis:** Uses ORB/SIFT feature detection and matching to estimate image overlap and identify redundant or poorly connected viewpoints.
- **Spatial Coverage Estimation:** Analyses camera poses and reconstructed sparse point clouds from COLMAP to identify regions with insufficient viewpoint coverage.
- **Intelligent Capture Recommendations:** Provides feedback such as retaking blurry images, capturing missing viewpoints, and moving towards underrepresented areas.
- **Automated 3D Reconstruction:** Integrates COLMAP with 3D Gaussian Splatting or a compatible neural reconstruction pipeline to generate 3D property representations.
- **Interactive Virtual Walkthrough:** Allows users to navigate, rotate, zoom, and explore reconstructed residential environments.
- **Web-Based Application:** Provides an accessible interface for uploading property images, monitoring capture quality, generating digital twins, and exploring reconstructed properties.
- **Modular and Scalable Architecture:** Separates image analysis, adaptive capture, reconstruction, and visualization into independent modules.

## Requirements

### Hardware Requirements

- Processor: Intel Core i5 or equivalent and above.
- RAM: Minimum 8 GB; 16 GB or higher recommended.
- GPU: NVIDIA GPU with CUDA support recommended for accelerated 3D Gaussian Splatting training.
- Storage: Sufficient storage for captured images, reconstruction outputs, and 3D scene files.
- Camera: Smartphone camera capable of capturing high-resolution photographs.

### Software Requirements

- Operating System: 64-bit Windows 10/11 or Ubuntu Linux.
- Programming Language: Python 3.10 or a version compatible with the selected reconstruction framework.
- Development Environment: Visual Studio Code.
- Image Processing: OpenCV and NumPy.
- Image Quality Assessment: Variance of Laplacian and image brightness analysis.
- Feature Detection and Matching: ORB/SIFT and RANSAC.
- Camera Pose Estimation: COLMAP.
- 3D Reconstruction: 3D Gaussian Splatting or Nerfstudio with its supported reconstruction pipeline.
- Backend Development: Python and FastAPI.
- Frontend Development: HTML, CSS, JavaScript and React.
- 3D Visualization: Three.js or a compatible Gaussian Splatting web viewer.
- Version Control: Git and GitHub.

*Note: GPU acceleration and CUDA versions must be compatible with the selected reconstruction framework. Exact library versions will be finalized during environment setup.*

## System Architecture

The proposed system consists of the following processing stages:

**1. Image Acquisition**
- User captures multiple photographs of a residential property using a smartphone.
- Images are uploaded to the application.

**2. Adaptive Capture Analysis**
- Blur and brightness assessment.
- Image overlap and feature matching.
- Viewpoint novelty analysis.
- Identification of potentially insufficiently captured regions.

**3. Capture Guidance**
- Generates image acceptance or rejection feedback.
- Recommends additional photographs.
- Provides directional guidance for improving spatial coverage.

**4. Camera Pose Estimation**
- COLMAP processes the collected images.
- Estimates camera positions and orientations.
- Generates a sparse 3D point cloud.

**5. Digital Twin Generation**
- Camera poses and images are passed to the selected reconstruction pipeline.
- 3D Gaussian Splatting generates the 3D scene representation.

**6. Interactive Visualization**
- The generated scene is loaded into a web-based 3D viewer.
- Users can navigate and explore the property remotely.

**Overall Workflow:**

Smartphone Image Capture  
↓  
Image Quality Assessment  
↓  
Feature Matching and Overlap Analysis  
↓  
COLMAP Camera Pose Estimation  
↓  
Spatial Coverage Analysis  
↓  
Adaptive Capture Recommendations  
↓  
Final Image Dataset  
↓  
3D Gaussian Splatting Reconstruction  
↓  
Interactive 3D Digital Twin  
↓  
Remote Real Estate Property Exploration
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/4eba986e-dd0c-4b60-9261-1fd16678326f" />

## Output

### Output 1 – Image Quality Assessment

Displays the quality of uploaded photographs based on blur, brightness, and image suitability.

Expected feedback:
- Image accepted.
- Image is blurry – retake required.
- Insufficient brightness – improve lighting.
- Image contains insufficient visual features.

### Output 2 – Adaptive Capture Guidance

Displays the current image capture status and recommendations for improving spatial coverage.

Expected feedback:
- Additional images required.
- Insufficient viewpoint overlap.
- Capture the underrepresented side of the room.
- Move towards the recommended viewpoint.

### Output 3 – Camera Pose and Spatial Coverage Visualization

Displays estimated camera positions, orientations, and the sparse point cloud generated using COLMAP.
<img width="1917" height="1078" alt="Screenshot 2026-09-19 123955" src="https://github.com/user-attachments/assets/3f4c728f-5232-43d5-a9be-e6db0dd0af1f" />

### Output 4 – Interactive 3D Digital Twin

Displays the reconstructed residential property, allowing users to rotate, zoom, navigate, and explore the virtual environment.
<img width="1917" height="1066" alt="Screenshot 2026-09-19 124013" src="https://github.com/user-attachments/assets/e9828f4d-ecc3-46de-9cd3-c365408e7a8a" />

### Performance Evaluation

The system will be evaluated using measurable parameters such as:

- Image quality acceptance rate.
- Image overlap and feature matching rate.
- Camera registration rate.
- Spatial coverage estimation.
- Reconstruction completeness.
- PSNR, SSIM and LPIPS where suitable reference images are available.
- Reconstruction processing time.
- Interactive rendering performance.

*Note: Actual performance values and accuracy percentages will be reported only after conducting experiments.*

## Results and Impact

The proposed system aims to improve the accessibility and reliability of 3D digital twin generation for the real estate industry by reducing the dependency on expensive scanning equipment and professional photography setups.

The adaptive capture framework helps non-expert users collect more suitable photographs by identifying poor-quality images, insufficient overlap, and potentially missing viewpoints before final reconstruction.

The generated digital twins provide prospective buyers and tenants with a more immersive understanding of residential properties compared with conventional 2D photographs. This can help reduce unnecessary physical property visits, improve remote property evaluation, and support real estate agents in presenting properties more effectively.

The project also establishes a foundation for future developments such as automated room measurements, property condition assessment, furniture placement visualization, and multi-property digital twin management.

## Articles Published / References

1. J. L. Schönberger and J.-M. Frahm, "Structure-from-Motion Revisited," *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR)*, 2016.

2. J. L. Schönberger, E. Zheng, J. Pollefeys, and J.-M. Frahm, "Pixelwise View Selection for Unstructured Multi-View Stereo," *European Conference on Computer Vision (ECCV)*, 2016.

3. B. Kerbl, G. Kopanas, T. Leimkühler, and G. Drettakis, "3D Gaussian Splatting for Real-Time Radiance Field Rendering," *ACM Transactions on Graphics*, vol. 42, no. 4, 2023. DOI: 10.1145/3592433.

4. B. Mildenhall et al., "NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis," *European Conference on Computer Vision (ECCV)*, 2020.

5. M. Tancik et al., "Nerfstudio: A Modular Framework for Neural Radiance Field Development," *ACM SIGGRAPH 2023 Conference Proceedings*, 2023. DOI: 10.1145/3588432.3591516.
