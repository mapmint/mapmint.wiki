## Organization Name: [MapMint](http://mapmint.com/) 
## Parent Organization: [OSGeo](https://www.osgeo.org/)

### Google Summer of Code 2017
Number of Projects: 2 

Successful: 2

**Project 1: [Integrating istSOS as a data store in MapMint](https://summerofcode.withgoogle.com/archive/2017/projects/6140850555846656/)**

**Student**: Niroshan Bandara

**Mentors**: [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay), [Massimiliano Cannata](https://wiki.osgeo.org/wiki/Massimiliano_Cannata), [Sittichai Choosumrong](https://wiki.osgeo.org/wiki/Sittichai_choosumrong)

**Project 2: [Adding Audio/Video and SOS input support in the MapMint4ME](https://summerofcode.withgoogle.com/archive/2017/projects/5784917489221632/)**

**Student**: Rajat Shinde

**Mentors**: [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay), [Milan Antonovic](https://wiki.osgeo.org/wiki/Milan_Antonovic), [Sittichai Choosumrong](https://wiki.osgeo.org/wiki/Sittichai_choosumrong)

### Google Summer of Code 2018
Number of Projects: 1

Successful: 0

**Project Title**: Supporting Other Geometries Recording in MapMint4ME

**Mentors**: [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay), [Rajat Shinde](https://wiki.osgeo.org/wiki/User:Rajatshinde)
 
### Google Summer of Code 2019
Idea(s):

#### **1. Adding Augmented Reality (AR) support to the MapMint4ME Android Application**

MapMint4ME (MM4ME) is an android application with the capability to record data on the field without internet connectivity. It gives users the facility to store any kind of alphanumeric data. Users are able to take photos, record their position, and view their current location on a map based on the configuration settings of their MapMint server. When the user returns back to a place with access to the internet, the recorded data can be uploaded back to the MapMint server. In 2017, we added the video and SOS capability to the MM4ME app for convenient remote data acquisition using cell-phones. In this project, we are expecting the student to add the AR capability to the MM4ME app.

**Mentor**: [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay), [Rajat Shinde](https://wiki.osgeo.org/wiki/User:Rajatshinde)

**Difficulty**: Medium

**Pre-requisites**: Android Development for AR applications, Javascript, JAVA

**Test**: Students interested in working on this project idea has to successfully perform the following tasks in the Student application period.
- Test for the understanding of Github (Version Control)
   - Fork the [MapMint4ME](https://github.com/mapmint/MapMint4ME) Github repository and create a task list in the **issues** section of the repository.
- Test for the understanding of Android Studio and MapMint4ME coding style
   - Setup [Android Studio](https://developer.android.com/studio) for development.
   - Build the MapMint4ME application on Android Studio.
- Test for the understanding of Augmented Reality Development
   - Implement a basic AR feature in the MapMint4ME Android application. It could be an implementation of AR functionality (based on [ARCore](https://developers.google.com/ar/)) on a button click from the MapMint4ME application.

The link to the Github repository should be mentioned in the final **student proposal** for the Google Summer of Code 2019.

The students are encouraged to reach out to [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay) or [Rajat Shinde](https://wiki.osgeo.org/wiki/User:Rajatshinde) for any queries regarding the above-mentioned test. The queries can also be posted to OSGeo SOC mailing list- soc@lists.osgeo.org.

#### **2. Porting MapMint from Python 2.x to Python 3.x.**

MapMint is a web-based Geographic Information System (GIS), which is designed to facilitate deployment of Spatial Data Infrastructure (SDI). In an SDI, geographic data, metadata, tools, and the users are connected in an interactive manner in a framework so as to use the spatial information in an efficient and flexible way. MapMint combines various different software in a complete and coherent web mapping platform, thus helping users in building their own maps and web-applications. These web-services are built on top of the ZOO-Project. In this project, we intend the student to develop code for porting MapMint from Python 2.x to Python 3.x.

**Mentor**: [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay), [Rajat Shinde](https://wiki.osgeo.org/wiki/User:Rajatshinde)

**Difficulty**: Medium

**Pre-requisites**: Understanding of Python, Geographic Information Systems

**Test**: Students interested in working on this project idea has to successfully perform the following tasks in the Student application period.
- Test for the understanding of Github (Version Control)
   - Fork the [MapMint](https://github.com/mapmint/mapmint) Github repository and create a task list in the **issues** section of the repository.
- Test for the understanding of Python
   - Convert ``ogr base-vect-ops`` from Python 2.x to Python 3.x as an example

The link to the Github repository should be mentioned in the final **student proposal** for the Google Summer of Code 2019.

The students are encouraged to reach out to [Gérald Fenoy](https://wiki.osgeo.org/wiki/User:Djay) or [Rajat Shinde](https://wiki.osgeo.org/wiki/User:Rajatshinde) for any queries regarding the above-mentioned test. The queries can also be posted to OSGeo SOC mailing list- soc@lists.osgeo.org.

We are in the process of updating our idea list for the Google Summer of Code 2019. Stay tuned.

We highly encourage students to come up with their own ideas and share them with the community for discussion.
For any details, please send us your queries to the [ZOO discuss list](zoo-discuss@lists.osgeo.org).

### Google Summer of Code 2020
Idea(s):

#### **1. Enhancing ARScale and CloudAnchor support (implemented in GSoC 2019) to the MapMint4ME Android Application**

MapMint4ME (MM4ME) is an android application with the capability to record data on the field without internet connectivity. It gives users the facility to store any kind of alphanumeric data. Users are able to take photos, record their position, and view their current location on a map based on the configuration settings of their MapMint server. When the user returns back to a place with access to the internet, the recorded data can be uploaded back to the MapMint server. 
In 2019, we added the AR support to the MapMint4ME. The support was to implement ARScale and CloudAnchor support to the MapMint4ME application. The CloudAnchor was used to implement anchors for representing virtual world object. In this project, we are expecting the student to enhance the AR capability to take the GSoC 2019 development to the next level.

**Mentor**: [Gérald Fenoy](https://www.osgeo.org/member/gerald-fenoy/), [Rajat Shinde](https://www.osgeo.org/member/shinde/)

**Difficulty**: Medium

**Pre-requisites**: Android Development for AR applications, Javascript, JAVA

**Idea in Detail**: We are expecting following deliverables from the project:
- In GSoC 2019, the anchors were stored in Firebase. We are proposing the storage of Anchors locally in the MapMint4ME App and this subsequently can be exported to the Web interface of MapMint.
- Extending the ARScale support of measuring distance to measure Area of the selected Anchor space.
- Implement a feature to visualize the GPS details in the MapMint4ME app. The GPS readings should be captured from the inbuilt GPS module of the Cell phone.

**Test**: Students interested in working on this project idea has to successfully perform the following tasks in the Student application period.
- Test for the understanding of Github (Version Control)
   - Fork the [MapMint4ME](https://github.com/mapmint/MapMint4ME) Github repository and create a task list in the **issues** section of the repository.
- Test for the understanding of Android Studio and MapMint4ME coding style
   - Setup [Android Studio](https://developer.android.com/studio) for development.
   - Build the MapMint4ME application on Android Studio.
- Test for the understanding of Augmented Reality Development
   - Implement a basic AR feature in the MapMint4ME Android application. It could be an implementation of AR functionality (based on [ARCore](https://developers.google.com/ar/)) on a button click from the MapMint4ME application.

**References**:
1. [GSoC 2019 Report: Adding Augmented Reality (AR) support to the MapMint4ME Android Application](https://github.com/AdityaChondke/MapMint4ME/wiki/Final-Report-GSoC-2019)

The link to the Github repository should be mentioned in the final **student proposal** for the Google Summer of Code 2020.

The students are encouraged to reach out to [Gérald Fenoy](https://www.osgeo.org/member/gerald-fenoy/) and [Rajat Shinde](https://www.osgeo.org/member/shinde/) for any queries regarding the above-mentioned test. The queries can also be posted to OSGeo SOC mailing list - **soc(AT)lists(DOT)osgeo(DOT)org**.

We are in the process of updating our idea list for the Google Summer of Code 2020. Stay tuned.

We highly encourage students to come up with their own ideas and share them with the community for discussion.
For any details, please send us your queries to the ZOO discuss list- **zoo-discuss(AT)lists(DOT)osgeo(DOT)org**.


### Google Summer of Code 2021
Idea(s):
1. **Implement 3D scene visualization support using Potree and integrate with MapMint**
 
MapMint is a web-based Geographic Information System (GIS), which is designed to facilitate deployment of Spatial Data Infrastructure (SDI). In an SDI, geographic data, metadata, tools, and the users are connected in an interactive manner in a framework so as to use the spatial information in an efficient and flexible way. MapMint combines various different software in a complete and coherent web mapping platform, thus helping users in building their own maps and web-applications. These web-services are built on top of the ZOO-Project. With this project, our vision is to integrate 3D visualization support in the MapMint project so as to move towards integrating the earlier Augmented Reality support implementations with 3D visualization.

**Mentor**: [Gérald Fenoy](https://www.osgeo.org/member/gerald-fenoy/), [Rajat Shinde](https://www.osgeo.org/member/shinde/)

**Difficulty**: Medium

**Pre-requisites**: Python, JavaScript, 3D Visualization

**Time of the project**: ~175 hrs over 10 weeks

**Idea in Detail**: 
We are expecting following deliverables from the project:

- We will provide a 3D scene dataset processed using [OpenDroneMap](https://www.opendronemap.org/) for the Potree Visualization.
- Currently, MapMint project is capable of processing georeferenced imagery out of the box. With this project, we expect to add a support in the form of a layer switcher tab to switch between visualizing the Openlayers map and the 3D visualization using Potree.

**Test**: Students interested in working on this project idea have to successfully perform the following tasks in the Student application period.

- Test for the understanding of GitHub (Version Control)
    - Fork the [MapMint Github](https://github.com/mapmint/mapmint) repository and create a task list in the issues section of the repository.
- Test for the understanding of 3D visualization
    - Setup [Potree](https://github.com/potree/potree) locally and visualize a 3D scene (any of the .las, .obj, .ply file)
- Create a pull request to the MapMint repository with your code.

The students are encouraged to reach out to [Gérald Fenoy](https://www.osgeo.org/member/gerald-fenoy/) and [Rajat Shinde](https://www.osgeo.org/member/shinde/) for any queries regarding the above-mentioned test. The queries can also be posted to OSGeo SOC mailing list - **soc(AT)lists(DOT)osgeo(DOT)org** or also on the [ZOO Project Slack Channel](zoo-project.slack.com)

We are in the process of updating our idea list for the Google Summer of Code 2021. Stay tuned.

We highly encourage students to come up with their own ideas and share them with the community for discussion.
For any details, please send us your queries to the ZOO discuss list- **zoo-discuss(AT)lists(DOT)osgeo(DOT)org**.