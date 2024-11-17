# Documentation Roadmap and Overview
## Purpose and Scope of the SAD
> This section explains the SAD's overall purpose and scope, the criteria for deciding which design decisions are architectural (and therefore documented in the SAD), and which design decisions are non-architectural (and therefore documented elsewhere).

<br>

## How the SAD is Organized
> This section provides a narrative description of the seven major sections of the SAD and the overall contents of each. Readers seeking specific information can use this section to help them locate it more quickly.

<br><br>

# Architecture Background
## Problem Background
> The sub-parts of this section explain the constraints that provided the significant influence over the architecture.

<br>

### System Overview
> This section describes the general function and purpose for the system or subsystem whose architecture is described in this SAD.

<br>

### Context
> This section describes the goals and major contextual factors for the software architecture. The section includes a description of the role software architecture plays in the life cycle, the relationship to system engineering results and artifacts, and any other relevant factors.

<br>

### Driving Requirements
> This section lists the functional requirements quality attributes and design constraints. It may point to a separate requirements document.

<br>

## Solution Background
> The sub-parts of this section provide a description of why the architecture is the way that it is, and a convincing argument that the architecture is the right one to satisfy the behavioral and quality attribute goals levied upon it.

<br>

### Architectural Approaches
> This section provides a rationale for the major design decisions embodied by the software architecture. It describes any design approaches applied to the software architecture, including the use of architectural styles or design patterns, when the scope of those approaches transcends any single architectural view. The section also provides a rationale for the selection of those approaches. It also describes any significant alternatives that were seriously considered and why they were ultimately rejected. The section describes any relevant COTS issues, including any associated trade studies.

<br>

### Analysis Results
> This section describes the results of any quantitative or qualitative analyses that have been performed that provide evidence that the software architecture is fit for purpose. If an Architecture Tradeoff Analysis Method evaluation has been performed, it is included in the analysis sections of its final report. This section refers to the results of any other relevant trade studies, quantitative modeling, or other analysis results.

<br>

### Mapping Requirements to Architecture
> This section describes the requirements (original or derived) addressed by the software architecture, with a short statement about where in the architecture each requirement is addressed.

<br><br>

# Views
> How a view is documented:
> 1. Primary Presentation
> - Is usually graphical
> - Should include a key that explains the notation
> - Shows elements and relations among them
> - Shows the information you want to convey about the view first
> - Should identify elements that are external to scope of the view
> - If external entities are not clearly marked in the diagram, consider adding a context diagram
> 2. Element Catalog
> - Explains elements depicted in primary presentation and their properties
> - Is usually a table with element name and textual description
> - May contain interface documentation
> - May contain behavior documentation
> 3. Variability Guide
> - Points where system can be parameterized or reconfigured. Examples:
> - Number of instances in a pool
> - Support for plug-ins or add-ons
> - Support for different versions of OS, database server or runtime environment
> - Maybe the view is a reference architecture
> - Provide guidelines to instantiate it
> 4. Other Information
> - Description and rationale for important design decisions (including relevant rejected alternatives)
> - Results of analysis, prototypes and experiments
> - Context diagram
> 5. Parent View
> - If the current view is the refinement of another view, indicate which one

<br><br>

# Mapping Between Views
> Each of the views specified in Views provides a different perspective and design handle on a system, and each is valid and useful in its own right. Although the views give different system perspectives, they are not independent. Elements of one view will be related to elements of other views, and we need to reason about these relations. For example, a module in a decomposition view may be manifested as one, part of one, or several components in one of the component-and-connector views, reflecting its runtime alter-ego. In general, mappings between views are many to many. This section describes the relations that exist among the view. As required by ANSI/IEEE 1471-2000, it also describes any known inconsistencies among the views.

<br><br>

# Referenced Materials
> This section provides citations for each reference document.

| Short Name     | Reference                                                                |
|----------------|--------------------------------------------------------------------------|
| Name 1         | Reference 1                                                              |
| Name 2         | Reference 2                                                              |

<br><br>

# Glossary and Acronyms
> List of definitions of special terms and acronyms used in the SAD. If terms are used in the SAD that are also used in t a parent SAD and the definition is different, this section explains why.

| Term           | Definition                                                               |
|----------------|--------------------------------------------------------------------------|
| Term 1         | Definition 1                                                             |
| Term 2         | Definition 2                                                             |