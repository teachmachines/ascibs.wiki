# Stakeholders

| Stakeholder                  | Description | Needs | Justification |
|------------------------------|-------------|-------|---------------|
| Autistic Children | A person under the age of 13 who has a diagnosis of Autism and is referred to a gastroenterologist. | The insights from the solution will be used to adapt their diet to reduce issues such as diarrhoea and bloating. They need a list of foods they can’t eat. | Autistic children have poor enteroception and some are non-verbal. They are not always able to notice the links between food and their symptoms. |
| Parents and carers of autistic children | People who provide food for autistic children, such as nursery workers, parents, extended family etc. | They need to be able to record the food and symptoms. They need to be able to see a list of problem foods. | Autistic children may not be able to record this themselves. They also are unlikely to be making food choices, as parents typically shop for food. |
| Academics | Researchers in the field of autism. These might be people studying a PhD or on a research team at a university. | They need anonymised open access to the dataset. | This will allow them to do their own analysis on data and see further trends or correlations. This data is currently stored on paper sheets held by parents. |

# Success Criteria

The solution will be evaluated against the following criteria:

1. **Functionality**

    - The solution should fulfil the essential user stories listed below, as these form a minimal viable product (MVP) that could be given to parents and improve the gastric health of their child.

2. **Interoperability**

    - The solution should be web-based and render correctly on a full range of devices and screen sizes.

    **Operating Systems:**
    - Microsoft Windows 11
    - Mac OS
    - iOS
    - Android

    **Device Sizes:**
    - Mobile: ≤ 400px
    - Tablet: > 400px and < 768px
    - Desktop: > 767px

    **Web Safe Colours and Fonts:**
    - A limited colour palette will be used, as specified by the W3C, to extend compatibility across devices.
    - Fonts will be imported from a font API to ensure consistent rendering across all devices.

3. **Usability**

    - The system should be intuitive for a novice user to learn and use.
    - During user acceptance testing, users should be able to complete all essential functions as specified in the user stories without additional prompting.
    - The project will undergo ongoing heuristic evaluation using **Nielsen’s 10 Usability Heuristics** to assess usability after completion.

4. **Robustness**

    - The project should validate all key components, including:
      - Web forms
      - APIs
      - Database transactions
    - Validation rules and unit tests will be specified during the design phase and executed in post-development testing.

5. **Maintainability**

    - Maintainability will be assessed at the end of each implementation phase through code inspection.
    - Code should be commented using self-documenting comments for each:
      - Class
      - Module
      - Function
    - Comments should specify input, output, role, and data types.
    - The code should be modular and stored in separate files following object-oriented principles to promote reuse.
    - All identifiers should be meaningfully named according to the conventions of the programming language used.

