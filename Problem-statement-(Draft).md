Multi-Level Dependency Views (MLDVs) are visualizations of the inner workings of software with multiple scopes. It is argued by many (Whiting & Andrews 2020; Pinzger et al. 2008) that MLDVs can help developers in several ways; understanding a code-base, on-boarding new developers, as documentation of the system, to keep architectural constraints during feature development, while bug-fixing, and more. These can be split into two overall purposes: 1. Understanding code, and 2. During development.

ArchLens is a tool that can create MLDVs of a system automatically, directly from a popular IDE, namely VS Code. It tries to bring MLDVs as close to developers as possible.

In this project, we will test whether ArchLens actually helps with the purposes previously mentioned. Specifically, we want to answer the following research questions:

1. Can ArchLens help developers with program comprehension when given a legacy code-base?
2. Can ArchLens help developers keep track of their dependencies and system architecture during development of new features?

To answer these questions, we will perform user testing with developers to see if ArchLens can help them with the two overall purposes, and potentially if ArchLens is more efficient in one over the other.


----

## Draft 2

Onboarding onto large, long-lived software systems requires developers to rapidly form a mental model of the system’s structure and its dependencies, and to maintain that model while making changes (citation needed). In practice, developers often rely on ad hoc navigation, code search, and partial documentation, which can be slow and error-prone when the dependency structure is unspecified or drifts from the intended architecture (citation needed).

Multi-Level Dependency Views (MLDVs) aim to support such navigation by visualising the internal workings of software with multiple scopes, illustrating how folders are connected with edges to represent import dependencies between files and folders. 
Prior research argues that such views can support program comprehension and maintenance activities ( (http://ieeexplore.ieee.org/document/5557869/)[Visualization of the Static Aspects of Software: A Survey] ), including change-impact analysis ( (A review of software change impact analysis)[https://d-nb.info/1020114983/34] ) and the conservation of dependency structure ( (https://dl.acm.org/doi/10.1145/3404663.3404665)[Drift and Erosion in Software Architecture: Summary and Prevention Strategies] ). However, there is limited evidence establishing whether an IDE-integrated MLDV tool provides measurable benefits in realistic developer tasks, nor whether the same dependency views can support both initial comprehension and ongoing architectural compliance during feature development.

This thesis investigates ArchLens, a Visual Studio Code extension that extracts static dependencies from a codebase and presents them as multi-level dependency views. The goal is to evaluate whether ArchLens improves (i) comprehension during onboarding to an unknown codebase and (ii) dependency-aware development that respects dependency constraints.

The thesis addresses two research questions: 

RQ1: To what extent does ArchLens improve developers’ performance on comprehension tasks in an unknown codebase? 

RQ2: To what extent does ArchLens improve developers’ ability to implement changes while preserving intended dependency structure?

To answer these questions, we will conduct a controlled lab study in which participants perform representative comprehension and change tasks with and without ArchLens under a counterbalanced design. We will analyse quantitative performance measures alongside quantitative feedback to characterise when ArchLens helps, when it does not, and what improvements are missing for the multi-level dependency tooling.


---

## Draft 3

Onboarding and maintenance of software systems requires developers to rapidly form a mental model of the system’s structure and dependencies, and to maintain such a model while making changes (citation needed). 
In practice, developers often rely on ad hoc navigation, code search, and partial documentation, which can be slow and error-prone when the dependency structure is unspecified or drifts from the intended architecture (citation needed).

Multi-Level Dependency Views (MLDVs) aim to support building system comprehension by visualising the internal workings of software with multiple scopes, illustrating how folders are connected with edges to represent import dependencies between files and folders. 
Prior research argues that such views can support program comprehension and maintenance activities ([Visualization of the Static Aspects of Software: A Survey](http://ieeexplore.ieee.org/document/5557869/)), including change-impact analysis and the conservation of dependency structure ([Drift and Erosion in Software Architecture: Summary and Prevention Strategies](https://dl.acm.org/doi/10.1145/3404663.3404665)). However, there is limited evidence establishing whether such MLDV tools provides measurable benefits in realistic developer tasks, nor whether the same dependency views can support both initial comprehension and maintaining dependency structure during feature development.

This thesis investigates ArchLens, a tool that extracts static dependencies from a codebase and presents them as multi-level dependency views. The goal is to evaluate whether ArchLens improves (i) comprehension during onboarding to an unknown codebase and (ii) ongoing development that respects dependency constraints.

The thesis addresses two research questions: 

RQ1: To what extent does ArchLens improve developers’ performance on comprehension tasks in an unknown codebase? 

RQ2: To what extent does ArchLens improve developers’ ability to implement changes while preserving intended dependency structure?

To answer these questions, we will conduct a controlled lab study in which participants perform representative comprehension and change tasks with and without ArchLens. We will analyse quantitative performance measures alongside developer feedback to characterise when ArchLens helps, when it does not, and analyse what improvements are missing for the multi-level dependency tooling.



---

## Draft 4

Program comprehension is a crucial skill for developers, requiring developers to be able to rapidly form a mental model of a system’s structure and dependencies. This skill is required both when a developer is being onboarded to a new system, and during maintenance and development of the system. In practice, developers often resort to outdated documentation or look into an overwhelming codebase, which does not support their understanding, and sometimes even hinders it ([Facilitating program comprehension with call graph multilevel hierarchical abstractions](https://www.sciencedirect.com/science/article/pii/S016412122100042X); [Applications of Multi-view Learning Approaches for Software
Comprehension](http://arxiv.org/abs/1902.00526)).

Multi-Level Dependency Views (MLDVs) aim to support program comprehension by visualising the internal workings of software with multiple scopes, illustrating how folders are connected with edges to represent import dependencies between files and folders. 
Prior research argues that such views can support program comprehension and maintenance activities ([Visualization of the Static Aspects of Software: A Survey](http://ieeexplore.ieee.org/document/5557869/)), including change-impact analysis and the conservation of dependency structure ([Drift and Erosion in Software Architecture: Summary and Prevention Strategies](https://dl.acm.org/doi/10.1145/3404663.3404665)). However, there is limited evidence establishing whether such MLDV tools provide measurable benefits in realistic developer tasks, nor whether the same dependency views can support both initial comprehension and maintaining dependency structure during feature development.

This thesis investigates ArchLens, a tool that extracts static dependencies from a codebase and presents them as multi-level dependency views. The goal is to evaluate whether ArchLens improves (i) comprehension during onboarding to an unknown codebase and (ii) ongoing development that respects dependency constraints.

The thesis addresses two research questions: 

RQ1: To what extent does ArchLens improve developers’ performance on comprehension tasks in an unknown codebase? 

RQ2: To what extent does ArchLens improve developers’ ability to implement changes while preserving intended dependency structure?

To answer these questions, we will conduct a controlled lab study in which participants perform representative comprehension and change tasks with and without ArchLens. We will analyse quantitative performance measures alongside developer feedback to characterise when ArchLens helps, when it does not, and analyse what features are missing for the multi-level dependency tool to reach its full potential.