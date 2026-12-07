# Does Structural Conditioning Help Voxel Diffusion?

### A Controlled Study with Calibrated Geometric Evaluation

**Chinmoy Majumder**  
chinmoymajumder269@gmail.com

## Abstract

Generative models of three dimensional structures are judged almost entirely by how they look, yet a building that renders convincingly can still be far too solid, hollow in the wrong places or scattered with loose blocks, and none of that shows in a picture. I take one of the most common designs in 3D generation, in which a model first sketches a coarse outline of a structure and then fills in the detail, and ask on a corpus of human built Minecraft houses whether that outline actually helps, judging every result against what people build rather than against another model.

As trained, it does not: across four independent runs the two stage model produces houses more than four times as dense as real ones. When the same detail model is handed outlines taken from real houses instead of its own, the excess largely disappears, which places the fault in the learned outline and not in the idea of conditioning on one. The cause turns out to be ordinary. A loss weighting that helped the detailed stage learn where solid blocks belong was carried over to the outline stage, where it quietly inflated the model’s belief that any given cell is solid, and a single subtraction at sampling time, with no retraining, brings the outlines back to realistic scale. The same bias reached the detailed stage as well, but there the search over sampling temperatures happened to absorb it, and at the coarse stage it could not, which is how one shared setting came to fail in one place and pass unnoticed in the other.

Two of my own measures turned out to be tracking size rather than quality, and once they are corrected, density is the one failure left standing. The broader lesson is that every stage of a cascaded generator has to be checked against its own target, because tuning the sampler can hide a miscalibrated stage without ever repairing it.

<img width="2196" height="759" alt="closest_training_s1_two_stage_128" src="https://github.com/user-attachments/assets/9e93825a-8380-4f6c-b175-02c0e9c7d124" />

