# Thoughts on connections

- If we have a program that conditions on (input, program, output) pair, then an objective is to produce a program that can allows us to reduce our computational uncertainty, and generating this program becomes a meta learning problem
- We want to be able to do this iteratively by allowing new programs to take advantage of outputs of old programs, so there is this compositionality that we have to accomplish. This is essentially the function pointer formalism
    - Instead of (input, program output) pair we have (argument, pointer, output) pair. It’s like an oracle machine that is decomposed into little pieces
    - We can justify this decomposition on time complexity grounds. We only call the functions that are necessary
- Meta-learning is real because the seed program that grows into the right thing can be much smaller. And also the program that approximates longer computation can be much smaller