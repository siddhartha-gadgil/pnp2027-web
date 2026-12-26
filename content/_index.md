This course is an introduction to *interactive theorem proving* using the proof assistant [Lean](https://lean-lang.org/). Interactive theorem proving can be used to formalize mathematics and to verify the correctness of programs. We will discuss both aspects in this course.

Formalizing mathematics in Lean involves stating and proving mathematical results, with Lean checking the correctness of the proofs as well as assisting in completion of the proofs. This not only guarantees the correctness of the results but also facilitates large-scale collaboration and the use of computer algebra systems, as trust is much less of an issue than in pen-and-paper mathematics. Formalizing a results also forces one to be precise about definitions and assumptions, which can lead to a deeper understanding of the mathematics.

Lean can also be viewed as a programming language. From this viewpoint it is pleasant and fast -- indeed fast enough that Lean is mostly written in Lean. It has a type system that is rich enough to formalize all of mathematics, allowing functions to be defined in such a way that the compiler can check that they are correct by construction. This is a powerful tool for writing correct programs, and for verifying that they are correct. Indeed, this course can also be viewed as an introduction to functional programming in Lean.

In this era of powerful AI, formalization has become central to verifying correctness of AI in many domains. Most notably, major advances in mathematics have been formalized in Lean. All this makes learning Lean more valuable. On the other hand formalization can be done by AI -- so called _Autoformalization_, and _vibe coding_ suffices for writing Lean programs. The value of learning Lean today is more in fundamental understanding of what use of Lean means, how to use Lean, how to extend Lean to other domains and other such questions. But a good understanding of Lean is very useful in addressing these higher level questions. Use of AI in the course is welcomed, but should be done judiciously to maximize learning. More detailed guidelines are in the separate sections.

##### Prerequisites

The only prerequisites for this course are:

* Knowing what a mathematical proof is. For instance, having taken UM 101 or any course in the mathematics department.
* Knowing very basic programming in some programming language: `if` statements, `for` loops, and functions.

In particular, no knowledge of Lean of formal logic is required.