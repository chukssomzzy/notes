Modeling is a process of abstraction of a real system. 

A model portrays a conceptual framework to describe a system and can be viewed as an abstraction (essence) of an actual system or a physical replica of a system or a situation. 

The development of a mathematical model depends on the system boundary, system component, and their interactions. 

> If assumptions are more then the model will be simpler, but the accuracy of response would be less. If fewer assumptions, the model will be complex and the accuracy will be better.

During model development two things are optimized: 
1. Simplicity of the model. 
2. Accuracy of the model or faithfulness of model. 
Mathematical model is a mathematical description of properties and interactions in the system.

Mathematical modelling problems are often classified into white-box or black-box models, according to how much prior information is available. 

### White Box And Black Box Model
White Box Model is a system where all necessary information is available while a black box model is a system where there is no prior information available. 
Practically all systems falls in-between the line of a black box and a white box models.
In black-box model one tries to estimate both the functional relationships between variables and the numerical parameters in those functions. 
An often used approach for black-box model are artificial Neural Networks (ANNs), which only requires the input and output dataset. ANNs are used to model complex systems if the input and output information are quantitative form, otherwise qualitative or fuzzy form then fuzzy models are used.

## Need of system Modeling 
>Models are used to mimic the behaviour of systems under different operating conditions. This can also be done with the help of experimentation on the system which maybe inappropriate or impossible.

1. _Too expensive_: Experimenting with a real system is expensive example the physical experiment with a complex system such as satellite.
2. _Risky_: In some system there is a risk of damaging the system or a risk of life. For example training a person to operate a nuclear power plant in a dangerous situation. 

Situation Where Modeling is required: 
1. _Abstract specification of the essential features of a system_: when a system does not already exist and the designer wants to design a new system like a missile or an airplane. The model will help in knowing how the system would behaviour for different environmental conditions and inputs. 
2. _Modeling forces us to think clearly before making a physical model_ 
3. _To guide the thought process_
4. It is a tool that improves the understanding about a system, allows us to demonstrate and interact with what we design, and not just describe it. 
5. Models would help in changing the system structure to improve performance. 
6. It help us find many alternatives solution for the improvements of the systems performance. 

### Modeling Methods for Complex Systems 
It is possible to model a fighter jet with every mechanical part mechanical part of the fighter jet embedded in the model, but then the computational requirements of such a model hinders them unusable. So it therefore usually appropriate to make some approximation to reduce the model to a sensible size.
![[IMG-20240402-WA0009.jpg]]

1. Less complex systems--Mathematical modeling technique 
2. Medium complex systems--ANN modeling technique 
3. Highly complex systems--Fuzzy systems Modeling technique 

### Classification of Models 
Models have been widely accepted as a means for studying complex phenomenal for experimental investigations at a lower cost and in less time, than trying changes in actual systems.
Physical models are physical replica of a system but often in a reduced scale.
![[IMG-20240402-WA0010.jpg]]

An abstract model is one in which symbols, rather than physical devices, constitute the model. The abstract model is more common but less recognized. The symbolism used can be a written language or a thought process.

### Characteristics Of Models 


| Model                                    | Descriptive Capability | Ambiguity      | Manipulation Capability | Implementation Capability | Primary Function                               |
| ---------------------------------------- | ---------------------- | -------------- | ----------------------- | ------------------------- | ---------------------------------------------- |
| English text                             | Good                   | Very Ambiguous | None                    | Limited                   | Descriptive explanation and direction          |
| Drawing and block diagrams               | Good                   | Not ambigous   | None                    | Good                      | Design, assembly and construction              |
| Logical flow charts and decisions tables | Fair                   | Not ambigous   | None                    | Good                      | Computer Programming                           |
| Curves, tables monographs                | Fair                   | Not ambigous   | Good                    | None                      | Express simple relations between few variables |
| Mathematical                             | Poor                   | Not ambigous   | Excellent               | Good                      | Problem solutions and optimization             |

## Modeling 
Modeling is the art/process of developing a system model. 
An aircraft can be modelled as: 
1. A particle 
2. A system of rigid bodies 
3. A particle of deformable bodies 
The choice depends on the viewpoint of analyst as follows: 
1. If the analyst is interested in the trajectory of flight to find the fuel consumption, then the particle model of aircraft is good, simple, and sufficient.
2. When the analyst is interested in flight stability, i.e aircraft behaviour for small disturbance, then the aircraft is considered as a rigid body system. 
3. when performance flutter analysis, i.e., determining the so-called critical speed of flutter, the deformable body system is a good model.
![[IMG-20240402-WA0011.jpg]]

The very first step in modeling is to identify a system, that is collection of components and their interactions. System boundary affects the system model.
During system model there is a trade off between simplicity, accuracy and computational time. 

### Fundamental Axiom (Modeling Hypothesis)
Mathematical model of a component characterizes it's behaviour as an independent entity of a system and how it interconnect with other components to form a system. 
> It implies that various components can be removed either literally or conceptually from other components and can be  studied in isolation to establish a model of it's characteristics.

### Model Evaluation 
**Question:**
1. Does the model describe the properties of the system between the system between the measured data well (interpolation)? 
2. Does the model describe events outside the measured data well (extrapolation)? 
A common approach to answer the question above is to split the measure data into two training and verification data. The training data is used to train the model, that is to estimate model parameters. The verification data is used to evaluate model performance. Assuming that the training data and verification data are not the same, we can assume that if the model describes the verification data well it would describe the real system well.

### Description Of Two Terminal Components
Passive elements the direction change does not cause changes in the direction terminal equation, but in active element terminal equation are changed with direction. 

#### Dissipater Type Components 
These are components in which power loss takes place and the terminal equation may be written in algebraic form, across variable on one side and through variable on the other side. 

$$
Across-variable = Impedance * Through-variable 
$$
Impedance form$$
x(t) = ay(t)
$$
Admittance form $$y(t) = 1/ax(t)$$

### Delay Type Element 
$$
x(t) = b dy(t)/dt
$$

The energy or average power for infinite time is zero for delay type therefore this components are called non dissipative type components.

### Accumulator Type Components 
The terminal equation for accumulator or storage type components may be written as 
$$ 
x(t)=\frac{1}{c}\int Y(x)
$$
$$
y(t)=C\frac{dx(t)}{d~t}
$$
Similar to delay type element the power or energy over an infinite time is zero.

### State 
State are set of variables and state equations to model dynamic systems.

### Translational Mechanical Systems 
The basic building block of translational mechanical systems are mass, spring and dashpot. 

$$ 
E = \frac{1}{2}ky^2 
$$
Where: 
	E = Energy stored in a spring 
	k = stiffness constant 
	
==Springs in parallel==: 
$$ 
K_eq = k_1 + k_2 + ... + kn 
$$
==Springs in series==:
$$\frac{1}{k_eq} = \frac{1}{k_1} 
+ \frac{1}{k_2} + ... + \frac{1}{k_n}$$
#### Dashpot 
A dashpot element is a form of damping or dessipator type element and can be considered to be represented by a piston moving in a viscous medium in a cylinder.

$$ F = b \frac{dy}{dt}$$
 
#### Mass 
$$ 
F = m \frac{d^2y}{dt^2}
$$
The energy stored in a mass when it is in motion is it kinetic energy is given by: 
$$E = \frac{1}{2}mv^2 $$
 
 > The energy is released  ones the mass comes to rest

