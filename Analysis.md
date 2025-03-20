This page contains the analysis for the ExploreLocal.

# Functional Requirements

## Actors

* Traveler - A user who travels around the world and wants to do interesting activities with local guides during their travels.
* Guide - A user who works as a local guide and wants to offer guided activities to travelers.

## User Stories

See the [list of all user stories](https://github.com/martinnec/course-introduction-to-software-engineering/issues?q=label%3A%22user%20story%22%20).

## Use Cases

See the [list of all use cases](https://github.com/martinnec/course-introduction-to-software-engineering/issues?q=label%3A%22use%20case%22).

### Searching and Booking Activities

See the [list of use cases related to searching activities](https://github.com/martinnec/course-introduction-to-software-engineering/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22subdomain%3Aactivity%20searching%22%20label%3A%22use%20case%22).

See the [list of use cases related to booking activities](https://github.com/martinnec/course-introduction-to-software-engineering/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22subdomain%3Aactivity%20bookings%22%20label%3A%22use%20case%22%20).

![image](https://raw.githubusercontent.com/martinnec/course-introduction-to-software-engineering/refs/heads/main/documentation/uml/uml-usecase-diagram-searching-and-booking-activities.svg)

_(see the [source](https://github.com/martinnec/course-introduction-to-software-engineering/blob/main/documentation/uml/uml-usecase-diagram-searching-and-booking-activities.plantuml))_

![image](https://raw.githubusercontent.com/martinnec/course-introduction-to-software-engineering/refs/heads/main/documentation/uml/uml-usecase-diagram-searching-and-booking-activities-details.svg)

_(see the [source](https://github.com/martinnec/course-introduction-to-software-engineering/blob/main/documentation/uml/uml-usecase-diagram-searching-and-booking-activities-details.plantuml))_

### Managing Bookings

See the [list of use cases related to managing bookings](https://github.com/martinnec/course-introduction-to-software-engineering/issues?q=is%3Aopen+label%3A%22subdomain%3Abooking+management%22+label%3A%22use+case%22).

![image](https://raw.githubusercontent.com/martinnec/course-introduction-to-software-engineering/refs/heads/main/documentation/uml/uml-usecase-diagram-managing-bookings.svg)

_(see the [source](https://github.com/martinnec/course-introduction-to-software-engineering/blob/main/documentation/uml/uml-usecase-diagram-managing-bookings.plantuml))_

# Domain Model

![image](https://raw.githubusercontent.com/martinnec/course-introduction-to-software-engineering/refs/heads/main/documentation/uml/uml-class-diagram.svg)

_(see the [source](https://github.com/martinnec/course-introduction-to-software-engineering/blob/main/documentation/uml/uml-class-diagram.plantuml))_

## Classes

### Person

A human being who is interested in tourism and traveling.

### Traveler

A person who visits destinations and actively participates in activities offered by local guides.

### Local Guide

A person who offers and leads activities, sharing local expertise and knowledge with travelers.

### Activity

An experience that is offered and actively guided by a local guide, involving a specific location, duration, and planned interactions for travelers.

### Location

A place that is visited by travelers and is associated with specific activities offered and guided by local guides.

### Travel Itinerary

A plan that is created by a traveler, specifying a schedule of location visits structured into consecutive time slots.

### Activity Booking

A confirmed commitment by a traveler to participate in a specific activity on a scheduled date and with a booked local guide.

### Time Slot

A scheduled period that specifies a planned arrival to and departure from a location within a travel itinerary.