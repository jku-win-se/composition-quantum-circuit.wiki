Extension Points

Our prototype relies on the infrastructure provided by Eclipse. The following figure shows the architecture of CoQuaDe and its extension points to add quantum operations. Currently, our framework provides 5 extension points, i.e., Elementary Quantum Gate, State Preparation, Measurement, Loop Operations, and Composite Quantum Operations. Notice, that to perform the evaluation and the implementation of the code generator we added to the library the quantum operations, such as Hadamard, Pauli-X, GeneralLoop, Measurement, and Grover, among others. 

[[/images/coquade-architecture.png|Extensions points of CoQuaDe]]

The implementation of this architecture within Eclipse uses the concept of extension points defined in Eclipse. The below figure shows the definition of the quantum operation within the CoQuaDe framework. The extension points by definition accept contributions from one or several plug-ins. This means that any user may add to CoQuaDe a quantum operation through an Eclipse plug-in. The contributions should fulfill the contract defined by the extension point. In this case, contracts are Java interfaces/abstract classes that should be implemented.

[[/images/quantum-operation-extension-point-definition.png|Quantum operation extension point definition]]

We contribute with some quantum operations, in order to evaluate the usefulness of our framework. The below figure shows all the contributions implemented to perform our evaluation. It can be seen in label 1, that we can contribute to any quantum operation defined in the CoQuaDe architecture. For instance, in label 2 it can be observed the definition of the three loops introduced in this paper. Each loop should define its name and the implementation of the contract. Label 3 shows the definition of the *GeneralLoop*, its name, and the implemented class. 


[[/images/quantum-operation-extension-point.png|Contributions to CoQuaDe quantum operations]]

The below figure shows an excerpt of the implemented contract for the *GeneralLoop*. An excerpt of the loop operation contract may be seen in label 1 and the implemented general loop contract in label 2. The implementation of the contract is to give values to the attributes specified within the class *ConcreteLoopOperation* i.e., loopTargetQubits, loopControlQubits, fixedTargetQubits, fixedControlQubits and the _allows*_ parameters.

[[/images/contribution-loop-operation.png|Excerpt of the implemented contract of the *GeneralLoop* contribution]]