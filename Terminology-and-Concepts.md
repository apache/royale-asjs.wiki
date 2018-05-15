In Royale, we distinguish between "Application Developers" and "Framework Developers".  Folks contributing to the Royale Framework are "Framework Developers" and have different things to understand and consider.  Folks writing applications with Royale who are familiar with Flex should be able to think of the framework components like Flex components.  All (or most) of the platform abstractions are encapsulated in the framework components.

This document is intended to define the terminology and concepts that Framework Developers should have in their heads when contributing to the framework.

## Terminology

### Component

A Component is a class that performs some task.  Components are assembled in some fashion to perform a larger task.  The word "component" is overused and when discussing framework development, it is helpful to determine what kind of component is being discussed since different components have different considerations.

### Component Kinds

If you examine the various source files, you should find that they are divided into:

* **Interfaces** An Interface defines the contract (the set of APIs) that other component code can expect from a class implementing that interface.  A "Marker Interface" is an interface without any properties or methods.  It is used to strictly test for a certain category of classes.
* **Base Classes** A BaseClass is sort of like an Abstract Class in Java.  It is rarely instantiated.  Base Classes often implement one or more interfaces with code intended to be shared/reused by subclasses.
* **Beads** A bead is some functionality designed to be plugged-in or "composed" by adding to a Strand.
* **Utility Functions and Classes**  These are bundles of functionality designed to be reused by other source files that don't need the overhead of a Strand and/or do not make sense in a class hierarchy
* **Top-Level Components** A Top-Level Component (TLC) is a strand with a useful set of default beads.

Beads, Base Classes and TLCs and even Utility Functions and Classes are all Components.  They all consist of code that can be combined to create a higher-level component.

### Component Set

A component set is a set of TLCs and any source files needed to implement the TLC's that are not composited or inherited from other component sets.  Component sets are typically distributed as SWCs.

### Strand

A Strand is an array of beads.  An individual bead can also provide a strand and thus have its own beads.


## Concepts

Primary Goals:

First and foremost, we want to keep an eye on these primary goals when making framework decisions.

1) Code Size and Performance.  These two often have trade-offs against each other.  For example, inline code is faster, but means more code.


Execution Goals:

How do we achieve small code size and good performance?  By executing with the following in mind:

1) Pay-as-you-go (PAYG)  
1) Re-use as much code as possible.  
2) Choose Composition over inheritance in most cases
3) Use Inheritance and utility functions in other cases

Organization Goals:

We want to support multiple component sets.  Users may mix-and-match top-level components, but that should be rare.
Beads should be organized into SWCs with other beads they have something in common with.  So MaterialDesignLite, CreateJS, Basic, Jewel, Express all will contain beads specific to what they do.  Basic does simple implementations.  Express rolls up Basic beads into aggregates.

Other Goals:
Backward compatibility will become more important after 1.0 but don't do too many name changes without getting agreement first.
