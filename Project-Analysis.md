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

# Requirements

The table below represents a prioritised list of the features of the solution that will be included in the design section.

## Features

| User Story | Success Criteria | Justification of Success Criteria | Priority |
|------------|------------------|----------------------------------|----------|
| **1** As a carer I must be able to register for an account and log in to the system so that I can see the food logs and gut issues history for the child in my care | The parent is able to register a username for the child and password and then use this to log in to the system. | The child is given a username and not the carer, as a carer may have multiple children. | **Must (Essential)** |
| **2** As a carer I must be able to log, view and edit the food that the child has eaten so that I am able to produce a log to give to a health care professional. | The parent needs to be able to write what the child has eaten and when. This should be saved chronologically. The parent should be able to edit and delete entries. | Displayed as a chronology for easy review; timestamp infers meal type (no need for labels). | **Must (Essential)** |
| **3** As a carer I must be able to log, view and edit IBS symptoms so that the system is in future able to infer causal links between diet and symptoms. | The parent can log symptoms such as bowel movements, bloating, vomiting, flatulence, stomach cramps, and burping. | Symptoms are selected so that even non-verbal ASC children can be represented. | **Must (Essential)** |
| **4** As a university academic I must be able to download an anonymised dataset in an interoperable format so that I can share insights into causal links. | There should be a link on the homepage to download the dataset. Admin runs a script to update it periodically. | Alternative would be a query to download data directly. | **Should** |
| **5** As a carer I should be able to select foods from a list of known foods so that the system can cross-reference with ingredients. | As the user types, they should be presented with matching options. | Prevents user needing to search an extensive list. | **Could** |
| **6** As a carer I could view a chart of reported IBS symptoms over time to see if restricting food impacts symptoms. | The user can input start and end dates to see a graph of daily symptom counts. | Aggregated data prevents cluttered charts. | **Could** |
| **7** As a carer I should be able to export food logs and symptom charts for a given time period for health professionals. | The user inputs two dates and chooses to export food or symptoms as a table. | This reduces server processing demand. | **Must (Essential)** |
| **8** As a carer I could view a report on links between specific ingredients and IBS symptoms to help plan dietary restrictions. | User visits a page that generates a report listing ingredients possibly linked to symptoms. |  | **Could** |

---

## Limitations

| User Story | Justification of Limitation | Priority |
|------------|-----------------------------|----------|
| As a parent I will not be able to run the system as a native app on my phone. | Native app development requires multiple frameworks and there is insufficient development time. | **Won’t (Limitation)** |
| As a parent I will not be able to interact with the system through natural language interfaces like Siri or Alexa. | Same reasons as above: development resources do not allow for this at this stage. | **Won’t (Limitation)** |
| As a parent I will not be able to view food logs and symptoms offline. | The system requires cloud processing for machine learning and algorithmic analysis across user datasets. | **Won’t (Limitation)** |

---

## Essential Features

These user stories have been prioritised using the **MoSCoW method**. The **Must** user stories are viewed as essential because they constitute a minimal viable product (MVP) for this project. 

The aim is to provide academics with a usable dataset to explore the relationship between foods and IBS symptoms in ASC children. Parents are expected to be motivated to use the system as it improves upon current paper-based methods. 

While the ability for academics to download data was not marked as essential, administrators could alternatively host anonymised datasets on platforms such as **Kaggle** with annual updates if needed.

---
