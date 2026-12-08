---
layout: project
title: Gorge pedestrian bridge design
description: Class project bridge truss design
technologies:
  - 
featured: false   # change to true to always show this project on your home page
image: /assets/images/Bridge_Proj_Cover.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

For this class project I had to come up with a bridge design for a pedestrian walkway over a gorge. It had to be 12 m long and 2-3m high, and be able to hold a load of 30 kN, along with a couple of other conditions. I first made a sketch of those conditions so I could keep them in mind as I worked on the bridge truss.
![Sketch of conditions]({{ "/assets/images/Conditions.jpg" | relative_url }}){: .inline-image-r style="width: 2000px"}

Then I started making some initial sketches of different versions of a truss I could use for the bridge. I knew the bridge wasn't very long, but I also didn't want a truss with two few members, as I was afraid that it would leave the bridge weak if any of them were damaaged at any point. I also didn't want a truss with too many members as I was worried it would use up much more material than necessary and end up being far more costly than it needed to be.
![Initial Skecthes/Ideas/Considerations]({{ "/assets/images/Initial Sketches.jpg" | relative_url }}){: .inline-image-r style="width: 2000px"}

I ended up settling on a simple (warren truss I believe?) maybe up of eleven rotating triangles, with each triangle being 2m both in height and length. I drew my FBD for the truss next, but quickly recognized that I would need to write any reaction forces in terms of both the dstributed weight of the bridge, W, and the applied load that truss was experiencing. However, since I was looking at one of the two trusses that would make up the bridge, for my FBD and caclulations I split the applied load into two, namely 15kN.
![FBD]({{ "/assets/images/FBD + Drawing.jpg" | relative_url }}){: .inline-image-r style="width: 2000px"}

I recognized that due to the equilibrium equations, the horizontal reaction force at A would be zero, and due to symmetry both certical reactions at A and G would be 1/2 the combined weight of the bridge truss and applied load.

Following that I began my force analysis, redrawing my FBD to set up a Method of Joints calculation in order to identify the members that would be under the most stress and therefore would reach failure first of the different truss members.
![Method of Joints Setup]({{ "/assets/images/Member_Analysis.jpg" | relative_url }}){: .inline-image-r style="width: 2000px"}

After that I went through the process of Method of Sections to find all the individual forces and progress with my analysis.
![Method of Joints Calculation]({{ "/assets/images/Method_of_Joints.jpg" | relative_url }}){: .inline-image-r style="width: 2000px"}
![Method of Joints Results]({{ "/assets/images/Member_Forces.jpg" | relative_url }}){: .inline-image-r style="width: 1500px"}
I was able to find that members CD and DE had the greatest tensive stress aand member JK had the greatest compressive stress. With that, I knew which members I needed to test to ensure that my structure wouldn't fail.

Next up I selected my material and wide-flange beam. I went with ASTM-A992 Grade steel so that I could create a strong structure while minizing the wide-flange beam and therefore area of the members in order to hopefully find not too costly of a project. I ended deciding on W4 x 13 as my wide-flange beam because of this.
I then went on to calculate the total load my truss would be under, and ensure that the tension  and compression the members underwent would be within the scope of the material I had chosen. The stress I calculated was well under what I had calculated as my limit, which I had done by diving the allowed stress of the material by the factor of safety (2). The greatest stress I got was 7.36 MPa, which was well under 172.5 MPa and therefore would result in a safe structure.
![Material Analysis]({{ "/assets/images/Material_Analysis.jpg" | relative_url }}){: .inline-image-r style="width: 2000px"}

After ensuring that my truss could handle the applied stress, I moved on to making sure it wouldn't deflect more than 25 mm. Since my truss is very symmetrical and the supports are at the ends, I knew the greatets deflection would happen at the center of my truss at point D, so using the Unit Load Method, I calculated the bending force that the section of the bridge would undergo. It came out to 0.75 mm, which was well under what was given in my conditions and let me know that the structure was solid and safe to walk across.
![Material Analysis]({{ "/assets/images/Material_Analysis.jpg" | relative_url }}){: .inline-image-r style="width: 2000px"}

After going through this process and seeing my results, I recognize that I could have come up with a multitude of different bridge designs that would most likley end up in a less costly project. The limit on deflection is more of a concern to my bridge than the limit on stress, but I could have reduced the number of members, chosen a less strong/less costly material that also would have been sufficient to counteract the stress on the members, of made the flange even smaller in order to reduce the amount of and cost of material in the project.

The final design of my project is an 11-iscoseles triangle truss 2m in height and 12m in length. It uses ASTM-A992 Grade steel and a wide-flange beam of W4 x 13. It is admittedly a little overkill for a small pedestrian bridge, but at least everyone will be safe!




