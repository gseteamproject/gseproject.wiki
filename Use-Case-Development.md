# Use-Case Development

## Content

* Use-case diagram
* Use-case specification
* High-level modelling with sequence diagram
* Low-level modelling with class diagrams
* Conclusion
* Books

## Use-Case Diagram

Use-Case diagram shows what Primary-Actor can do with the System

![](https://github.com/gseteamproject/gseproject/wiki/img/5/0.png)

## Use-Case Specification

![](https://github.com/gseteamproject/gseproject/wiki/img/3/1.5.png)

There are lots of different Use-case Specification templates

## High-level modelling

Flow of events can be modelled in several ways. For time-centric views It’s better to use sequence diagram. For flow-centric views it’s better to use activity diagram

![](https://github.com/gseteamproject/gseproject/wiki/img/5/2.png)

## Low-level modelling (1). Block-agent

Class diagrams can be used to model structure of the application

![](https://github.com/gseteamproject/gseproject/wiki/img/5/3.png)

## Low-level modelling (2). Dummy-agent


![](https://github.com/gseteamproject/gseproject/wiki/img/5/4.png)

## Low-level modelling (3). Block-state-message

![](https://github.com/gseteamproject/gseproject/wiki/img/5/5.png)

## Conclusion

* After some low-level models we can return to high-level models and start another circle of improvement and specification
* But, keep models simple! Stop when you gained enough understanding about the modelling use-case
* It is very unlikely that someone will return to previous diagrams and make necessary changes to keep model up to code during the implementation
* It is better to focus on creating on system-in-dynamic views (sequence, activity, state diagrams) than on system-in-static views (class diagram)
* System-in-static views can be created by automatic tools in both direction (code to diagram, diagram to code)


## Books

* Software Requirements, Third Edition. - Karl Wiegers, Joy Beatty Microsoft Press, 2013, ISBN-978-0-7356-7966-5 https://www.microsoftpressstore.com/store/software-requirements-9780735679665
* UML 2 and the Unified Process: Practical Object-Oriented Analysis and Design, 2nd Edition. – Jim Arlow, Ila Neustadt, Addison-Wesley, 2005, ISBN 0-321-32127-8 (eng), ISBN-13: 978-5-93286-094-6, ISBN-10: 5-93286-094-4 http://www.mypearsonstore.com/bookstore/uml-2-and-the-unified-process-practical-object-oriented-9780321321275
