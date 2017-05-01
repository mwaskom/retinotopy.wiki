- Covert attention task
   - Currently exploring out-one-out tasks:
       - All segments have coherent motion, a pair in one direction and one in the opposite direction
       - One segment has coherent motion, the others have motion at 0% coherence

- Stimulus parameters
    - Need to converge on:
        - Traversal duration
        - Step size
        - Bar width
        - Dot size
        - Dot density

- Fixation feedback
    - Currently using an auditory stimulus for training -- do we want visual feedback too?
    - Also this should be parameterized so we don't have clicks if we don't want them

- Blank periods?
    - Jon's experience: randomly interspersed blanks were troublesome because the signal in most frontal (+ parietal) voxels was dominated by general task effects and not the spatial position of the bar.
    - But variance explained plummeted when there were no blanks and the pRF fits were poor
    - Current solution is to have blanks at the beginning and end
    - Other options:
        - Have subject perform demanding task with minimal visual input during "blanks" to control attentional state
        - Jointly model task-general and spatial attention

- Dot construction
    - Keep black background and white dots, or raise background luminance and use contrasting dots?

- Modeling issues
    - Can we improve modeling in frontoparietal cortex using knowledge of resting-state topology?