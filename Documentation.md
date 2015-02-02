Inspired by following CG Cookie tutorial: http://cgcookie.com/blender/cgc-courses/creating-ken-burns-effect

# Motivation
I have seen the tutorial mentioned above and wanted to use the method without doing stuff multiple times (adding cameras and sequences).

# How the slideshow is working
The addon needs the 'images as planes' addon for adding the images. After that each image plane gets a camera. Now its possible to move and animate every camera to match the image plane.
For each camera a scene strip is added in the VSE. Now with some effect strips you have your moving slideshow.

# How to use
## Step by step
1. Install and enable the Addon (http://blender.org/manual/extensions/python/add_ons.html)
2. In the tool shelve open the 'Slideshow' panel
3. Click the 'Init scene' button to set 'Blender Render' and OpenGL settings.
4. ![Images as planes options] (https://raw.githubusercontent.com/hapit/blender_addon_dynamic_slideshow/doc_pics/images_as_planes_options.png)
Click the 'Images as Planes' button. Enable 'Align Planes' and set the offset so you can zoom in and out without having the previous/next image visible in the camera. Enable 'Shadless' Material for rendering.  
5. Click the 'Add camera' button. **Use the button**, because it also sets some properties.
6. Move and animate the added camera as you like. This will be the default for all added cameras, so be carefull.
7. Set the slideshow properties:
  - 'Start frame': Frame where the first sequence is added to the VSE.
  - 'Length': The lenght of the sequence **without the effect length**. The complete length of a middle sequence is this length plus two times the effect length.
  - 'Effect length': The duration of the transition between to sequences.
6. Click the 'Setup slideshow' button. It adds the cameras and sequences.
7. Now your able to move/animate each camera. With camera view enabled you can move with the 'Camera navigation' buttons or select a sequence and use the 'Activate camera from current sequence' button to jump to the selected sequence camera. 

## Addon planel and views explained
### View
![Screenshot](https://raw.githubusercontent.com/hapit/blender_addon_dynamic_slideshow/doc_pics/screenshot.png)
(image used in screenshot https://unsplash.com/ from Oisin Conolly http://oacdesigns.com/portfolio/)

1. Dyn. slideshow panel
2. Camera view in the 3D View, here you move/animate the camera.
3. The VSE with the active sequence highlighted with a white boarder.
4. The VSE preview
5. The OpenGL render buttons
6. The 'Refresh Sequencer' button. Use often if something isn't displaying in the preview as it should.

### Panel
![Screenshot](https://raw.githubusercontent.com/hapit/blender_addon_dynamic_slideshow/doc_pics/dynamic_slideshow_panel.png)


# Tips and tricks
- I use the 'Video Editing' screen layout and change the 'Graph Editor' to '3D View'
- If something is not displayed in the 3D View or VSE preview then check following shading options:

3D View (Ctrl-N panel) Shading:
![3dView shading](https://raw.githubusercontent.com/hapit/blender_addon_dynamic_slideshow/doc_pics/3dview_shading.png)

VSE preview (Ctrl-N panel) Shading:
![3dView shading](https://raw.githubusercontent.com/hapit/blender_addon_dynamic_slideshow/doc_pics/vse_preview_shading.png)
