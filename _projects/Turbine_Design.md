---                                
layout: project                    
title: Turbine Design Project   
description: Wind Turbine Design Project 
technologies: [Autodesk Fusion, MATLAB, ANSYS Fluent, Python]    
image: /assets/images/p_contour1.png
---                                


**Project overview:** For MAE 4272, Cornell's fluids and heat transfer lab, my team of four designed and tested a small three-blade wind turbine. The goal was to extract as much power as possible while running at a single rotation rate in variable winds according to a predetermined distribution (averaging about 4.6m/s). Each blade could be no longer than 6 inches and had to mount on a standard 1-inch-radius hub. We also had to keep the operating speed under 2000 rpm, and we set our own targets of at least 1 W of power, a tip speed ratio near 6, and a safety factor of at least 3.

**Design process:** We chose a NACA 4412 airfoil for its lift-to-drag ratio and designed around the mean wind speed and an initial rotation rate of 1500 rpm. CFD simulations from an earlier lab showed that much of the lift came from near the blade tip, so we used a gentler taper than the lab's reference blade, going from a 2-inch chord at the root to 1 inch at the tip (Figure 1). The same CFD showed flow separation at aggressive angles of attack, which led us to a slightly conservative 8°. A Python script turned these choices into chord and pitch values at 20 stations along the blade, making it easy to iterate. We then ran the geometry through a MATLAB blade element model to estimate rotation rate, power, and bending stress before testing. Below is a picture of our final design after multiple iterations. Figure 2 shows the pressure distribution over our blade from an ANSYS Fluent simulation.

<div style="clear: both; display: flex; flex-wrap: wrap; justify-content: center; gap: 20px; margin: 25px 0;">
  <figure style="flex: 1 1 220px; max-width: 280px; margin: 0;">
    <img src="{{ '/assets/images/Blade_CAD.PNG' | relative_url }}" alt="CAD model of the final turbine blade" style="width: 100%; aspect-ratio: 4 / 5; object-fit: cover; background: #fff; border-radius: 8px;">
    <figcaption style="font-size: 0.9em; text-align: center; margin-top: 8px;"><strong>Figure 1.</strong> CAD model of our final blade, tapering from a 2-inch root chord to a 1-inch tip chord.</figcaption>
  </figure>
  <figure style="flex: 1 1 220px; max-width: 280px; margin: 0;">
    <img src="{{ '/assets/images/p_contour1.png' | relative_url }}" alt="Pressure contour on the surface of our turbine blade" style="width: 100%; aspect-ratio: 4 / 5; object-fit: cover; background: #fff; border-radius: 8px;">
    <figcaption style="font-size: 0.9em; text-align: center; margin-top: 8px;"><strong>Figure 2.</strong> Pressure contour from the ANSYS Fluent simulation of our blade.</figcaption>
  </figure>
</div>

**Testing summary:** In the wind tunnel, we started with a free-spin test, then increased the load from a torque brake in small steps at wind speeds of 4, 4.6, and 5 m/s. We used the measured torque and rpm to plot power curves (Figure 3) and calculate tip speed ratio. At 4.6 m/s, the turbine peaked at 2.04 W and 1401 rpm, a tip speed ratio of 5.67, with no significant vibration or damage. That was 52% above our 1.34 W prediction. We attribute the gap mainly to stall delay, a rotational effect our 2D airfoil data didn't capture, and partly to reading the model's peak-torque point as its peak-power point. The 5 m/s test ended early when the turbine exceeded the brake's 2 W limit, so we would treat that limit as a design constraint next time.

<figure style="clear: both; margin: 25px 0;">
  <img src="{{ '/assets/images/Power_Curves.png' | relative_url }}" alt="Power versus rotation rate at wind speeds of 4, 4.6, and 5 m/s" style="width: 100%; border-radius: 8px;">
  <figcaption style="font-size: 0.9em; text-align: center; margin-top: 8px;"><strong>Figure 3.</strong> Measured power versus rotation rate at wind speeds of 4, 4.6, and 5 m/s. The 5 m/s test ended before reaching peak power.</figcaption>
</figure>

**My contribution:** I wrote the executive summary and the context, objectives, and design constraints sections of our final report. This meant defining the problem, laying out the targets and limits we judged the design against, documenting our main modeling assumptions, and summarizing the design, test results, and takeaways. My involvement was not just limited to this, however, as I also assisted my groupmates with their sections when help was needed.
