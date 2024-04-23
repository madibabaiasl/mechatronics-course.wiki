## Introduction to computer vision 

The goal of **computer vision** is to **create machines that can see**. Computer vision engineering aims to develop **mathematical models** that can **explain and emulate** how **sight/vision works**. These **mathematical models** can be used to **enable computers to process images**. An **image** is a **static view of the world at a particular instant of time**. Therefore, **images need to be converted to a mathematical format**, as well. In this section, we will go through the very basics of computer vision before applying some of these concepts ourselves.

### Image formation 

**Image formation** refers to the process by which an **image is created**, either in the **human eye** or in **optical devices such as cameras**. In the context of optics, image formation typically involves the **interaction of light with lenses** or **mirrors** to produce a **focused representation of an object**. The result of this is the **projection of a 3D scene onto a 2D plane** (like a wall, a movie theater silver screen, or a photosensitive material, etc.). One thing we know from elementary school physics is that **light travels in straight lines** and **bounces off objects**, creating a **reflection**. This reflection might not always be clear, given the nature of the surface. The blurry reflection is sometimes attributed to the fact that a single point in the physical world reflects many light rays and not just one in different directions, so when these light rays fall on an object they interfere with other light rays coming from other points in the physical scene. This led to the **"pin-hole" camera invention**, which allows **light to pass through a very small hole**. This means that, theoretically, only a single light ray coming from a single point in the scene could pass to the other side and hit the wall. This way a-somewhat-clear, inverted image of the scene could be formed on the wall.

<figure>
<p align="center">
<img width="391" alt="pinhole_model" src="https://github.com/madibabaiasl/mechatronics-course/assets/118206851/dd36a8c6-4e79-4881-b9f3-2d36cb3449b5">
<figcaption> <p align="center"></figcaption> </p>
</p>
</figure>

