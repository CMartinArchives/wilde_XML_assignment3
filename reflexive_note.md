## Reflexive Note

This assignment marked an important shift in my understanding of TEI. In the first assignments, my main focus was learning how to encode texts correctly and produce valid TEI XML files. In this project, I had to think more deeply about schema design and how encoding rules can reflect editorial and scholarly decisions.

One of the main challenges was understanding how an ODD works as a modelling tool. I learned how modules are selected, how elements and attributes can be restricted, and how these choices affect what is allowed in the XML files. I also realised that a schema is not neutral: it forces consistency and encodes assumptions about the structure of the documents.

A key discovery was the complementarity between Relax NG and Schematron. While Relax NG is very effective for defining structure and restricting attribute values, it cannot easily express contextual rules. For my corpus of letters, I needed to ensure that each letter contained exactly one opener and one closer, and that the signature appeared only inside the closer. These constraints could only be expressed using Schematron, which helped me better understand the limits and strengths of each approach.

Throughout the project, I faced technical difficulties when generating and validating the schema, especially when small errors caused unexpected validation behaviour. Solving these problems required patience, careful reading of error messages, and testing changes step by step. Overall, this assignment helped me move from basic encoding to a more reflective and controlled approach to modelling textual data with TEI.
