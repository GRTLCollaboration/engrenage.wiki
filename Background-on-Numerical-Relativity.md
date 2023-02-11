The purpose of Numerical Relativity is to solve the Einstein Equation - in practise this means we want to find the value of the metric (specifically its 10 components and their time derivatives) at every event in the spacetime of interest. The metric tells us about the curvature of the spacetime, and therefore contains information about things like gravitational wave content that we can extract from it having found its values.

In teaching BabyGRChombo I usually assume that students have followed a first undergraduate course in general relativity and have a good knowledge of vectors and tensors (although most aren't so confident in using them in pseudo-Riemannian geometries - ie, curved spacetimes). If you are new to GR I personally like the books by [[Schutz |https://www.cambridge.org/highereducation/books/a-first-course-in-general-relativity/933C1A8C84420EF1349B676F0D70A065#overview]] and [[Carroll|https://www.preposterousuniverse.com/grnotes]].

Key resources to learn the basics of numerical relativity are provided in [[Useful Resources | Useful Resources]], and if you are following this course independently I would recommend reading the introductory Baumgarte and Shapiro book that is listed there. It is a really easy to read and pedagogical introduction that comprehensively covers the key points you need to understand before starting to use the code, which are:

1. What is the 3+1D ADM decomposition of the Einstein Equations?
2. What is the physical interpretation of quantities like the lapse, shift, and intrinsic and extrinsic curvatures?
3. What equations of motion or constraints do these quantities obey?

For those following this course in person, I have attached [ADMLecture2023.pdf](https://github.com/KAClough/BabyGRChombo/files/10713513/ADMLecture2023.pdf) for reference the slides I use when I cover the 3+1 ADM decomposition and the points listed above. If all the material in these looks familiar and makes sense you are good to go to the next stage, but if it looks completely alien you probably need to go back to the [[Useful Resources | Useful Resources]] and read again about these topics.

You can test your understanding of these topics by doing these 
[NR questions](https://github.com/KAClough/BabyGRChombo/files/10713542/NR_questions.pdf) for which the solutions are
[here](https://github.com/KAClough/BabyGRChombo/files/10713543/NR_solutions.pdf).
