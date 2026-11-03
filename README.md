# eduNET Resource(s)
Public static resources such as desktop backgrounds needed by eduNET-imaged PCs.

## Background
Intune policy tells eduNET-imaged PCs to load their desktop background image from a publicly-accessible URL. Previously the URL used was on www.armywarcollege.edu, but that site no longer exists. Our AFPIMS web presence has anti-bot layers which stop it from being used as a replacement to host the desktop background image. In light of that, this repo serves as a new host for the image.

## How to use
Upload the resource to this repo. Once uploaded, a link like `https://raw.githubusercontent.com/armywarcollege/eduNET/main/desktop.jpg` will point directly to the file.

## Caution
Since the desktop background image is (and always was in the past) publicly-accessible, it must not contain any non-publicly-releasable information. 

## Alternatives to this technique
There is another option that could replace this repo route: A Win32 app.

Basically, Intune could run a Win32 app which would copy the desktop background image to a location on the eduNET-imaged PC. Then the policy could use `file:///C:/...` to point at the local image. This would arguably be a more elegant long term solution.
