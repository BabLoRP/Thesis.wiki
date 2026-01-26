(_MLDV claims to help with x, y and z. ArchLens creates MLDV. Does ArchLens help with x, y and z? _)

Multi-level dependency views are visualizations of the inner workings of software with multiple scopes. It is argued by many (Whiting & Andrews 2020;XXX) that multi-level dependency views can help developers in several ways; understanding a code-base, on-boarding new developers, as documentation of the system, to keep architectural constraints during feature development, while bug-fixing, and more. These can be split into two overall purposes: 1. Understanding (legacy) code, and 2. During (feature) development.

ArchLens is a tool that can create multi-level dependency views of a system automatically, directly from a popular IDE, namely VS Code. It tries to bring multi-level dependency views as close to developers as possible.

In this project, we will test whether ArchLens actually helps with the purposes previously mentioned. Specifically, we want to answer the following research questions:

1. Can ArchLens help developers with program comprehension when given a legacy code-base?
2. Can ArchLens help developers keep track of their dependencies and system architecture during development of new features?

To answer these questions, we will perform user testing with developers to see if ArchLens can help them with the two overall purposes, and potentially if ArchLens is more efficient in one over the other.