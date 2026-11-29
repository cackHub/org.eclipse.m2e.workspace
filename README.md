Error message after Project -> Update Maven Project. 
Property	Value
product-id	org.eclipse.epp.package.java.product
bundle-id	20261119-0923
bundle-version	2026-12 M3 (4.42.0 M3)
java.vendor	https://jdk.java.net/27/ 
java.version	27.0.1.1

org.wnt.wnt01read 

Cannot nest 
'org.wnt.wnt01read/src/main/java/org.wnt.wnt01read/org/wnt/wnt01read' 
inside 
'org.wnt.wnt01read/src/main/java/org.wnt.wnt01read'. 
To enable the nesting exclude 'org/' from 
'org.wnt.wnt01read/src/main/java/org.wnt.wnt01read'

'org/' isn't part of
'org.wnt.wnt01read/src/main/java/org.wnt.wnt01read' 


2026-11-29
Solution to the problem:

With the help of Google's AI, I figured out how to fix the error thrown by Eclipse. In previous versions of Java or Maven, the following structure was accepted: 

WnT-Place/wntplace/wnt01read/src/main/java/org.wnt.wnt01read/org/wnt/wnt01read

In the latest versions, a point (.) in the name of a physical folder on the hard drive is no longer allowed.
Everything worked perfectly again after an adjustment to:

WnT-Place/wntplace/wnt01read/src/main/java/org/wnt/wnt01read

The removal of org/ recommended in the error message would have affected the Maven structure.

By the way: I had great difficulty creating a copy of the very long error message. It would therefore be recommended to present it in an editable field. 
