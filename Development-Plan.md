# Introduction
This page covers the timeline and order of features in which the portfolio should be developed. It also implements [Issue #44](https://github.com/strigiforme/portfolio/issues/44). 

# Design
The design for the portfolio was completed the [Initial Design Milestone](https://github.com/strigiforme/portfolio/milestone/1). The final design to implement can be viewed in [Issue #8](https://github.com/strigiforme/portfolio/issues/8). This design should be implemented as closely as possible, with improvements to responsive elements and animation being added later.

# Implementation
The order in which features should be implemented is listed below. Implementation in this order should allow for minimal refactoring, and smooth deployment + versioning of the portfolio. Each feature should have a separate Github issue created and will have more implementation details. Each section below has a version number that it should be implemented under. Once a section is complete, the version number should be implemented to be the parent version number.

## Gantt Chart
Here's a quick overview of the implementation described below described using a Gantt chart. As a forewarning, the projected dates are not specific and likely will be incorrect.
```mermaid
gantt
    title Portfolio Development Timeline
    dateFormat  YYYY-MM-DD
    section Development
    Version 0.2.0    :a1, 2022-09-18, 7d
    Version 0.3.0    :after a1  , 3d
    Version 0.4.0    :5d
    Version 0.5.0    :4d
    Version 0.6.0    :6d
    Version 1.0.0    :5d
```
## Version 0.2.0
### 0.1.1 Implement Grid Structure
Create a CSS grid that will contain and section off all of the important elements in the portfolio. Each 'section' (Home, about, experience, etc.) of the portfolio can be considered a grid and should not have its sub-structure implemented. 
### 0.1.2 Implement Color Switching
Using CSS variables, declare the color scheme of the website and implement a javascript function that inverts those colors from dark to light. These CSS variables should be used for all colors in the portfolio
### 0.1.3 Implement 'Home' Section
The entire home page should be implemented excluding the ThreeJS particle effect. Due to its complexity, that should be solved in a separate issue.
### 0.1.4 ThreeJS particle effect
Implement the ThreeJS particle effect that I created as a [codepen](https://codepen.io/strigiforme/pen/yLKjwya).

## Version 0.3.0
### 0.2.1 Implement About Section
This is a fairly simple section that should be easy to complete.
### 0.2.2 Get headshots taken
Have some nicer photos of myself taken and add them to the portfolio to replace the current one.

## Version 0.4.0
### 0.3.1 Implement Experience Section
Implement the experience section
### 0.3.2 Implement Experience Switching
Add functionality to view different job experiences by clicking on other jobs

## Version 0.5.0
### 0.4.1 Implement Contact Section
Implement the Contact section. Easily done
### 0.4.2 Implement Footer
Implement the footer at the bottom of the page
### 0.4.3 Implement static elements
Implement the color changing interface that is statically viewed on the website.

## Version 0.6.0
### 0.5.1 Implement Animations
Add some scroll-based animations to make the portfolio appear more lively

## Version 1.0.0
Fix all bugs in the portfolio and make all adjustments necessary. This marks the completion of the initial design. Further work may be implemented but is optional.