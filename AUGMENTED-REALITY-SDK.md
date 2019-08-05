AUGMENTED REALITY SDK
Augmented Reality SDK facilitates many components within the AR 
application: AR recognition, AR tracking and AR content rendering. 
The recognition component works as the brain of the AR app. The 
tracking component can be stated as the eyes of the AR experience, 
and the content rendering is simply imaginative virtual objects and 
scenes on the real time information. An array of tools is provided to
developers through SDK, required to recognize, track and render AR 
application in the most efficient manner.
Augmented Reality SDKs can be organized in these broad categories: 
Geo-located AR Browsers, Marker based, Natural Feature Tracking
AR Browser SDKs allow users to create geo-located augmented 
reality applications using the GPS and IMU available on today’s 
mobile and wearable devices. Marker based SDKs employ special 
images, markers, to create augmented reality experiences. Natural 
Feature Tracking SDKs rely on the features that are actually present 
in the environment to perform the augmentation by tracking planar 
images or based on a SLAM (Simultaneous Location and Mapping) 
approach.
2.3.1 Metaio
The Metaio SDK is modular framework which consists of different 
components like rendering, capturing, tracking and the sensor 
interface along with the Metaio SDK interface which interacts
between the application and the other modular components.
Implementations details are encapsulated and different functionalities 
are realized through simple SDK APIs which connects with the other 
parts of the SDK, thus provide easy implementation of AR 
applications.
The Metaio SDK is compatible with all major platforms for software 
development: Android, IOS, Unity3D and Windows. The platform￾specific interfaces of the Metaio SDK supports easy interaction with 
any development environment. Its feature set contains marker or 
marker-less 2D and 3D tracking, POI’s tracking, support for QR code
27
and barcode reading, built in 3D renderer, optimizations for mobile 
chips, LLA Marker tracking, etc.
2.3.2. Vuforia 
The Vuforia platform uses superior, stable, and efficient computer 
vision-based image recognition technique and provides several 
features, enabling capability of mobile apps and frees developers
from technical limitations.
Vuforia platform consists of different components like Target 
Management System available on the developer portal (Target 
Manager), Cloud Target Database and Device Target Database and
Vuforia engine. A developer simply uploads the input image for the 
target that he wants to track. The target resources are then accessed by 
the mobile app either through cloud link or directly from mobile app 
local storage.
A Vuforia SDK-based AR application consists of Camera which 
capture frame and pass contents to the tracker, Image Convertor 
simply converts image taken by camera to a format suitable for
OpenGL ES rendering and for internal tracking, Tracker which can 
load and activate multiple dataset at same time which basically 
contains the computer vision real-world objects in camera video 
frames, Video Background Renderer to render camera image stored in 
the state object, Application Code which for newly detected targets 
query the state object which results in updating of application logic 
with new input data and rendering the augmented graphics overlay, 
Device Database to store marker targets in device itself and lastly
cloud database which stores the target in the cloud. 
2.3.3. Wikitude
Wikitude includes image recognition & tracking, supports 3D model 
rendering with overlaying of video and provides location-based AR. 
The Wikitude SDK [19] combines geo-based and image recognition 
capabilities to provide hybrid tracking and it is built heavily on web 
technologies (HTML, JavaScript, and CSS) which allow writing cross 
platform augmented reality experiences coined as ARchitect worlds 
and are basically ordinary HTML pages that can utilize the ARchitect 
API to create objects in augmented reality. Wikitude SDK into can be 
integrated to apps are by adding the platform specific view 
28
component called Architect View to the app user interface.
Wikitude SDK is a commercial solution but is also available as a trial 
version with some limitations like Wikitude logo in cam view etc. 
Wikitude SDK is currently available for Android and iOS platform.
Wikitude AR browser was first released on Android platform then 
extended to Blackberry, Bada, Windows Phone and iOS.
Wikitude also provide Wikitude studio which eases the development 
procedure, where no programming skills are required and app can be 
created by simply dragging object on the studio screen.
2.3.4. ARToolKit
ARToolKit is an open source marker-based AR library. It is a 
programming library for implementing augmented reality application
which overlays 3D virtual object on AR marker taken by the digital 
camera. Position and orientation of the virtual object is defined by
recognizing the position and the orientation of the AR marker based 
con computer vision algorithms.
ARToolKit supports multiple platforms and for the rendering part 
uses OpenGL; GLUT is used for the windows/event handler aspect 
and video library is hardware dependent and has standard API is 
provided for each platform. ARToolKit API is available in C.
ARToolKit library consists of AR module which contains marker 
tracking routines, calibration and parameter collection, Video module 
having video routines for capturing the video input frames, sub 
module is a collection of graphic routines based on the OpenGL and 
GLUT libraries, Gsub_Lite module has a collection of graphics 
routines, which is platform independent.
It was designed for personal computers and not for embedded 
devices. Hence porting it directly to
mobile platforms was difficult and impractical because it uses a lot of
FPU calculations. But over
the time lot of ARToolKit extension have been developed which 
support mobile platforms also.
Based on license type
Metaio, Vuforia, Wikitude, D’Fusion and ARmedia are available as 
free as well as commercial
SDK. ARToolKit is available as commercial as well as open source 
license.
 Based on platform supported
Metaio supports development of AR apps for android, iOS, Windows, 
Flash platforms. Vuforia supports development of AR apps for 
android and iOS platforms. Wikitude supports development of AR 
apps for Android, iOS and BlackBerry OS. D’Fusion supports 
development of AR apps for Android, iOS, Windows, Flash 
platforms. ARmedia supports development of AR apps for android,
iOS, Windows, Flash platforms. ARToolKit supports development of 
AR apps in Android, iOS, Linux, OSX, Windows platforms.