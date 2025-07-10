

# Welcome to the pcynlitx.nova wiki!

My name is Erkam Murat Bozkurt and I am a software engineer who developing special and innovative software solutions. I have developed every components and sub-systems of the pcynlitx nova platform by my self with limited time and resources. Therefore, the platform still is under development and it needs more tests and development effort. You can contact me any time with by email, linkedin or any social media. In addition to the documents which are given in this wiki pages, you can find video lectures and some technical documentations from the project web page which its link is given in below.  

WEB-PAGE: [PCYNLITX NOVA](https://www.pcynlitx.com/build_system_generator)

* pcynlitx.help@gmail.com
* erkam@pcynlitx.com
* https://www.linkedin.com/in/erkam-murat-bozkurt





## What is pcynlitx nova

In the introduction of the pcynlitx nova platform, the start point must be description of the pcynlitx nova platform. In fact, pcynlitx nova is not a classical C++ build system. Instead, it is an innovative software development tool providing an infrastructure for automaticaly build and/or compile C++ source codes with their dependencies without writing any configuration file or code. 

The current version of the pcynlitx nova can generate automatically either a C++ build system including classical GNU-Makefiles with related scripts in a hieracical directory order or CMAKE configuration files for your git repository. Therefore, pcynlitx nova can also be named as automatic C++ build system configuration file generator. The main objective of the pcynlitx project is to develope the software development tools and/or libraries simplifying C++ software development process. Similarly, on the pcynlitx nova platform, the software developer only specifies the directories in which the source files and libraries exist by means of a graphical user interface and the pcynlitx nova platform produces C++ build system and/or configuration files. In other words, the sofware developer only selects the directories from a gui panel and then, the build systems are constructed automatically. On the next sections, the construction mechanism of the pcynlitx nova platform will be given. 

## What is the innovation on pcynlitx nova ?

On the current C++ build systems, the user must write configurations and file lists in a some level. However, pcynlitx nova can writes configurations files and/or build systems automatically for nontrivial C++ repositories without manuel coding. In my oppinion, this structure of the pcynlitx nova can be good start point for fully automatic C++ build system configuration. 


## How does pcynlix nova produce dependency information ?

The pcynlitx nova platform has two main components. The first one is a graphical user interface and the second one is kernel. The graphical user interface is used in order to collect directory and compiler informations and managing the interraction between the user and kernel (printing the preferences, starting the build operations ext ). The kernel works in a cooperation with git version control system. In this process, the git version control system gives information about the paths of the source files which belong the local git repository. Then, the kernel reads the source files and extracts dependency information. The pcynlitx kernel performs much of the works in parallel and therefore, dependency determination process is done in a reasonable time period. 