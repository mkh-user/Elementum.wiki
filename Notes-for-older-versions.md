The Elementum project is a project resulting from the redesign of two obsolete projects, Elementum (LMS) and Elementum (ECM). In this note, we will examine them and the reason for their obsolescence and the creation of the current project.

# Elementum I: Elementum (LMS)

The Elementum project started with the **Elementum (Library Management System)** project, which is located in the [Subject-Team/Elementum repository](https://github.com/Subject-Team/Elementum) and is an automated management system for scripts that need to be used globally in a project, with the ability to automatically detect these scripts and add them to the project when the program is run.

The project was stopped before reaching the testing stage, because I decided to finish another version of the plugin first; now that that version has been canceled, I have also deprecated and archived it.

### [Subject Team Projects > Elementum I: Library Management System](https://github.com/Subject-Team/Elementum)

# Elementum II: Elementum (ECM)

This version was launched in the middle of the development of the first plugin, this version is a special plugin where some features were used for the first time as a test (and many of them have not been used anymore due to lack of functionality). This version was designed to extend the default classes of Godot 4, **Elementum (Extended Classes Manager)** (or just **Elementum (EC)**) provided new features for ease of use while being flexible, with support for a **non-native interface for Godot**, a **runtime management system**, a **comprehensive system for monitoring global variables** and a separate **profiler for formatting output**. Elementum II reached a high degree of perfection compared to Elementum I, but during the testing stages it was found that it was slow for runtime management and dynamic data.

### [Subject Team Projects > Elementum II: Extended Classes Manager](https://github.com/Subject-Team/Elementum-EC)

# Elementum III: Elementum (FGS)

Elementum III is the latest version of Elementum maintained in this repository. This version is a **Fast Game Setup tool** that is a superior version of the previous two projects. This version includes an in-editor interface that allows downloading libraries (using the method used in Elementum I), classes (taken from the Elementum II process), and new ready-made nodes.

Elementum III's download system, in-editor user interface, and automatic generation of new nodes are its new features compared to Elementum I and II. The library management method has been inspired by the original design of Elementum I, and the class management method in Elementum II has been replaced with an optimized and fast method so that the editor automatically supports it.

### [Mahan Khalili Projects > Elementum III: Fast Game Setup](https://github.com/mkh-user/Elementum)