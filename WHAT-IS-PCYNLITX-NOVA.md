
# WHAT IS PCYNLITX NOVA BASICALLY ?

<p align="justify"> In the introduction of the pcynlitx nova platform, the start point must be description of the pcynlitx nova platform. In fact, pcynlitx nova is not a classical C++ build system. Instead, it is an innovative software development tool providing an infrastructure for automaticaly build and/or compile C++ source codes with their dependencies without writing any configuration file or code. </p>

<p align="justify">The current version of the pcynlitx nova can generate automatically either a C++ build system including classical GNU-Makefiles with related scripts in a hieracical directory order or CMAKE configuration files for your git repository. Therefore, pcynlitx nova can also be named as automatic C++ build system configuration file generator. The main objective of the pcynlitx project is to develope the software development tools and/or libraries simplifying C++ software development process. Similarly, on the pcynlitx nova platform, the software developer only specifies the directories in which the source files and libraries exist by means of a__ graphical user interface and the pcynlitx nova platform produces C++ build system and/or configuration files. In other words, the sofware developer only selects the directories from a gui panel and then, the build systems are constructed automatically. On the next sections, the construction mechanism of the pcynlitx nova platform will be given.  </p>

<p align="justify">In addition to this, you can also you pcynlitx nova gui as a classical text editor </p>

# What is the innovation on pcynlitx nova ?

<p align="justify"> On the current C++ build systems, the user must write configurations and file lists in a some level. However, pcynlitx nova can writes configurations files and/or build systems automatically for nontrivial C++ repositories without manuel coding. In my oppinion, this structure of the pcynlitx nova can be good start point for fully automatic C++ build system configuration.  </p>

# How does pcynlix nova produce dependency information ?

<p align="justify"> The pcynlitx nova platform has two main components. The first one is a graphical user interface and the second one is kernel. The graphical user interface is used in order to collect directory and compiler informations and managing the interraction between the user and kernel (printing the preferences, starting the build operations ext ). The kernel works in a cooperation with git version control system. In this process, the git version control system gives information about the paths of the source files which belong the local git repository. Then, the kernel reads the source files and extracts dependency information. The pcynlitx kernel performs much of the works in parallel and therefore, dependency determination process is done in a reasonable time period. </p>

<img width="785" height="700" alt="pcynlitx_kernel" src="https://github.com/user-attachments/assets/e7a33a79-32cc-4f98-b011-25aa1fcd0e7f" />

# C++ build system production process ( a brief explanation )

<p align="justify"> In fact, automatic build system construction is performed in several steps. Although the actual construction process is more complex, I have listed some steps which are followed on the automatic build system construction. </p>

1. **Project file construction:** The user enters preferences from a GUI panel and a descriptor file (or a project file ) is constructed automatically.
2. **Project file reading:** The preferences are read by a subsystem of the kernel.
3. **Receiveing the project file list from git:** The list of files existing on the project repository and their paths are received from the git version control system.
4. **Determination of the type of the files:** The meta‐program which is in fact a software component of the pcynlitx nova platform determines the type of the files existing on the repository in terms of source file relation. In other words, the meta program determines whether the files are source files or other kinds of file.
5. **Reading the source files:** The source files are read line by line and their contexts are stored in to the memory as a proper data structure.
6. **Dependency determination:** The header declarations of the source files are determined and the dependencies of the each header existing on the source code is determined recursively. ( In addition to this,the C++ modules will be added in the future. I have started from the headers for backward compatibility )
7. **Build System Construction:** After dependencies determined, build systems and/or configuration files are written.


# The build system types which can be constructed

<p align="justify"> Currently, pcynlitx nova can write CMAKE list files and the build systems including GNU‐Make files and script files. However, the pcynlitx nova platform can produce a C++ build system for any size of the C++ project and therefore, it can be used as a translator for one build system to the others in the future. ( For instance CMAKE to Basel ) </p>

<img width="646" height="333" alt="supported-build-systems" src="https://github.com/user-attachments/assets/17a5ab41-a82d-4185-8e64-1ad0ada73122" />