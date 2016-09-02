# Overview
   1. Setting up the Unity Project
   2. Getting the Assets from the Dropbox
   3. Getting the Most Recent Code from Github

## Setting up the Unity Project

Nothing crazy here, just create a brand new project with Unity if you haven't done so already.

## Getting the Assets from the Dropbox

Locate the Unity project on your file system, if you're on windows the game should be in your User folder. 
You can also open the folder that contains your project by right clicking on the `Assets` icon in the `Project` tab followed by `Show in Explorer` like in the following image.

![Open Containing Folder](https://s3-us-west-2.amazonaws.com/kirill.bucket/Tesla%27s+Adventure/Getting+Started+Guide/Step002_001.jpg?X-Amz-Date=20160902T151457Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=5590353eaa772c42a243354a549b708a85c0519bab222cb3e4b81080aa14dd1b&X-Amz-Credential=ASIAJIFY7XJIY4GZEG3A/20160902/us-west-2/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=FQoDYXdzEHgaDIMLww46aNgYEdHukyL6Aaq80IFTCcUQiuwwDIaSLSec/Sz%2BlKO8lV87lyy37bh28IeDKflJIqia2Lsi5sb7fgWOvfgOmHF3JB2tf8FmTRUgwhSl9y%2Bicz1%2BJszAvYoOUp3BFs0xlja5yM/t1ByYmGg9OHp7eqZkuhSIXYfrAkC7kLidCwucQJ7tacxJhMc48MsXqr75QCdQewhpjn/NKl7YzmLCHw11w9FzufMoMtPo4/HojLJ5GXO9PCg%2BTeSy9FAyVBKxBXJmYgisWryxDZGTES96OBrGyPb2ihBeHpjXNpz/FJYXbge2CCEyXG7NXgtHRmwqs2zhR2ePUG9v1hivzHVl4tqRbSool62mvgU%3D)

Now just copy files from the DropBox to your project folder, replace files if the OS prompts you to do so.

## Getting the Most Recent Code from Github

Now you are ready to get the most up to date code from github. Open the terminal window and get to the folder that contains your project and type the following:

    git clone https://github.com/ExtraordinaryGMen/TeslasAdventure

This will get the latest code and add extra files to your folder to make it recognizable to git. You will need to clone it only once, further on you will have to do:

    git pull origin [branch_name]

In order to keep your branch up-to-date.
