## PixelGram
# Overview
Having access to a camera 24/7 has its benefits. Everything can be captured. The downside is, how can we store all these images and share them? Our photo sharing application "PixelGram" makes it the best way to store photos online when you use multiple devices to photograph. PixelGram allows bulk upload of images as well as supports automatic photo backup from various devices. The users can log in through their Google, IU, or GitHub credentials. This app allows the users to organize their photos into albums/folders and also tag their images with names and locations for searchability ease. The images stored by the user will be grouped on a timeline. The users can further share the images or albums privately or with a group of individuals. The photos are stored in the cloud and can be retrieved from offline systems as and when required. With PixelGram It's easier, safer, and quicker to efficiently store & share your captured moments online.

# Napkin diagram
![Napkin diagram](https://user-images.githubusercontent.com/66148226/106688289-d0105680-659b-11eb-9f1e-f5432a3ad4e2.jpg)

# Application Flows
![Control flow](https://github.com/airavata-courses/PixelGram/blob/main/Control%20Flow.jpeg)
![Data flow](https://github.com/airavata-courses/PixelGram/blob/main/DataFlow.jpeg)

# Mockups and design sketches

The UI mockups of PixelGram show the design and basic functionalities of the application. The mockups help you know
what all users can do and how they are redirected from one screen to the other. The different options a user can explore are
uploading photos, downloading and sharing the images and filtering based on tags, etc.
Below is the link for the Adobe XD package which you can import and test to understand the control flow.
[Adobe XD] (https://github.com/airavata-courses/PixelGram/blob/main/UX%20design%20prototype/UX%20design%20Prototype.xd)

! [Home page] (https://github.com/airavata-courses/PixelGram/blob/main/UX%20design%20prototype/Design%20sketches/SignIn_Page.jpg)
the user will be having multiple options to log in, either with the PixelGram creds or a 3rd party login method like Google/ IU/ GitHub
! [Home page] (https://github.com/airavata-courses/PixelGram/blob/main/UX%20design%20prototype/Design%20sketches/Home_page.jpg)

! [Home page] (https://github.com/airavata-courses/PixelGram/blob/main/UX%20design%20prototype/Design%20sketches/Menu_bar.jpg)
! [Home page] (https://github.com/airavata-courses/PixelGram/blob/main/UX%20design%20prototype/Design%20sketches/Share-screen.jpg)
! [Home page] (https://github.com/airavata-courses/PixelGram/blob/main/UX%20design%20prototype/Design%20sketches/photo_view%20menu.jpg)


# The Design Architecture
* Client Frontend Frameworks: React JS
* Client Backend Frameworks: SpringBoot (Java 11), Node JS, Express JS
* Microservices built-in languages: Java, Python, C#
* Containerization Platform: Google Kubernetes Engine
* Messaging Queue: Apache Kafka
* Database: MongoDB
* Cloud/blob storage: Google drive/ Iu storage
* APIs: REST