Code-Generation

At this moment our framework generate Qiskit Python code. The below figure presents the main idea of a template-based code genration. We implemented a set of templates that combines Qiskit code with dynamic parts that will be fullfilled by querying an specific CoQuaDe circuit. Therefore, our engine will query the CoQuaDe circuit model to produced specific Qiskit code. As a result, we will automatically get the Qiskit code ready to execute.

[[/images/code-generation-example.png|CoQuaDe Qiskit Code Generation Example]]