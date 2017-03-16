Google cardboard app:

1. Google Cardboard is a virtual reality platform. Google creates a basic spec for “Cardboard compatible” viewers.
2. Basically an app splits an image on your phone’s screen into two. We then insert phone into a reader, and using two special lenses, you are given a 3D VR type affect might pale in comparison to high-end VR experiences like you’d find with an Oculus Rift, but is actually pretty impressive considering the low-key investment here.
Video Games:
Controlling the games is done a few different ways, but most commonly you interact by looking at things long enough to select them. You can also look around the VR world just as you would in the real world, by moving your head.

Panorama View: For Panorama view we have used the following code Panorama view
 panoWidgetView = (VrPanoramaView) findViewById(R.id.pano_view);
    panoWidgetView.setEventListener(new ActivityEventListener());

we have to provide the default image in assets and provide the description and values in Values.xml, Strings.xml where we provide the title, subtitle and description of the page we want to see and the image is then rendered in Panorama view or 360 view.

Output: output is shown in screenshots in output screenshots folder of Lab 8 submission

Game Treasurehunt:
For this we create a 3D view using cube features
String code = readRawTextFile(resId);
    int shader = GLES20.glCreateShader(type);
    GLES20.glShaderSource(shader, code);
    GLES20.glCompileShader(shader);

which takes cube parameters and renders in 3D view along with Audio engine

