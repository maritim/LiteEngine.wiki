Linux Install Guide
=================

Install and configure dependecies
--------------------

* Install dependecies

        sudo chmod +x setup.sh
        sudo ./setup.sh
    
Build
-----

* Compile the project

        mkdir Build && cd Build
        cmake -DCMAKE_BUILD_TYPE=Release .. && make && cd ..
        
* Run the application using a prototype scene

        ./Build/LiteEngine --startscene Assets/Scenes/Prototype.scene --gamemodule Build/Editor/libLiteEditor.so

Windows Install Guide
=================

Install and configure dependecies
--------------------

* All the necessary dependencies for Windows are already in **/3rdparty** folder
    
Build
-----

* Generate the Visual Studio project using **CMake** into a new folder **/Build/**
* Open the **LiteEngine.sln** inside **/Build/** 
* Build only on **Release**

Run
-----

* Add next debugging directives on project settings
  * Command Arguments

        --startscene Assets/Scenes/Prototype.scene --gamemodule Build\Editor\Release\LiteEditor.dll

  * Working Directory

        $(ProjectDir)..\..

* Copy all .dll files from **/3rdparty/bin/** into **Build/Editor/Release/**
