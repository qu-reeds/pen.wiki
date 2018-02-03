([via](https://www.maths.cam.ac.uk/undergrad/course/coursesIA.pdf))

- Either choose _Pure and Applied Mathematics_ or _Mathematics with Physics_ as options within Part IA
  - Tripos consists of IA, IB, and II, taken in successive years, part III taken by students who do well

- TODO:
  - add readings from [schedules](http://www.maths.cam.ac.uk/undergrad/course/schedules.pdf)
  - add [Part II course guide](https://www.maths.cam.ac.uk/undergrad/course/coursesII.pdf)

# Contents

- [Part IA](#part-ia)
  - [Vectors and Matrices](#vectors-and-matrices)
  - [Analysis I](#analysis-i)
  - [Differential Equations](#differential-equations)
  - [Probability](#probability)
  - [Groups](#groups)
  - [Vector calculus](#vector-calculus)
  - [Numbers and Sets](#numbers-and-sets)
  - [Dynamics and Relativity](#dynamics-and-relativity)
- Part IB
  - [Linear Algebra](#linear-algebra)
  - [Groups, Rings, and Modules](#groups-rings-and-modules)
  - [Analysis II](#analysis-ii)
  - [Metric and Topological Spaces](#metric-and-topological-spaces)
  - [Geometry](#geometry)
  - [Complex Analysis](#complex-analysis)
  - [Complex Methods](#complex-methods)
  - [Methods](#methods)
  - [Variational Principles](#variational-principles)
  - [Quantum Mechanics](#quantum-mechanics)
  - [Electromagnetism](#electromagnetism)
  - [Fluid Dynamics](#fluid-dynamics)
  - [Numerical Analysis](#numerical-analysis)
  - [Statistics](#statistics)
  - [Markov Chains](#markov-chains)
  - [Optimisation](#optimisation)

# Part IA

- Part IA consists of:
  - ## Vectors and Matrices
    - revision of complex numbers
    - de Moivre's theorem
    - generalisation of the idea of a vector to higher (possibly complex) dimensions
    - suffix notation is introduced and used for vector algebra
    - application of vector methods to geometry
    - algebraic manipulation of matrices
    - applications to solution of simultaneous equations
    - geometrical applications
    - eigenvectors and eigenvalues

    by the end of which students should be able to:
     - manipulate complex numbers and be able to solve geometrical problems using complex numbers
     - be able to manipulate vectors in R^3 (using suffix notation and summation convention where appropriate), and to solve geometrical problems using vectors
     - be able to manipulate matrices and determinants, and understand their relation to linear maps and systems of linear equations
     - be able to calculate eigenvectors and eigenvalues and understand their relation with diagonalisation of matrices and canonical forms

  - ## Analysis I

    - rigorous investigation of calculus
    - 'what does it mean to say that a sequence or a function tends to a limit?'
    - 'what is the exact definition of a derivative or an integral?'
    - 'which functions can be differentiated and which can be integrated?'
    - 'what conditions are needed for a Taylor series to be valid?'
    - differentiation and integration of functions of more than one variable [in later courses]
    - the 'ϵ-δ' method of characterising the properties of functions

    by the end of which students should be able to:
     - apply the basic techniques of rigorous analysis and be familiar with examples of 'good
behaviour' and 'bad behaviour' in basic analysis
     - know the definition of a limit and be able to establish the convergence/divergence of simple **R** and **C** sequences and series
     - understand the completeness of the real line
     - derive the basic properties of continuous **R**-valued functions
     - establish the rules for differentiation, and prove and apply the mean value theorem
     - be acquainted with complex power series and determine the radius of convergence in simple cases
     - know the definition of the Riemann integral
     - test simple functions for integrability
     - establish the rules for integration

  - ## Differential Equations
    - representing real (physical or biological situations) by means of differential equations
    - differential equations which are linear and have constant coefficients
      - ∴ can be solved exactly, giving solutions of exponential/trigonometric functions
      - e.g. equations governing radioactive decay, Maxwell's equations for EM, Schrödinger equation in QM
    - representing solutions which cannot be obtained explicitly by means of phase-plane diagrams
    - determining whether a solution describing some important situation is typical, or whether a small change in conditions will lead to a very different solution (unstable solution)
      - determined by linearising the original equation to obtain an equation with constant coefficients
      - particularly unstable solutions are called chaotic
    - introduction to partial differentiation
      - applied to determining the stationary points of e.g. a function that gives height above sea-level and classifying maxima (mountain peaks) and minima (valley bottoms) and saddle points (cols or passes)

    by the end of which students should be able to:
     - understand the theory of/solve [simple cases of] linear differential or difference equations
     - calculate partial derivatives and use the chain rule
     - find and classify stationary points of functions of > 1 variable
     - investigate the stability of solutions of differential or difference equations

  - ## Probability
    - basic ideas of probability
    - axiomatic approach
    - links to other courses: Vectors and Matrices; elementary combinatorics of Numbers and Sets; calculus of Vector Calculus and Analysis
    - basic concepts: conditional probability, Bayes' formula, binomial and Poisson distributions, expectation
    - random walks - e.g. to represent the motion of a molecule of gas or fluctuations of a share price
    - branching processes - e.g. modelling chain reactions and epidemics
    - geometric probability
    - simulation
    - sampling
    - the central limit theorem
    - treatment of discrete and continuous random variables lays foundation for later study of statistical inference

    by the end of which students should be able to:
     - understand basic concepts of probability theory, including independence, conditional probability, Bayes' formula, expectation, variance, and generating functions
     - know the properties of commonly used distribution functions for discrete and continuous random variables
     - understand and apply the central limit theorem
     - apply the above theory to 'real world' problems, including random walks and branching processes

  - ## Groups
    - groups are one of the simplest forms of abstract algebraic systems, roughly a set of objects amd a rule for multiplying them together
    - groups arise all over mathematics, particularly where there is symmetry
    - introduction to groups and their properties
    - emphasis on both general theory and a range of examples
      - e.g. groups of symmetries and groups of linear transformations

    by the end of which students should be able to:
     - know elementary properties of abstract groups, including the theory of mappings between groups
     - understand the group-theoretic perspective of symmetries in geometry

  - ## Vector calculus
    - functions of > 1 variable
    - 'applied' course, meaning expected to apply the techniques but not necessarily prove rigorously that they work (will do in future analysis courses)
    - idea of integration is extended from ℝ to ℝ² and ℝ³ (with obvious extension to higher dimensions)
      - integrals along the x-axis are replaced by integrals over curves, surfaces, and volumes
    - idea of differentiation is extended to vectors (div, grad, and curl), a basic tool in many areas of theoretical physics (e.g. EM and fluid dynamics)
    - introduction to two important theorems: divergence theorem and Stokes's theorem
      - in both cases, an integral over a region (in ℝ³ and ℝ², respectively) is converted to an integral over the boundary of the region
    - previous ideas applied to Laplace's equation `∇²φ = 0` and the related Poisson's equation (important in mathematics and physics)
    - notion of a vector is generalised to that of a tensor

    by the end of which students should be able to:
     - manipulate, and solve problems using, vector operators
     - calculate line, surface, and volume integrals in ℝ³, using Stokes's theorem and the divergence theorem where appropriate
     - solve Laplace's equation in simple cases, and prove standard uniqueness theorems for Laplace's and related equations
     - understand the notion of a tensor and the general properties of tensors in simple cases

  - ## Numbers and Sets
    - not so much teaching new parts of maths as explaining how the language of mathematical arguments is used
    - use simple maths to develop an understanding of how results are established
    - proofs of propositions, beginning from clearly stated and plausible assumptions (axioms), then developing more complex theory from them
    - example sheets and supervisions key in constructing valid arguments and critically examining those presented
      - skills form the basis of later courses, particularly Pure Mathematics
    - use set theory to express in a convenient and precise shorthand the relationships between objects
    - proofs, algorithms, and counter-examples
    - initially study ℕ (1,2,3,...) and especially mathematical induction
    - expand to consider integers and arithmetic leading to codes like RSA (used on the internet)
    - finally move to ℚ, ℝ, and ℂ numbers wherein to lay logical foundations for analysis
      - (analysis = name given to study of, e.g., precise meaning of differentiation and integration and the sorts of functions to which these processes can be applied)

    by the end of which students should be able to:
     - understand need for rigorous proof in mathematics
     - apply various different methods, including proof by induction and contradiction, to propositions in set theory and the theory of numbers
     - know the basic properties of ℕ, ℚ, and ℝ
     - understand elementary counting arguments and the properties of the binomial coefficients
     - know elementary number theory and apply this knowledge to solution of simple problems in modular arithmetic
     - understand the concept of countability and identify typical countable and uncountable sets

  - ## Dynamics and Relativity
    - _[Mathematics with Physics specialisation]_
    - N.B.: assumes knowledge from A-level mechanics modules, in particular from the first 3 modules
    - first look at theoretical physics: important not just for material it contains, also because it serves as a model for the mathematical treatment of all later courses in theoretical physics
    - first 17 lectures on classical dynamics
      - basis of the treatment is the set of laws due to Newton that govern the motion of a particle under the action of forces, and which can be extended to solid bodies
        - relies heavily on vector methods
      - one of the major topics is motion in a gravitational field
        - an important application of techniques from this course and the DEs course
        - also of historical interest (Newton developed calculus in order to understand motions of the planets)
    - last 7 lectures of the course develop framework in which the theory of special relativity can be discussed
      - amalgamation of space and time into Minkowski space-time
      - tackle simple problems using the kinematics and dynamics of particles

    by the end of which students should be able to:
     - appreciate the axiomatic nature of, and understand the basic concepts of, Newtonian mechanics
     - apply the theory of Newtonian mechanics to simple problems including the motion of particles, systems of particles and rigid bodies, collisions of particles and rotating frames
     - calculate orbits under a central force and investigate their stability
     - tackle problems in rotating frames
     - solve relativistic problems involving space-time kinematics and simple dynamics

# Part IB

- Part IB consists of:
  - ## Linear Algebra
    - vector spaces (introduced in Part IA: Vectors and Matrices) investigated from an abstract axiomatic point of view
      - introduction to abstract algebra in an already familiar context
      - foundation for the study of infinite-dimensional vector spaces, required for advanced courses in analysis and physics
    - application to function spaces and differential and difference operators
    - a striking result is the Cayley-Hamilton theorem which says (roughly) that any square matrix satisfies the same equation as its eigenvalues (the characteristic equation)
    - the spaces studied in the first parts of the course have nothing corresponding to length or angle
      - these are introduced by defining an inner product (i.e. a 'dot' product) on the vector space
      - this is generalised to the notion of a bilinear form ('lengths' do not have to be positive) and even further
      - direct applications to QM and statistics
    - the last part of the course covers the theory of bilinear and Hermitian forms, and inner products on vector spaces (e.g. the quadratic form)
    - the discussion of orthogonality of eigenvectors and properties of eigenvalues of Hermitian matrices has consequences in many areas of maths and physics, including QM
    - readings:
      - _Finite-dimensional Vector Spaces_ by Halmos (1974)
      - _Algebra_ by Birkhoff and MacLane (1979)
      - _Linear Algebra_ by Strang (1980)

    by the end of which students should be able to:
      - understand the concepts of, and prove results in the theory of, real and complex vector spaces
      - understand the concepts of, and prove results in the theory of, linear maps between and endomorphisms of real and complex vector spaces
        - including the role of eigenvectors and eigenvalues and Jordan canonical form
      - understand, prove, and apply, the Cayley-Hamilton theorem
      - understand, and prove results in the theory of, dual vector spaces
      - understand bilinear forms and their connection with the dual space, and derive their basic properties
      - know the theory of canonical forms for symmetric, alternating and Hermitian forms, and find them in simple cases
      - understand the theory of Hermitian endomorphisms of a complex inner product space, know and apply the Gram-Schmidt orthogonalisation process

  - ## Groups, Rings, and Modules
    - developing three concepts which are fundamental in abstract algebra
    - a group (introduced in Part IA: Groups), found in much of pure and applied mathematics
      - basic concepts of group theory are built upon, resulting in beautiful theorems that reveal much about the structure of finite groups
    - whereas a group has only one operation, a ring is a set that is equipped with two: that of addition and multiplication (e.g. the integers)
      - this idea is developed in a way that mirrors the approach to groups
      - considers examples such as fields and the important case of a ring of polynomials in one, and in many, variables
    - a module can be described as the immediate generalisation of a vector space where the scalars form a ring rather than a field
        - the advantage of this approach is that it allows proof of general results which can then be used to unify theorems in specific cases
          - shown at the end of this course where applications to Jordan Normal Form are given, along with a proof of the classification of finitely generated abelian groups
    - readings:
      - for a very readable introduction to groups: _A course in group theory_ by Humphreys
      - _Rings, Modules and Linear Algebra_ by Hartley and Hawkes, although somewhat dry, contains nearly all of the rings part of the course and more than all of the material on modules
    - the course lays the foundations for most of the algebra options in Part II
      - in particular it is essential for Galois Theory, and highly desirable for areas such as Number Fields and Representation Theory

    by the end of which students should be able to:
      - firmly understand the fundamental concepts of group theory and be comfortable applying these to groups of small order
      - know the definition of a ring, a field, and an ideal, and determine whether an ideal is principle, maximal, or prime
      - factorise elements in specific rings, including cases where factorisation is non-unique
      - understand the concept of a module and its application to finitely generated abelian groups

  - ## Analysis II
    - Analysis I (Part IA) introduced the rigorous mathematical study of the concepts of limit, continuity, and derivative, applied to functions of a single real variable
      - this course extends that study in two ways
    - introduces important notions of uniform convergence and uniform continuity
      - these help to explain various problematic aspects of limiting processes for functions of one variable
    - fundamental ideas of analysis are extended from the real line ℝ, first to finite-dimensional Euclidean spaces ℝⁿ
      - thus providing the logical underpinnings for the results, e.g. symmetry of the mixed partial derivatives, met in Vector Calculus (Part IA)
    - ...then to still more general 'metric spaces' whose 'points' may be objects (e.g. functions or sets)
    - demonstrates advantages of this more general POV using Banach's Contraction Mapping Theorem
      - application to general existence and uniqueness theorem for solutions of DEs
      - application to the inverse function theorem (a result of fundamental importance)
    - good introduction to analysis on more general spaces:
      - _Introduction to Metric and Topological Spaces_ by Sutherland (1975)

    by the end of which students should be able to:
      - understand and prove the basic results about convergence and the properties of continuous functions in ℝⁿ
      - understand and prove the basic results about differentiability of functions from ℝⁿ to ℝᵐ, and calculate derivatives in simple cases
      - understand the notion of uniform convergence of functions and appreciate its significance in the theory of integration
      - understand the basic theory of metric spaces, prove the contraction mapping theorem, and apply it to the solution of DEs and the inverse function theorem

  - ## Metric and Topological Spaces
    - this course shows the value of a very abstract formulation of the idea of continuity developed in Analysis I
    - starts with the general notion of distance in the theory of metric spaces and uses that to motivate the definition of topological space
    - introduction to key topological ideas of connectedness and compactness, and applications explained
    - a fresh view emerges of the important results [from Analysis I] that a continuous function on a closed and bounded interval is bounded and attains its bound
    - recommended reading: _Introduction to Metric and Topological Spaces_ by Sutherland (1975)

    by the end of which students should be able to:
     - appreciate the definitions of metric and topological space and distinguish between standard topological and non-topological properties
     - understand the topological notion of connectedness and its relation to path-connectedness
     - understand the topological notion of compactness, know its significance in basic analysis and be able to apply it to identify standard quotients of topological space

  - ## Geometry
    - geometry here means the study of curved surfaces
    - spherical geometry (where the curvature is constant and positive)
    - geometry of the hyperbolic plane (where the curvature is constant and negative)
    - geometry of embedded surfaces in 3-space and other generalisations
    - serves as an introduction to the fascinating area of differential geometry
      - of vital importance both in pure maths and various branches of theoretical physics, e.g. General Relativity and its modern development, string theory
      - the last fifty years are marked by the increasing importance of geometry both in mathematics and theoretical physics
    - introduction to some of the basic ideas of geometry
    - develops some of the ideas from the Vectors and Matrices course in Part IA
      - moves from Euclidean geometry to the geometry of the sphere and torus
      - introduces the hyperbolic plane, and studies its geometrical properties
    - these classical geometries motivate the more general differential geometry of surfaces studied in the final part of this course
      - explicitly describes the curvature of surfaces embedded in 3-space
      - sketches a deep connection between the curvature of a surface and its global geometry, given in terms of the Euler number

    by the end of which students should be able to:
      - know and derive the basic properties of spherical geometry, and of the hyperbolic plane, and the description of their isometry groups
      - understand and calculate the Euler number in simple cases
      - understand what is meant by a Riemannian metric and a geodesic
      - understand what is meant by, and calculate, the first and second fundamental forms for surfaces embedded in 3-space, and the Gaussian curvature

  - ## Complex Analysis
    - covers ~⅔ of the material in Complex Methods, from a more rigorous POV
      - main omissions are applications of conformal mappings to solutions of Laplace's equations and theory of Fourier and Laplace transforms
    - theory of complex variables is exceptionally elegant, and used in many branches of pure maths, including number theory
    - also forms one of the guiding models for the modern development of geometry
    - a rigorous course not only provides a firm foundation for, and makes clear the underlying structure of, this material, but also allows a deeper appreciation of the links with material in other analysis courses
      - in particular, Metric and Topological Spaces (Part IB)
    - readings:
      - _Introduction to Complex Analysis_ by Hilary Priestley
      - _Complex Analysis_ by Stewart and Tall
      - _A First Course in Complex Functions_ by Jameson

    by the end of which students should be able to:
      - understand the concept of analyticity
      - prove rigorously the main theorems in this course
      - use the theory of contour integration (including the residue theorem) to evaluate integrals

  - ## Complex Methods
    - complex variable theory was introduced in Analysis I (e.g. complex power series)
    - develops complex variable theory without the full machinery of a pure analysis course
      - rigorous justification of the results used is given in the parallel course, Complex Analysis
    - defines analyticity and the Cauchy Riemannian equations (which must be satisfied by the real and imaginary parts of a complex function in order for it to be analytic; i.e. in order for it to be expressible as a power series)
    - briefly discusses conformal mapping with applications to Laplace's equation
    - a heuristic version of Cauchy's theorem leads, via Cauchy's integral formula, to the residue calculus
      - a remarkable technique for evaluating integrals in the complex plane
      - can also be used to calculate definite integrals on the real line
      - allows the calculation of integrals which one would not have a hope of calculating by other means
      - allows remarkably simple and elegant derivations of standard results
        - e.g. [0⇒inf]ʃ(sin x)/x dx = π/2
    - applications to Fourier (introduced in the Methods course) and Laplace transform theory
      - the transforms are used to represent e.g. time-dependent signal as a sum over its frequency components
        - in fact, an integral unless the function is periodic
      - this is important because one often knows how a system responds to pure frequency signals rather than to an arbitrary input
    - in many situations, use of a transform simplifies a physical problem by reducing a PDE to an ODE
      - this is particularly important for numerous branches of physics, including acoustics, optics, and QM
    - readings:
      - for a fairly applied approach, see ch. 6 and 7 of _Mathematical Methods for Physicists_ by Arfken (1985)
      - _Mathematical Methods in the Physical Sciences_ by Boas (1983)

    by the end of which students should be able to:
      - understand the concept of analyticity
      - use conformal mappings to find solutions of Laplace's equations
      - use the theory of contour integration, including the residue theorem, to evaluate integrals
      - understand the theory of Fourier and Laplace transforms and apply it to solve ODEs and PDEs

  - ## Methods
    - continues the development of mathematical methods applicable to physical systems
    - fundamental to nearly all areas of applied maths and theoretical physics
    - introduces the important class of ODEs that are self-adjoint
      - equivalent in the complex domain, used in QM, are Hermitian operators
    - self-adjoint equations have nice properties e.g. having real eigenvalues and orthogonal eigenfunctions
      - allowing eigenfunction expansions, the prototype being Fourier series
      - Fourier series generalise, for non-periodic functions, to Fourier transforms which provide a useful way of solving linear differential ODEs and PDEs
    - remainder of the course concentrates on second order PDEs
      - classification into wave, diffusion, and Laplace type equations
      - fundamental solutions of the three different types
      - solution by separation of variable, which ties in with the earlier work on self-adjoint equations
    - introduces famous Dirac δ, or spike, function
    - introduces Green's function which can be regarded as the inverse operator for a differential equation
      - used to express the solution in terms of an integral
      - [many courses] later it will reappear as a basic tool in quantum field theory
    - particularly worthwhile to get to grips early with the major new ideas introduced here:
      - Fourier series/transforms
      - Sturm/Liouville equations
    - also worthwhile to revise thoroughly the Variational Principles course
    - readings:
      - reasonably friendly accounts:
        - _Mathematical Methods in the Physical Sciences_ by Boas (1983)
        - _Mathematical Methods for Physicists_ by Arfken (1985)
        - _Mathematical Methods for Physicists and Engineers_ by Riley, Hobson, and Bence (1998)

    by the end of which students should be able to:
      - apply the theory of Green's functions to ODEs
      - understand the basic properties of Sturm-Liouville equations
      - apply the method of separation of variables to PDEs
      - use standard methods to solve PDEs
      - solve wave problems using Fourier analysis and advanced/retarded coordinates

  - ## Variational Principles
    - motivating example: while the shortest distance between two points in space is a straight line, that between points on the surface of a sphere is a great circle
      - a great circle is the intersection of the sphere and a plane that passes through its centre point
      - a great circle is the largest circle that can be drawn on any given sphere
    - this result can be obtained using variational principles
      - i.e. by using mathematical techniques which consider variations across all possible routes to minimise distance
    - variational calculus was developed to solve a deceptively simple problem: what is the route that minimises the transit time between two points for a particle in a gravitational field?
    - variational principles have much broader application: fundamental components of physics (e.g., those based around conservation laws) can be derived from variational principles from Newton's laws of motion, through EM, QM, to relativity, elegantly exploiting the essential interplay of physical concepts with underlying symmetries
    - generalises the idea of a stationary point of a function of one variable to functions of many variables and to functions (called functionals) defined by integrals
    - discusses stationary points in ℝⁿ, extending the treatment in Differential Equations (Part IA) by allowing constraints
      - e.g. a point constrained to lie on a surface in ℝ³
      - applications include supply and demand in economics
    - deals with functionals and functional derivatives
      - e.g. the problem of working out the path between two points in a gravitational field that gives the shortest time of travel

    by the end of which students should be able to:
     - understand the concepts of a functional, and of a functional derivative
     - apply constraints to variational problems
     - appreciate the relationship between variational statements, conservation laws, and symmetries in physics

  - ## Quantum Mechanics
    - introduces a profound new way of thinking about the physical world, formulated using precise mathematical language
    - explains phenomena beyond the reach of classical physics
      - e.g. wave-particle duality and the structure and behaviour of atoms
    - also at work all around us in our daily uses of modern technology
    - introduces the subject from scratch and deals mainly with the QM of a single particle, as described by a complex-valued wavefunction obeying the Schrödinger equation
    - for a quantum particle there is no definite trajectory (as determined classically from Newton's laws) and information about position and momentum must instead be extracted from the wavefunction in terms of probabilities
      - one consequence of this is the Heisenberg uncertainty principle
    - the Schrödinger equation is first studied in simple but instructive cases in one dimension, before moving onto cases in three dimensions, culminating in the solution of the hydrogen atom
    - the underlying mathematics involves Hermitian or self-adjoint (differential) operators whose eigenvalues give the possible outcomes of a physical measurement
      - consequently, there are significant overlaps with material in Methods (Part IB), Vectors and Matrices (Part IA) and Linear Algebra (Part IB)
    - readings:
      - _Essential Quantum Physics_ by Landshoff, Metherell, and Rees (2010)
      - _Quantum Mechanics_ by Rae (2002)
      - _The Quantum Universe_ by Hey and Walters (1987)
        - readable and non-mathematical accounts with lots of pictures, going well beyond this course

    by the end of which students should be able to:
      - understand the basic theory of QM including: wavefunctions, the Schrödinger equation, observables, and operators (measurements, eigenvalues, and expectation values)
      - solve, and interpret the solution of, the Schrödinger equation in simple cases, including: 1-dimensional potential wells and steps, the harmonic oscillator, and the hydrogen atom

  - ## Electromagnetism
    - Maxwell's equations unify the electric and magnetic forces and provide an explanation for many natural phenomena, including the existence of light itself
      - the equations also hold the seed of the theory of special relativity
    - course gives the first opportunity in the Tripos to study a modern physical field theory
    - briefly discusses E/M forces then introduces Maxwell's equations
    - a key idea is the use of potentials to represent the electric and magnetic fields
      - it is shown how Maxwell's equations imply the existence of such potential functions
    - equations are solved in special cases of physical interest
      - time independent situations: e.g. point charges, bar magnets, currents in wires
      - time varying situations: e.g. induction
    - it is shown how Maxwell's equations have wave-like solutions which we identify as light
    - discusses special relativity in the context of EM
    - Maxwell equations become remarkably simple when viewed through the lens of relativity
    - relies heavily on vector calculus
      - latter part of the course also uses the theory of tensors from Vector Calculus (Part IA) and special relativity from Dynamics and Relativity (Part IA)
    - electromagnetism is important for all of the theoretical physics courses in Part II
      - particularly relevant to General Relativity through its use of 4-vectors and tensors

    by the end of which students should be able to:
      - understand the physical significance of, and manipulate, Maxwell's equations (including deriving the integral forms)
      - solve simple problems in electrostatics including calculation of electrostatic energy, capacity, and force
      - derive, and apply to simple situations, the Biot-Savart law
      - use Gauss's law and Ampère's law to calculate electric and magnetic fields in symmetrical situations
      - calculate forces using the Lorentz force
      - derive and apply Faraday's law of induction to simple circuits
      - solve Maxwell's equations to obtain plane waves

  - ## Fluid Dynamics
    - investigates the motion of liquids and gases, e.g. the motion that enables aircraft to fly
    - Newton's laws of motion apply (F = ma) but a subtlety arises because acceleration means the rate of change of velocity of a fluid particle
      - not the rate of change of the fluid velocity at a fixed point in space
    - a special mathematical operator, the material derivative, expresses the required rate of change using vector calculus
    - the forces entering Newton's laws can be external (e.g. gravity) or internal, arising from pressure or from viscosity (internal friction)
      - when the viscosity is small enough to be negligible, the motion is often irrotational as well as incompressible: both the curl and divergence of velocity field vanishes
        - in this situation, the fluid velocity can be described by a potential, and standard potential theory applies, including in some cases solutions of Laplace's equation
    - studies jets, bubbles, waves, vortices, flow around aircraft wings, and flow in weather systems
    - readings:
      - _Understanding Fluid Flow_ by Worster
      - _Elementary Fluid Dynamics_ by Acheson
      - _Lectures on Physics_ by Feynman
        - "visionary discussion"
        - see: last two chapters of Volume II

    by the end of which students should be able to:
      - understand the basic principles governing the dynamics of parallel viscous flows and flows in which viscosity is negligible
      - derive and deduce the consequences of the equation of conservation of mass
      - solve kinematic problems e.g. finding particle paths and streamlines
      - apply Bernoulli's theorem and the momentum integral to simple problems including river flows
      - understand the concept of vorticity and the conditions in which it may be assumed to be zero
      - calculate velocity fields and forces on bodies for simple steady and unsteady flows derived from potentials
      - understand the theory of interfacial waves and use it to investigate, e.g. standing waves in a container
      - understand fundamental ideas relating to flows in rotating frames of reference, particularly geostrophy

  - ## Numerical Analysis
    - the ability to compute answers as accurately as possible subject to the errors inherent in the data presented and the limits on the accuracy of calculation is important in applying mathematics in the real world
    - commences from approximation theory, focusing on the approximation of functions and data by polynomials
    - continues with the numerical solution of ODEs
    - concludes with the solution of linear algebraic systems
    - computation and approximation at their best should be done with proper mathematical justification
    - readings:
      - _An Introduction to Numerical Analysis_ by Suli & Mayers (2003)
      - _Interpolation and Approximation_ by Davis

    by the end of which students should be able to:
      - understand the role of algorithms in numerical analysis
      - understand the role and basic theory of polynomial approximation
        - including orthogonal polynomials and the Peano kernel theorem
      - understand multistep and Runge-Kutta methods for ODEs and the concepts of convergence, order, and stability
      - understand the theory of algorithms such as LU and QR factorisation, and be able to apply them
        - e.g. to least squares calculations
 
  - ## Statistics
    - regards data as realisations of random variables
    - considers models for the (joint) distribution of these random variables
    - focuses entirely on _parametric_ models, where the class of distributions considered can be indexed by a finite-dimensional parameter
      - e.g. the family of normal distributions can be indexed by a two-dimensional parameter, representing the mean and variance
      - nonparametric models are treated in more advanced courses
    - aim is to make inference about the unknown parameter by, e.g. providing a point estimate, a confidence interval or conducting a hypothesis test
    - building on Probability (Part IA), presents basic techniques of inference, together with their theoretical justification
    - covers the ubiquitous linear model, with its elegant theory of orthogonal projection and application of results from linear algebra
    - readings:
      - _Statistical Inference_ by Casella and Berger (2001)

    by the end of which students should be able to:
      - understand the basic concepts involved in point estimation, the construction of confidence intervals and Bayesian inference
      - understand and apply the ideas of hypothesis testing, including the Neyman-Pearson lemma, and generalised likelihood ratio tests, including applications to goodness of fit tests and contingency tables
      - understand and apply the theory of the linear model, including examples of linear regression and one-way ANOVA

  - ## Markov Chains
    - a Markov process is a random process for which the future (the next step) depends only on the present state; it has no memory of how the present state was reached
      - e.g. a random walk (in two dimensions, the drunkard's walk)
    - concerned with Markov chains in discrete time, including periodicity and recurrence
      - e.g. a random walk on a lattice of integers returns to the initial position with probability one in one or two dimensions, but in three or more dimensions the probability of recurrence is zero
    - some Markov chains settle down to an equilibrium state and these are the next topic
    - essential if you plan to take any of the applicable courses in Part II
    - further introductory material and notes available via "[Study in DPMMS](https://www.dpmms.cam.ac.uk/study/)"
      - [Prof. Grimmett](http://www.statslab.cam.ac.uk/~grg/teaching/markovc.html)
        - e.g. sheets:
          - [1](http://www.statslab.cam.ac.uk/~grg/teaching/mc17-1.pdf)
          - [2](http://www.statslab.cam.ac.uk/~grg/teaching/mc17-2.pdf)
        - readings:
          -  _Probability, an Introduction_ by Grimmett and Welsh (2e, 2014)
          - _Markov Chains_ by Norris (1997)
          - _Probability and Random Processes_ by Grimmett and Stirzaker (3e, 2001)
          - _Introduction to Stochastic Processes_ by Cinlar
          - _An Introduction to Probability Theory_ by Feller [vol. 1] (1968)
      - [Prof. Kelly](http://www.statslab.cam.ac.uk/~frank/MARKOV/)
        - e.g. sheets:
          - [1](http://www.statslab.cam.ac.uk/~frank/MARKOV/ex1.pdf)
          - [2](http://www.statslab.cam.ac.uk/~frank/MARKOV/ex2.pdf)
        - readings:
          - _Markov Chains_ by James Norris ([website excerpts](http://www.statslab.cam.ac.uk/~james/Markov/))
          - [_The PageRank citation ranking: Bringing order to the Web_](http://ilpubs.stanford.edu:8090/422/1/1999-66.pdf) by Lawrence Page, Sergey Brin, Rajeev Motwani, and Terry Winograd (1999)
      - [Prof. Weber](http://www.statslab.cam.ac.uk/~rrw1/markov/index.html)
        - [course notes](http://www.statslab.cam.ac.uk/~rrw1/markov/M.pdf)
        - e.g. sheets:
          - [1](http://www.statslab.cam.ac.uk/~rrw1/markov/exmarkov1.pdf)
          - [2](http://www.statslab.cam.ac.uk/~rrw1/markov/exmarkov2.pdf)

    by the end of which students should be able to:
      - understand the notion of a discrete time Markov chain and be familiar with both the finite state-space case and some simple infinite state-space cases (e.g. random walks and birth-death chains)
      - understand the notions of recurrence and transience, and the stronger notion of positive recurrence
      - understand the notion of time-reversibility and the role of the detailed balance equations
      - know under what conditions a Markov chain will converge to equilibrium in long time
      - calculate the long-run proportion of time spent in a given state

  - ## Optimisation
    - a typical problem in optimisation is to find the cheapest way of supplying a set of supermarkets from a set of warehouses
      - more generally, to find the minimum (or maximum) value of a quantity when the variables are subject to certain constraints
    - practically, the theory in this course is practically extremely important
      - also interesting applications of ideas introduced earlier in Numbers and Sets and Vectors and Matrices
    - theory of Lagrange multipliers, linear programming, and network analysis
    - simplex algorithm
    - theory of two-person games
    - some algorithms particularly well-suited to solving the problem of minimising the cost of flow through a network
    - readings:
      - _Optimisation under Constraints_ by Whittle (1971)
        - gives a good idea of the scope and range of the subject but is a little less advanced mathematically
      - _Introduction to Linear and Non-linear Programming (1973)
        - at the right level but provides less motivation

    by the end of which students should be able to:
     - understand the nature and importance of convex optimisation
     - apply Lagrangian methods to solve problems involving constraints
     - solve problems in linear programming by methods including the simplex algorithm and duality
     - solve network problems by methods using, e.g., the Ford-Fulkerson algorithm and min-cut max-flow theorems