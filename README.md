
<h1 align="center">ENEE 304 — Digital Control System</h1>

<p align="center">
  <strong>Learn • Analyze • Simulate • Design</strong>
</p>

<p align="center">
  Department of Electrical Engineering<br>
  Institute of Engineering, Purwanchal Campus<br>
  Tribhuvan University, Nepal
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Course-ENEE%20304-blue?style=flat-square">
  <img src="https://img.shields.io/badge/MATLAB-Simulation-orange?style=flat-square">
  <img src="https://img.shields.io/badge/Python-Computing-yellow?style=flat-square">
  <img src="https://img.shields.io/badge/Status-Under%20Development-success?style=flat-square">
</p>

---

**New to this repository?** Start with the [Getting Started](#getting-started) section. For software installation and environment configuration, scroll to the [Installation Guide](#installation-guide) at the bottom of this page.

# About This Repository

Welcome to the ENEE 304 — Digital Control System repository!

This repository is developed as an academic learning resource for undergraduate Electrical Engineering students studying digital control systems.

Digital control is fundamental to modern engineering applications, including industrial automation, robotics, power electronics, motor drives, embedded systems, and computer-controlled processes.

The objective of this repository is to bridge the gap between mathematical theory and practical implementation. Rather than limiting the study to equations and analytical solutions, the materials emphasize computational verification, graphical interpretation, and simulation-based investigation.

You will find lecture materials, mathematical derivations, solved problems, Python implementations, MATLAB scripts, Simulink models, and practical exercises organized according to the course syllabus.

The repository will continue to evolve as additional learning materials and computational examples are developed.

# What You Will Learn

The repository covers the major concepts of digital control systems, from signal sampling to discrete-time controller design.

| Module | Topics |
|:---|:---|
| 01. Discrete-Time Systems | Sampling, reconstruction, quantization, coding, sample-and-hold circuits and difference equations |
| 02. Z-Transform | Z-transform properties, inverse transforms and difference equation solutions |
| 03. Z-Plane Analysis | Pole-zero mapping, stability, transient response, frequency response and root locus |
| 04. Digital Controller Design | Digital PID, deadbeat control, root locus design and digital compensation |
| 05. State-Space Analysis | Discrete state-space modeling, state transition matrix, controllability and observability |

# Course Materials

## 01. Introduction to Discrete-Time Control Systems

The foundation of digital control begins with understanding how continuous-time signals are represented and processed by digital systems.

Topics include:

- Digital control system architecture
- Sampling and reconstruction
- Sampling theorem and aliasing
- Analog-to-digital and digital-to-analog conversion
- Quantization and coding
- Sample-and-hold circuits
- Pulse transfer functions
- Difference equations

**Computational focus:** Signal generation, sampling, reconstruction, zero-order hold and aliasing demonstrations using Python and MATLAB.

## 02. The Z-Transform

The Z-transform provides the mathematical foundation for analyzing discrete-time systems, just as the Laplace transform does for continuous-time systems.

Topics include:

- Definition and properties of the Z-transform
- Z-transforms of standard sequences
- Inverse Z-transform
- Partial fraction expansion
- Initial and final value theorems
- Solution of difference equations

**Computational focus:** Symbolic Z-transform calculations, inverse transforms and verification of analytical solutions using Python and MATLAB.

## 03. Z-Plane and System Analysis

The Z-plane provides a graphical framework for investigating the dynamic behavior and stability of discrete-time systems.

Topics include:

- Mapping between the s-plane and z-plane
- Pole-zero analysis
- Unit circle and stability
- Jury stability criterion
- Transient response analysis
- Frequency response
- Root locus analysis

**Computational focus:** Pole-zero plots, stability-region visualization, step-response analysis and root locus demonstrations.

## 04. Digital Controller Design

This module focuses on the design and implementation of digital controllers for achieving desired system performance.

Topics include:

- Digital controller design fundamentals
- Digital PID controllers
- Deadbeat control
- Root locus-based design
- Frequency response-based design
- Digital lead and lag compensation
- Controller implementation

**Computational focus:** Digital PID implementation, controller tuning, closed-loop response and performance comparison.

## 05. Discrete-Time State-Space Analysis

State-space methods provide a systematic approach to modeling, analyzing and controlling multivariable discrete-time systems.

Topics include:

- Discrete-time state-space representation
- Transfer function to state-space conversion
- State transition matrix
- Solution of discrete-time state equations
- Controllability
- Observability
- State feedback controller design
- Observer design

**Computational focus:** Matrix-based modeling, controllability and observability tests, and state-feedback simulation.

# Computational Tools

The repository uses a combination of open-source and engineering software tools.

| Software / Library | Application |
|:---|:---|
| Python | Numerical computation and algorithm development |
| NumPy | Matrix and numerical operations |
| SciPy | Scientific computing and signal processing |
| Matplotlib | Signal and system visualization |
| SymPy | Symbolic mathematical derivations |
| Jupyter Notebook | Interactive computational demonstrations |
| MATLAB | Control system analysis and design |
| Simulink | Dynamic system modeling and simulation |

Python is particularly useful for students who want to explore computational methods using freely available tools. MATLAB and Simulink are included for engineering-oriented analysis and simulation.

# Repository Structure

```text
Digital-Control-System/
│
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── 00-Getting-Started/
│   ├── Course-Overview/
│   ├── Software-Setup/
│   └── Learning-Resources/
│
├── 01-Discrete-Time-Systems/
│   ├── Lecture-Notes/
│   ├── Mathematical-Derivations/
│   ├── Worked-Examples/
│   ├── Python/
│   ├── MATLAB/
│   └── Visualizations/
│
├── 02-Z-Transform/
│   ├── Lecture-Notes/
│   ├── Transform-Tables/
│   ├── Analytical-Solutions/
│   ├── Worked-Examples/
│   ├── Python/
│   └── MATLAB/
│
├── 03-Z-Plane-Analysis/
│   ├── Lecture-Notes/
│   ├── Pole-Zero-Analysis/
│   ├── Stability-Analysis/
│   ├── Transient-Response/
│   ├── Frequency-Response/
│   └── Root-Locus/
│
├── 04-Digital-Controller-Design/
│   ├── Digital-PID/
│   ├── Deadbeat-Control/
│   ├── Root-Locus-Design/
│   ├── Frequency-Response-Design/
│   ├── Digital-Compensation/
│   └── Simulations/
│
├── 05-State-Space-Analysis/
│   ├── State-Space-Modeling/
│   ├── State-Transition-Matrix/
│   ├── Controllability/
│   ├── Observability/
│   ├── State-Feedback/
│   └── Observer-Design/
│
├── 06-Computational-Laboratory/
│   ├── Python/
│   │   ├── Notebooks/
│   │   ├── Scripts/
│   │   └── Functions/
│   │
│   ├── MATLAB/
│   │   ├── Scripts/
│   │   └── Live-Scripts/
│   │
│   └── Simulink/
│       ├── Models/
│       └── Results/
│
├── 07-Practical-Experiments/
│   ├── Experiment-01/
│   ├── Experiment-02/
│   ├── Experiment-03/
│   ├── Experiment-04/
│   └── Experiment-05/
│
├── 08-Assignments-and-Exercises/
│   ├── Tutorial-Problems/
│   ├── Numerical-Problems/
│   ├── Programming-Assignments/
│   └── Previous-Questions/
│
├── 09-Mini-Projects/
│   ├── Digital-PID-Control/
│   ├── DC-Motor-Control/
│   ├── Temperature-Control/
│   └── Student-Projects/
│
├── 10-References/
│   ├── Textbooks/
│   ├── Research-Papers/
│   └── Technical-Documentation/
│
└── 11-Media-and-Assets/
    ├── Figures/
    ├── Block-Diagrams/
    └── Simulation-Plots/
```

# Getting Started

You do not need advanced programming experience to start exploring the examples in this repository.

A basic understanding of engineering mathematics, signals and systems, and classical control theory will be helpful.

I recommend following this learning sequence:

1. Understand the physical and mathematical meaning of sampling.
2. Study the Z-transform and its relationship with difference equations.
3. Investigate system poles, zeros and stability in the z-plane.
4. Implement and analyze digital controllers.
5. Explore state-space modeling and control.

Try to reproduce the examples rather than simply reading the provided solutions. Change system parameters, sampling frequencies and controller gains to investigate how the system responds.

# Commonly Asked Questions

**Do I need MATLAB to use this repository?**

No. Many computational demonstrations are developed using Python and its scientific computing libraries. MATLAB and Simulink examples are provided for users who have access to those environments.

**Do I need prior programming experience?**

Basic programming knowledge is helpful, but the examples are intended to explain the mathematical concepts and computational procedures together.

**Why are Python and MATLAB both used?**

Python provides a freely available computational environment, while MATLAB and Simulink offer specialized tools widely used in control engineering. Comparing implementations also helps develop a deeper understanding of the underlying algorithms.

**Can I use these materials for examination preparation?**

Yes. Lecture notes, mathematical derivations, worked examples and practice problems are intended to support both conceptual understanding and numerical problem-solving.

**Can I contribute to this repository?**

Yes. Suggestions, corrections, improved implementations and additional examples are welcome through GitHub Issues and Pull Requests.

# Installation Guide

For the Python-based computational examples, follow the instructions below.

## 1. Install Python

Download and install the latest stable version of Python from:

https://www.python.org/downloads/

On Windows, enable the option **Add Python to PATH** during installation.

Verify the installation:

```bash
python --version
```

## 2. Install Git

Download Git from:

https://git-scm.com/downloads

Verify the installation:

```bash
git --version
```

## 3. Clone This Repository

Open a terminal and navigate to the directory where you want to store the project.

```bash
git clone https://github.com/YOUR-USERNAME/Digital-Control-System.git
```

Replace `YOUR-USERNAME` with the actual GitHub username.

Navigate into the repository:

```bash
cd Digital-Control-System
```

## 4. Install Visual Studio Code

Download Visual Studio Code:

https://code.visualstudio.com/

Recommended extensions:

- Python
- Jupyter
- MATLAB

Open the repository in VS Code:

```bash
code .
```

## 5. Create a Python Virtual Environment

Creating a virtual environment keeps project dependencies isolated from other Python projects.

```bash
python -m venv .venv
```

Activate the environment.

**Windows (Command Prompt):**

```bash
.venv\Scripts\activate
```

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

## 6. Install Required Libraries

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the required packages:

```bash
pip install numpy scipy matplotlib sympy jupyter ipykernel control
```

Alternatively, if a `requirements.txt` file is provided:

```bash
pip install -r requirements.txt
```

## 7. Configure Jupyter Notebook

Register the virtual environment as a Jupyter kernel:

```bash
python -m ipykernel install --user --name=digital-control --display-name "Python (Digital Control)"
```

Open any `.ipynb` file in VS Code or Jupyter Notebook.

Select the kernel:

**Python (Digital Control)**

You can now execute the notebook cells and reproduce the computational demonstrations.

## 8. MATLAB and Simulink Setup

MATLAB and Simulink examples require an appropriate MATLAB installation.

Download MATLAB:

https://www.mathworks.com/products/matlab.html

Download Simulink:

https://www.mathworks.com/products/simulink.html

The Control System Toolbox is recommended for control-system analysis, discrete-time modeling, and controller design.

## 9. Run the Examples

Navigate to the relevant course module and open the desired Python notebook, MATLAB script, or Simulink model.

For Python notebooks, execute the cells sequentially.

For MATLAB scripts, open the `.m` file and click **Run**.

For Simulink models, open the `.slx` file and execute the simulation.

Experiment with different parameters and initial conditions to understand their effects on system behavior.

---

# Issues and Contributions

If you encounter errors, incorrect mathematical derivations, unexpected simulation results, or problems with the provided code, please report them through the GitHub Issues section.

Constructive suggestions, corrections, and contributions are welcome.

When reporting an issue, include:

- The relevant file or module.
- A brief description of the problem.
- The error message or unexpected result, if applicable.
- Steps to reproduce the issue.

---

# References and Further Reading

The following textbooks provide the theoretical foundation for the course:

1. Ogata, K. (1995). *Discrete-Time Control Systems*, 2nd Edition, Prentice Hall.
2. Phillips, C. L., and Nagle, H. T. (1995). *Digital Control System Analysis and Design*, 3rd Edition, Prentice Hall.
3. Fadali, M. S., and Visioli, A. (2013). *Digital Control Engineering: Analysis and Design*, 2nd Edition, Academic Press.

Additional technical references and research materials will be included as the repository develops.

---

<p align="center">
  <strong>ENEE 304 — Digital Control System</strong><br>
  Department of Electrical Engineering<br>
  Institute of Engineering, Purwanchal Campus<br>
  Tribhuvan University
</p>

<p align="center">
  <em>From mathematical foundations to computational implementation.</em>
</p>
