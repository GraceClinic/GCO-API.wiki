Currently, we have 3 documents to keep us working towards project completion:  Member Console Wireframe, Member Class Diagram, and Project Schedule.  All three should serve as the anchor point for discussions.  There are by no means flawless nor are they meant to be.  They are only a way to divide the plethora of tasks amongst each other.  When you find discrepancies are pieces that make no sense, please let Jason know as soon as possible, so that he can correct or elaborate.  

**Project Schedule**  

1. Outlines all tasks and assigned resources
1. Update percent complete and current task assignment every two weeks.
1. Only work on the task assigned as shown in the Gantt.  If you are not, you are doing something wrong.  Let Jason know when the Project Schedule does not reflect the project needs.
1. Every two weeks, Jason pushes all uncompleted work forward and releverages the entire project timeline for the allocated resource load and task linkages.  This produces a new estimated delivery date.  We must drive this date to October 1st 2013.

**Member Console Wireframe**

1. Defines the general look and feel of the site.  This document simulates site interaction with various internal hyperlinks.  It does not show all site pages, only the ones deemed necessary to understand the intent of the site.
1. This document drives the creation of the Member Model Class Diagrams as well as the database schema itself.  The data organization presented by this document define the data source.
1. GCO is a completely dynamic site.  Must everything shown in the wireframes derives from the data served by the model class structures.  There is very little static content.

**Member Model Class Diagrams**

1. GCO uses the Zend framework to realize the site architecture.  It follows the Model / Controller / View design pattern for application implementation.  The Model is data source as delivered to the frontend (Controller and View).
1. The Model follows an ORM (Object Relational Mapping) design pattern in its implementation.  This consist of a model, mapper, and data source.  The data source is the database itself.  The mapper provides translation as necessary for grabbing data from the data source and pushing data back into the data source.  The model part is the abstract classes that realize data manipulation as physical objects.  The frontend (Controller and View) connect exclusively to the model.  This organization allows the database to change and the model the remain relatively consistent.