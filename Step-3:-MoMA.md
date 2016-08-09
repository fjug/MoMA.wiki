# Tracking and Curating a Dataset

## [**Download MoMA**](https://db.tt/z2NjPVou)

<!-- Version history... -->

MoMA is written in Java and can be run from MacOS, LINUX, and Windows operating systems. 

We recommend you to install either the Java 8 Runtime Environment OR Java 8 Development Kit:
 * [Download Java 8 for Mac](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (Development Kit)
 * [Download Java 8 for Mac](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) (Runtime Environment)

To simplify starting MoMA we offer you a small [utility bash script](https://db.tt/CXQIuryL) which runs from within any terminal window (on Mac and LINUX).
The given example script expects you to set a environment variable `MM_HOME` that needs to point to the folder your downloaded MoMA to. This folder is then used by MoMA to store settings or dump error logs.

## Basic Functionality

To be written... by you maybe?

## Keyboard Shortcuts

| Shortcut | Function                        | Shortcut          | Function                        |
|----------|---------------------------------|-------------------|---------------------------------|
| t	   | Focus on time slider            | a                 | Show Cell Counting Panel        |
| r        | Reset optimization (tracking)   | s                 | Show Segm. & Assignment Panel   |
| o        | (continue to) Optimize          | d                 | Show Detailed Data Panel        |
| v        | Switch channel to show at 't'   | b                 | Toggle show segment annotations |
| ?,[0-9]  | I see ... cells!                | e                 | Export data...                  |

## Keyboard + Mouse

| Shortcut | Function                        | Shortcut          | Function                        |
|----------|---------------------------------|-------------------|---------------------------------|
| *click*  | Force segment / assignment.     | shift+*click*     | Hide all assignments below mouse. (Available in AssignmentView.) |
| ctrl+*click* | Avoid segment / assignment. | *right-click*     | Show all hidden assignments. (Available in AssignmentView.) |
| *click*+drag | Filter by min/max cost. (Available in AssignmentView.) | *double-click* | Enter min/max cost via textboxes. (Available in AssignmentView.) |
| shift+ctrl+*click* | Prune tracking starting at segment. |     |                                 |