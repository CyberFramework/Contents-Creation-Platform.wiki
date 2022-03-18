# Motivation background
## Metaverse
>Due to the increase in non-face-to-face activities caused by the Corona Pandemic, interest in the Metaverse platform, a virtual environment that can replace reality, is increased more rapidly.<br>
>Metaverse is a new term that combines "meta" which means virtual and transcendental, and "universe," which means the world and the universe.<br>
>Using metaverse, many offline activities replaced for people to gather and work online.<br>

## MR
>Mixed reality blends the real and digital worlds to provide a natural and intuitive 3D environment.<br>
>This new technology is based on advances in computer vision, graphics processing, display technologies, input systems, and cloud computing.<br>
>It is currently being used in various industrial fields such as education, medical care, exhibitions, architecture, and manufacturing sites as well as entertainment that is commonly thought of, and this use is being extended to all industries.<br>

## a) Planning
Paying attention to the growing interest in the virtual reality industry, we have planned a metaverse platform using [HoloLens](https://www.microsoft.com/en-us/hololens) as a related project, <br>

## b) Materialize 
The specific operation method makes the real space 3D mesh based on information such as distance and brightness calculated through the HoloLens, etc.,<br>
If you install a virtual object here, you can save the ID and coordinates on the server.<br>
In short, virtual objects are placed in reality and stored.<br>

## c) Core applicated technology
 - ### ASA
>The goal of our project is to provide an active and interactive metaverse environment where users can share the same experience by utilizing HoloLens' spatial awareness technology.<br>
>[Microsoft Azure Special Anchor](https://docs.microsoft.com/ko-kr/azure/spatial-anchors/overview) is the core technology of our project. This technology makes it possible to share spatial coordinates of objects based on scanned information on the surrounding environment.<br>

 - ### MRTK
>MRTK-Unity is a Microsoft-driven project that provides a set of components and features, used to accelerate cross-platform MR app development in Unity.<br>
>[MRTK-Unity](https://github.com/Microsoft/MixedRealityToolkit-Unity)
>By using MRTK, it was possible to create builds for mobile and HoloLens without separate complex additional programming.<br>

# Function & Key features

## a) Metaverse platform (Contents Creation Tool)
 - Metavers Contents Creation for Sharing : <br>
> Content providers create and edit to upload content for users to use.<br>
With contents creation tool, virtual 3D models can be placed in a one-to-one correspondence with the real world.<br>
> It is uploaded to the server and can be shared with multiple users through the use of the main application.<br>

## b) Interactive Mixed Reality
 - Interaction :<br>
>Using MRTK technology, function that allows users to treat a virtual model like a real object was implemented.<br>
>User can rotate, move and throw virtual 3d objects provided by the app just like real objects.<br>
 - Sidebar editing :<br>
>Also, in case the object is not in the desired position because the real world coordinates and the virtual world coordinates do not match due to an error between the camera and the GPS sensor, sidebar is provided for detailed editing of size, position, and rotation information.<br>

## c) Real-time Spatial & Interaction Information Transmission
 - Real-time Spatial Information :<br>
>Using ASA technology that maps the current location to actual earth coordinates based on camera, depth information, and GPS.<br>
 - Interaction information :<br>
>Changes in virtual model modeling and anchor-based virtual location information are reflected in real time using AWS Ec2 instance through MySQL.<br>

# Purpose & Expected Utilization
This project is expected to be used in various industries that are already using MR technology.<br>
Since the information about moving objects is calculated in real time, it will show better performance in areas where you want to share 3D images to explain to others.<br>

were using the architecture and interior industries as project demonstration examples which already have a lot of 3D data.<br>


