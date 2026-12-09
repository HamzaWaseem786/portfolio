---
layout: project
title: Pedestrian Bridge Truss Design
description: Design and verification of a lightweight planar truss for a pedestrian bridge.
technologies:
  - Statics
  - Truss Analysis
  - Structural Design
featured: false
image: /assets/images/Initial%20Sketch%20%2B%20Dimensioned%20Drawing1.jpeg
imagealt: Initial sketch and dimensioned drawing
---

# Pedestrian Bridge Truss Design

## Design goal
A lightweight bridge truss, designed and checked from first sketch to final mass.

## 1. Concept and geometry
<figure><img src="{{ '/assets/images/Executive%20Summary.png' | relative_url }}" alt="Project goals and executive summary"><figcaption>Design objectives.</figcaption></figure>

<figure><img src="{{ '/assets/images/Initial%20Sketch%20%2B%20Dimensioned%20Drawing1.jpeg' | relative_url }}" alt="Initial truss sketch and dimensioned drawing"><figcaption>Initial concept and dimensions.</figcaption></figure>

<figure><img src="{{ '/assets/images/Dimensioned%20Drawings%20Part%202.jpeg' | relative_url }}" alt="Refined dimensions, tube section, and material properties"><figcaption>Refined geometry and 7075-T6 aluminum properties.</figcaption></figure>

## 2. Loads and member forces
<figure><img src="{{ '/assets/images/FreeBodyDiagrams1.jpeg' | relative_url }}" alt="Free-body diagrams for the bridge truss"><figcaption>Structure and joint free-body diagrams.</figcaption></figure>

<figure><img src="{{ '/assets/images/Final%20Free%20Body%20Diagram%20and%20Member%20Forces.jpeg' | relative_url }}" alt="Final free-body diagram and calculated member forces"><figcaption>Final loading and member-force analysis.</figcaption></figure>

## 3. Strength and deflection checks
<figure><img src="{{ '/assets/images/Stress%20analysis1.jpeg' | relative_url }}" alt="Yielding, buckling, and deflection analysis"><figcaption>Yielding, buckling, and displacement checks.</figcaption></figure>

<figure><img src="{{ '/assets/images/Stress%20Analysis2.jpeg' | relative_url }}" alt="Virtual-work deflection calculation"><figcaption>Predicted joint deflection: 2.54 mm (limit: 25 mm).</figcaption></figure>

## Testing
[MATLAB truss analysis (PDF)]({{ '/assets/images/StaticsTrusses.pdf' | relative_url }})

PDF formatting is imperfect; pasting the code into the MATLAB browser version works well.

## 4. Weight and final design
<figure><img src="{{ '/assets/images/Weight%20Calcs.jpeg' | relative_url }}" alt="Member-weight calculations and load distribution"><figcaption>Member weights included in the joint loads.</figcaption></figure>

<figure><img src="{{ '/assets/images/Final%20Mass%20and%20Final%20Drawing.jpeg' | relative_url }}" alt="Final bridge drawing and mass calculation"><figcaption>Final calculated mass: 185.92 kg.</figcaption></figure>

## AI disclosure
AI was used to help organize and edit this portfolio page. The calculations and engineering work shown are mine. The prompt I used was "How can I add the images I've uploaded to github to this statics page". It originally returned a question asking about the filepath for an image as an example and then I used the command it provided after to the place my work images straight into this file. 
