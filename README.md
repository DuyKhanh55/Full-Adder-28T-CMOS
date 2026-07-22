28T CMOS Full Adder — Full-Custom Schematic & Layout
A standard 28-transistor (28T) static CMOS Full Adder, designed at the transistor level from schematic through physical layout, with post-layout parasitic extraction and simulation.
Overview
Cell	          1-bit Full Adder (Sum, Carry-out)
Style	          Static CMOS, 28-transistor implementation
Design level	  Full-custom (transistor-level schematic + hand layout)
Tools	          synopsys (schematic, layout, DRC/LVS), [PDK 90nm]

Design Flow
Schematic design — transistor-level 28T Full Adder topology, sized for balanced pull-up/pull-down drive strength.
Physical layout — manual (full-custom) layout and routing, following standard layout practices (well taps, guard rings, matched transistor orientation).
Physical verification — DRC (Design Rule Check) and LVS (Layout Versus Schematic), both achieving a 100% clean result.
Post-layout verification — RC parasitic extraction from the routed layout, followed by post-layout transient simulation to characterize propagation delay and dynamic power consumption under extracted parasitics (closer to silicon behavior than schematic-only simulation).

Results
Metric	                              Value
DRC	                                  100% clean
LVS	                                  100% clean (schematic-layout match)
Propagation delay (post-layout)	      [X] ps
Dynamic power consumption	            [X] µW @ [supply voltage]V, [frequency]

Repository Structure
schematic/     -- Synopsys schematic views / exported schematic
layout/         -- Synopsys layout view, GDS/OASIS export
drc_lvs/        -- DRC and LVS run reports
sim/            -- Post-layout extracted-view transient simulation results
results
